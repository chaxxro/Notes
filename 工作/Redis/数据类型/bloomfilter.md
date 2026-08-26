# bloomfilter

布隆过滤器用于元素存在性判断。它是一种非常节省空间的概率数据结构，运行速度快，占用内存小，但是有一定的误判率且无法删除元素

## 使用场景

- 缓存穿透防护

- 去重

## 命令

```sh
# 初始化布隆过滤器
# error_rate：误判率（如 0.01 表示 1%）
# capacity：预期容量
# EXPANSION：扩展因子（默认 2），容量满时新子过滤器容量 = 上一个 × expansion
# NONSCALING：禁止自动扩展，容量满后添加元素会报错
BF.RESERVE key error_rate capacity [EXPANSION expansion | NONSCALING] 

# 将元素添加到布隆过滤器
BF.ADD key item	
# 批量添加元素
BF.MADD key item1 item2 ...

# 如果过滤器不存在则按参数创建，然后添加元素
# NOCREATE：过滤器不存在时报错而非自动创建
BF.INSERT key [CAPACITY cap] [ERROR error_rate] [EXPANSION expansion] [NOCREATE] [NONSCALING] ITEMS item [item ...]

# 查看布隆过滤器的详细信息
# 返回：容量、已插入元素数、过滤器数量、扩展因子等
BF.INFO key 

# 检查元素是否存在
BF.EXISTS key item	
# 批量检查元素是否存在
BF.MEXISTS key item1 item2 ...

# 增量导出布隆过滤器数据，iterator 初始为 0
BF.SCANDUMP key iterator
# 导入布隆过滤器数据
BF.LOADCHUNK key iterator data
```

## 使用案例

```sh
# 初始化布隆过滤器：误判率 1%，预期 100 万个元素
BF.RESERVE product:filter 0.01 1000000

# 系统启动时，将所有已存在的商品 ID 加入过滤器
BF.MADD product:filter "product_1001" "product_1002" "product_1003" "product_1004"

# 新商品上架时同步添加
BF.ADD product:filter "product_1005"

# 请求到来时，先检查商品是否可能存在
BF.EXISTS product:filter "product_1001"
# 返回：1（可能存在，继续查缓存/数据库）

BF.EXISTS product:filter "product_9999"
# 返回：0（一定不存在，直接返回，不查数据库）

# 批量检查
BF.MEXISTS product:filter "product_1001" "product_8888" "product_1003"
# 返回：1, 0, 1

# 查看过滤器状态
BF.INFO product:filter
# 返回：Capacity 1000000, Size 1048576, Number of filters 1, Items inserted 5...
```