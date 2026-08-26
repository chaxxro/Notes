# set

Set 是一种无序的字符串集合数据类型，它允许存储唯一的字符串元素

## 底层编码

- 当 Set 中的元素全部是整数且数量不超过 `set-max-intset-entries`（默认 512）时使用 `intset`，它将所有整数存储在一段连续的有序内存中，支持二分查找，内存紧凑。当新元素不是整数，或元素数量超过阈值时自动升级为 `dict`

- 当元素数量不超过 `set-max-listpack-entries`（默认 128）且每个元素长度不超过 `set-max-listpack-value`（默认 64 字节）时使用 `listpack`，它是紧凑的连续存储结构，节省内存但查找为 O(N)。当元素数量或长度超过阈值时自动升级为 `dict`

- 当不满足上述条件时使用。基于哈希表实现，查找、插入、删除均为 O(1)，但内存占用较高

Redis 7.2 之前，不满足 `intset` 条件时直接使用 `dict`，没有 `listpack` 中间态

## 使用场景

- 去重：利用元素唯一性进行去重（如统计独立访客 UV）
- 标签系统：给用户/文章打标签，每个标签是集合中的一个元素
- 社交关系：存储关注列表、粉丝列表
  - 共同好友 / 共同关注：`SINTER`
  - 可能认识的人：`SDIFF`
  - 是否关注：`SISMEMBER`
- 抽奖：`SRANDMEMBER` 随机抽取（不移除），`SPOP` 抽取并移除（不可重复中奖）
- 权限/黑白名单：利用 `SISMEMBER` O(1) 判断是否在集合中

## 命令

```sh
# 将元素添加进集合
SADD key member [member ...]

# 随机移除
SPOP key [count]
# 移除元素
SREM key member [member ...]

# 返回随机元素
# count 正数则不允许重复
# count 负数则允许重复
SRANDMEMBER key [count]
# 将 src 元素 member 移动到 dst
SMOVE source destination member

# 获取集合元素数量
SCARD key
# 检测元素是否在集合中
SISMEMBER key member
SMISMEMBER key member [member ...]
# 获取集合所有元素
SMEMBERS key
# 见 SCAN
SSCAN key cursor [MATCH pattern] [COUNT count]

# 返回第一个 key 与其他 key 的差集
SDIFF key [key ...]
# 将差集存在 destination
SDIFFSTORE destination key [key ...]

# 交集
SINTER key [key ...]
SINTERSTORE destination key [key ...]
# 返回交集的基数（元素数量）而不返回具体元素
SINTERCARD numkeys key [key ...] [LIMIT limit]

# 并集
SUNION key [key ...]
SUNIONSTORE destination key [key ...]
```

## 使用案例

```sh
# === 社交关系 ===
# 用户 A 关注了 B、C、D
SADD user:1001:following "user_B" "user_C" "user_D"
# 用户 B 关注了 C、D、E
SADD user:1002:following "user_C" "user_D" "user_E"

# 共同关注
SINTER user:1001:following user:1002:following
# 返回：user_C, user_D

# 推荐关注（A 没关注但 B 关注了的人）
SDIFF user:1002:following user:1001:following
# 返回：user_E

# 判断 A 是否关注了 B
SISMEMBER user:1001:following "user_B"
# 返回：1（是）

# === 抽奖系统 ===
# 添加参与抽奖的用户
SADD lottery:2024 "user_A" "user_B" "user_C" "user_D" "user_E"

# 随机抽取 2 名中奖者（不移除，可重复抽奖）
SRANDMEMBER lottery:2024 2
# 返回：user_C, user_A

# 抽取 1 名一等奖（移除，不可重复中奖）
SPOP lottery:2024 1
# 返回：user_D（已从集合中移除）
```