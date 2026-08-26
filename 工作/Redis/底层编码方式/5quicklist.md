# quicklist

List 对象底层在 Redis 3.2 的时候改由 `quicklist` 数据结构实现，它是一个双向链表

1. `list` 的问题：内存碎片、保存前后节点指针导致内存开销大

2. `ziplist` 有连锁更新造成的性能隐患

## Redis 3.2~6.x

### 数据结构

链表中的每个元素是一个 `ziplist`

`quicklist` 通过控制每个链表节点中的 `ziplist` 的大小或者元素个数，来规避连锁更新的问题，从而提供了更好的访问性能。又因为 List 的访问模式通常集中在两端（LPUSH/RPUSH/LPOP/RPOP），中间节点访问频率低，所以可以压缩中间节点来节省内存

```cpp
// 一个 node 占 32 个字节
typedef struct quicklistNode {
    struct quicklistNode *prev;
    struct quicklistNode *next;
    unsigned char *zl;  // 数据指针，数据没有压缩时指向 ziplist，否则指向 quicklistLZF
    unsigned int sz;  // ziplist 原始字节数（被压缩也记录原始大小）
    unsigned int count : 16;     // ziplist 中 entry 数量
    unsigned int encoding : 2;   // 1 表示没有压缩，2 表示使用 LZF 算法压缩
    unsigned int container : 2;  // 固定为 2 表示使用 ziplist 作为数据容器
    unsigned int recompress : 1; // 数据压缩后被临时解压，将这个字段置为 1，后面有机会再将数据压缩
    unsigned int attempted_compress : 1; // node can't compress; too small
    unsigned int extra : 10; // 扩展字段
} quicklistNode;

typedef struct quicklistLZF {
    unsigned int sz; // compressed 长度
    char compressed[];
} quicklistLZF;

typedef struct quicklistBookmark {
    quicklistNode *node;
    char *name;
} quicklistBookmark;

// 在 64 位系统下占 40 个字节
typedef struct quicklist {
    quicklistNode *head;  // 指向头节点
    quicklistNode *tail;  // 指向尾节点
    unsigned long count;  // 所有 ziplist 中 entry 的数量
    unsigned long len;    // quicklistNodes 数量
    int fill : 16;  // 单个 ziplist 大小阈值，存放 list-max-ziplist-size
    unsigned int compress : 16; // 压缩深度，默认 0 表示不压缩，否则两端各 compress 个节点不压缩，中间的节点使用 LZF 压缩，实际深度由 list-compress-depth 决定
    unsigned int bookmark_count: 4;
    quicklistBookmark bookmarks[];
} quicklist;

#define FILL_MAX ((1 << (QL_FILL_BITS - 1)))
#define COMPRESS_MAX ((1 << (QL_COMP_BITS - 1)))
```

- `fill` 不同取值表示不同 `ziplist` 大小阈值
  1. 大于 0 时表示 `ziplist` 中的最大 entry 数
  2. -1 表示 `ziplist` 的字节大小不能超过 4kb
  3. -2 表示 `ziplist` 的字节大小不能超过 8kb，-2 是默认值
  4. -3 表示 `ziplist` 的字节大小不能超过 16kb
  5. -4 表示 `ziplist` 的字节大小不能超过 32kb
  6. -5 表示 `ziplist` 的字节大小不能超过 64kb
- `compress` 控制 LZF 压缩深度

```
compress = 0:  [不压缩] [不压缩] [不压缩] [不压缩] [不压缩]

compress = 1:  [不压缩] [LZF压缩] [LZF压缩] [LZF压缩] [不压缩]
                 head                                tail

compress = 2:  [不压缩] [不压缩] [LZF压缩] [不压缩] [不压缩]
                 head端保留2个             tail端保留2个 
```





![01](quicklist.assets/01.png)

### 插入过程

在向 `quicklist` 添加一个元素的时候，不会像普通的链表那样，直接新建一个链表节点，而是会检查插入位置的 `ziplist` 是否能容纳该元素：

1. `fill > 0`：检查 `node->count < fill`（entry 数量未达上限）
2. `fill < 0`：检查 `node->sz + 新元素编码后大小 <= size_limit`（字节大小未超阈值）
3. 如果能容纳就直接保存到 `quicklistNode` 结构里的 `ziplist`，如果不能容纳会新建一个新的 `quicklistNode` 结构
4. 如果是中间插入非头尾插入，且目标节点已满，还需要考虑分裂节点的问题
5. 如果 `compress > 0`，插入完成后需要检查相关节点是否处于应该被压缩的位置，如果是则对其进行 LZF 压缩

### 退化分析

`quicklistNode` 中的 `ziplist` 越短，内存碎片增多，影响存储效率。当一个 `ziplist` 只存一个元素时，`quicklist` 又退化成双向链表

`quicklistNode` 中的 `ziplist` 越长，为 `ziplist` 分配大的连续的内存空间难度也就越大，会造成很多小块的内存空间被浪费

当 `quicklist` 只有一个节点，元素都存在一个 `ziplist` 上时，`quicklist`又退化成 `ziplist` 了

可以在 redis.conf 中通过如下参数 list-max-ziplist-size 来决定 `ziplist` 能存的节点元素

## Redis 7.0+

Redis 7.0 将 `quicklist` 内部的 `ziplist` 替换为 `listpack`，彻底消除了连锁更新问题



```cpp
// 一个 node 占 40 个字节
typedef struct quicklistNode {
    struct quicklistNode *prev;
    struct quicklistNode *next;
    unsigned char *entry;       // 数据指针，指向 listpack 或 quicklistLZF（不再叫 zl）
    size_t sz;                  // listpack 原始字节数（改为 size_t，8 字节）
    unsigned int count : 16;
    unsigned int encoding : 2;  // 1=RAW, 2=LZF
    unsigned int container : 2; // 2 = PACKED，表示使用 listpack
    unsigned int recompress : 1;
    unsigned int attempted_compress : 1;
    unsigned int dont_compress : 1;  // 新增：标记该节点不要压缩
    unsigned int extra : 9;          // 从 10 改为 9
} quicklistNode;

// quicklist 结构体保持不变（40 字节）
typedef struct quicklist {
    quicklistNode *head;
    quicklistNode *tail;
    unsigned long count;
    unsigned long len;
    signed int fill : QL_FILL_BITS;       // 存放 list-max-listpack-size
    unsigned int compress : QL_COMP_BITS;  // 存放 list-compress-depth
    unsigned int bookmark_count: 4;
    quicklistBookmark bookmarks[];
} quicklist;
```

### 为什么用 listpack 替换 ziplist

1. listpack 没有 `prev_len` 字段，不存在因前一个 entry 大小变化而导致后续 entry 逐个扩展的问题
2. listpack 仍然是连续内存存储，内存效率与 ziplist 相当
3. listpack 通过每个 entry 末尾的 `element-total-len` 字段实现反向遍历，该字段编码自身长度，不依赖前一个 entry 的大小 
