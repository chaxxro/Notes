# Geo

支持存储地理位置信息用来实现诸如附近位置、摇一摇这类依赖于地理位置信息的功能

## 底层编码

GEO 使用 sortedset 存储数据，将二维经纬度通过 GeoHash 算法编码为一维的 52 位整数，作为 ZSet 的 score，因此底层也是 `listpack` 和 `skiplist`

## 使用场景

1. 附近地点搜索

## 命令

```sh
# 添加地理位置
# NX：仅添加新成员，不更新已存在的
# XX：仅更新已存在的成员，不添加新的
# CH：返回被修改的成员数量（新增+更新），默认只返回新增数量
GEOADD key [NX|XX] [CH] longitude latitude member [longitude latitude member ...]

# 删除地理位置
ZREM key member

# 获取位置坐标
GEOPOS key member [member ...]

# 计算两地距离，默认 m
GEODIST key member1 member2 [m|km|mi|ft]

# 以经纬度为中心查找半径内的成员
GEORADIUS key longitude latitude radius unit [WITHCOORD] [WITHDIST] [WITHHASH] [COUNT count] [ASC|DESC]
# 以成员为中心查找半径内的成员
GEORADIUSBYMEMBER key member radius unit [WITHCOORD] [WITHDIST] [WITHHASH] [COUNT count] [ASC|DESC]
# WITHCOORD：返回成员的经纬度
# WITHDIST：返回与中心点的距离
# COUNT：限制返回结果数量
# ASC/DESC：按距离升序/降序排序

# 替代 GEORADIUS 和 GEORADIUSBYMEMBER
GEOSEARCH key [FROMMEMBER member] [FROMLONLAT longitude latitude] [BYRADIUS radius unit] [BYBOX width height unit] [ASC|DESC] [COUNT count] [WITHCOORD] [WITHDIST] [WITHHASH]
# FROMMEMBER：以成员位置为中心
# FROMLONLAT：以指定经纬度为中心
# BYRADIUS：按圆形范围搜索
# BYBOX：按矩形范围搜索

# 获取地理编码的哈希值
GEOHASH key member [member ...]
```

## 使用案例

```sh
# 添加门店位置（经度, 纬度, 名称）
GEOADD stores 116.397128 39.916527 "store_beijing_01"
GEOADD stores 116.405285 39.904989 "store_beijing_02"
GEOADD stores 121.472644 31.231706 "store_shanghai_01"
GEOADD stores 116.418757 39.917544 "store_beijing_03"

# 获取门店坐标
GEOPOS stores "store_beijing_01"
# 返回：116.397128, 39.916527

# 计算两个门店之间的距离
GEODIST stores "store_beijing_01" "store_beijing_02" km
# 返回：约 1.3km

# 搜索某坐标 3km 内的门店，按距离升序，最多返回 5 个
GEOSEARCH stores FROMLONLAT 116.400000 39.910000 BYRADIUS 3 km ASC COUNT 5 WITHCOORD WITHDIST
# 返回：store_beijing_02 0.6km, store_beijing_01 0.8km, store_beijing_03 2.1km

# 搜索某门店 5km 内的其他门店
GEOSEARCH stores FROMMEMBER "store_beijing_01" BYRADIUS 5 km ASC WITHDIST
# 返回：store_beijing_01 0km, store_beijing_02 1.3km, store_beijing_03 2.0km

# 矩形范围搜索（宽 4km，高 4km）
GEOSEARCH stores FROMLONLAT 116.400000 39.910000 BYBOX 4 4 km ASC COUNT 10 WITHDIST
```