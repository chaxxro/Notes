# hyperloglog

 HyperLogLog 是一种基数算法，可以利用极小的内存空间完成去重计数的统计

- 内存占用量非常小，内部有稀疏编码（sparse） 和 密集编码（dense）两种方式
- 初始使用稀疏编码，通常只有几十到几百字节
- 元素增多、稀疏编码超过 hll-sparse-max-bytes（默认 3000 字节）时，自动转为密集编码，此时固定占用 12KB，可以统计 2^64 个元素
- 存在错误率，标准误差是 0.81%
- 不能查询单条数据，不能删除元素

## 对比

- HashMap：算法简单，统计精度高，对于少量数据建议使用，但是对于大量的数据会占用很大内存空间
- BitMap：虽然内存占用要比 HashMap 少，但是对于大量数据还是会占用较大内存，要求 ID 为整数且最大值不能过大，否则会浪费大量空间
- HyperLogLog：存在一定误差，占用内存少

## 使用场景

- UV 统计（独立访客数）

- 日活/月活用户数

- 搜索关键词去重计数

- 大规模数据集的基数估算（如统计某个 API 被多少不同 IP 访问）

## 命令

```sh
# 添加
# 如果近似基数因为 PFADD 出现了变化，那么命令返回 1，否则返回 0
# element 可以是任意字符串
PFADD key [element [element ...]]

# 获取近似基数（去重后的数量）
PFCOUNT key [key ...]
# 当使用多个键调用时，会将所有 key 内部合并到一个临时 HyperLogLog 中，返回所传递的 HyperLogLog 联合的近似基数

# 合并
# 如果 destkey 已存在，会将其也作为源之一参与合并
PFMERGE destkey sourcekey [sourcekey ...]
```

## 使用案例

```sh
# 记录每日访客（每天一个 key）
PFADD uv:2024-01-01 "user_A" "user_B" "user_C"
PFADD uv:2024-01-01 "user_A" "user_D"
# user_A 重复访问，自动去重

# 查询当天 UV
PFCOUNT uv:2024-01-01
# 返回：4（user_A, user_B, user_C, user_D）

# 第二天的访客
PFADD uv:2024-01-02 "user_A" "user_E" "user_F"

# 查询两天合计 UV（自动去重）
PFCOUNT uv:2024-01-01 uv:2024-01-02
# 返回：6（A, B, C, D, E, F）

# 合并为周报 UV
PFMERGE uv:week01 uv:2024-01-01 uv:2024-01-02
PFCOUNT uv:week01
# 返回：6
```