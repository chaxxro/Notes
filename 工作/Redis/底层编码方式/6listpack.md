# listpack

`listpack` 在 Redis 5.0 引入，Redis 7.0 中全面替代 `ziplist`，成为 Hash、ZSet、Stream 等数据类型的紧凑编码方式

`ziplist` 的核心缺陷在于每个 entry 都有一个 `prev_len` 字段记录前一个 entry 的长度，当某个 entry 的大小发生变化时，后续 entry 的 `prev_len` 可能需要从 1 字节扩展为 5 字节，从而引发连锁更新（cascade update），最坏时间复杂度为 O(N²) 

`listpack` 的设计思路是：每个 entry 只记录自身的长度信息，不记录前一个 entry 的任何信息，从而彻底消除连锁更新 

## 与 ziplist 的对比

| 对比项                       | ziplist                             | listpack                           |
| ---------------------------- | ----------------------------------- | ---------------------------------- |
| 头部大小                     | 10 字节（zlbytes + zltail + zllen） | 6 字节（tot-bytes + num-elements） |
| entry 是否记录前一个节点长度 | 是（prev_len，1 或 5 字节）         | 否                                 |
| entry 记录自身长度           | 否（通过 encoding 推算）            | 是（element-tot-len）              |
| 反向遍历方式                 | 通过 prev_len 向前跳转              | 通过 element-tot-len 向前回退      |
| 定位最后一个元素             | O(1)，通过 zltail 偏移量            | O(N)，需要正向遍历                 |
| 连锁更新                     | 有，最坏 O(N²)                      | 无                                 |
| 插入/删除最坏复杂度          | O(N²)（连锁更新）                   | O(N)（仅数据搬移）                 |



## 内存布局

```
<tot-bytes> <num-elements> <element-1> ... <element-N> <listpack-end-byte>
```

`listpack` 用一块连续的内存空间来紧凑地保存数据

- 一个固定的 6 字节头部信息，相比 `ziplist` 的 10 字节的头部信息，`listpack` 少了指向最后一个 element 的指针

- tot-bytes：`uint32_t`，采用小端存储，表示 `listpack` 全部字节

- num-elements：`uint16_t`，采用小端存储，表示 `listpack` 包含 element 数量，当 num-elements 被设置为 65535 时表示 element 数量不可知，此时获取 element 数量需要通过扫描整个 `listpack` 

- 在 `listpack` 尾部也有一个 255 的终止符

### entry

![01](listpack.assets/01.png)

`listpack` 没有 `ziplist` 中记录前一个节点长度的字段，只记录当前节点的长度。同时为了节省内存的开销，`listpack` entry 会采用不同的编码方式保存不同大小的数据

- encoding：定义该元素的编码类型，会对不同长度的整数和字符串进行编码

  1. 当数据是小整数（0-127）时，encoding 第一位为 0，后七位表示数据

  ```
  0|xxxxxxx
  
  "\x03" -- 0000 0011 --3
  "\x12" -- 0001 0010 --18
  ```

  2. 当数据是短字符串时，高两位为 10，后 6 位表示字符串长度

  ```
  10|xxxxxx <string-data>
  
  "\x80" -- 1000 0000 --The empty string
  "\x85hello" -- 1000 0101 -- The string "hello"
  ```

  3. 当数据是 13 位有符号整数（-4096~4095）时，高三位为 110，后 13 位编码有符号整数

  ```
  110|xxxxx yyyyyyyy
  ```

  4. 当数据是中等字符串（长度 0~4095）时，高四位为 1110，后 12 位编码字符串长度

  ```
  1110|xxxx yyyyyyyy <string-data>
  ```

  5. 当数据是大字符串时，高四位为 1111，后 4 位是 0000

  ```
  1111|0000 -- <uint32_t表示字符串长度> <大字符串>
  ```

  6. 当数据是 `int16_t` 时，高四位为 1111，后 4 位是 0001
  7. 当数据是 `int24_t` 时，高四位为 1111，后 4 位是 0010
  8. 当数据是 `int32_t` 时，高四位为 1111，后 4 位是 0011
  9. 当数据是 `int64_t` 时，高四位为 1111，后 4 位是 0100

- data：实际存放的数据

- len：encoding + data 的总长度，它使用变长字段存储，每个字节只使用低 7 位存储数据，最高位用于指示是否有更多字节。低位字节在后（靠近 entry 末尾），高位字节在前。反向遍历时先读到低位字节，逐字节向前读取直到遇到最高位为 0 的字节 

```
"\x20" -- 0010 0000 表示 encoding+data 共 32 字节

500 二进制 0000 0001 1111 0100
"\x03\xf4" -- 0000 0011 1111 0100 -- 500 bytes entry length
[0]000 0011          [1]111 0100
 |                    |
 - no more bytes      - more bytes to the left!
```

## 为什么去掉了 zltail

1. 减少头部开销（10 → 6 字节） 
2. 在实际使用场景中，`listpack` 总是嵌套在 `quicklist` 或其他结构中，外层结构自身维护了 tail 指针，不需要 `listpack` 内部再提供尾部定位能力

## 遍历过程

### 正向

从第一个 entry 开始，通过 encoding 解析出数据长度，跳过 data 和 len 字段即可到达下一个 entry

对于每个 entry：

1. 读取 encoding，根据编码规则确定 encoding 占用的字节数以及 data 的长度
2. 跳过 data，到达 len 字段
3. 通过已知的 encoding + data 长度 L 反推 len 占用的字节数（L < 128 占 1 字节，L < 16384 占 2 字节，以此类推），直接跳过对应字节数
4. 到达下一个 entry 的起始位置
5. 如果读到 0xFF（255），说明到达 `listpack` 末尾，遍历结束

### 反向

从 `listpack` 末尾的 0xFF 终止符前一个字节开始，利用 len 字段向前回退

对于每个 entry（从后往前）：

1. 从当前位置逐字节向前读取 len 字段。每个字节的最高位为 1 表示还有更多字节，继续向前读，遇到最高位为 0 的字节，表示 len 字段读取完毕
2. 将读取到的各字节的低 7 位拼接，解码得到 encoding + data 的长度 L
3. 从 len 字段的起始位置向前跳 L 个字节，到达当前 entry 的起始位置
4. 此时可以正常解析当前 entry 的 encoding 和 data
5. 当前 entry 起始位置再向前一个字节，就是前一个 entry 的 len 末尾，重复步骤 1
6. 如果当前 entry 起始位置 == listpack首地址 + 6，说明已经是第一个 entry，遍历结束