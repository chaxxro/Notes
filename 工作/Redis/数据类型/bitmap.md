# bitmap

Bitmap 是一个以位为单位的数组，数组的每个单元只能存储 0 和 1

## 底层编码

Bitmap 没有独立的数据结构，底层就是 String（SDS），只是通过位操作命令来操作字符串的各个 bit 位

## 使用场景

1. 状态监控
2. 功能开关

## 命令

```sh
# 设置或清除指定偏移量上的位
# 当 key 不存在时，自动生成一个新的字符串值
# 字符串长度会自动增长，以确保它能支持指定偏移处
# offset 需小于 2^32 (512MB)
SETBIT key offset value

# 当 offset 比字符串值的长度大，或者 key 不存在时，返回 0
GETBIT key offset

# 返回 1 的数量，key 不存在则为 0
# 支持 BYTE | BIT 选项来指定 start/end 的单位（默认是 BYTE）
BITCOUNT key [start end [BYTE | BIT]] 

# 返回 [start, end] 区间内第一个等于 bit 的下标
# bit 只支持 0、1
BITPOS key bit [start [end [BYTE | BIT]]]

# 对多个 key 做并、或、异或、非计算，并将结果写入 destkey
# operation 支持 AND、OR、XOR、NOT
BITOP operation destkey key [key ...]

# 把一个字符串当作位数组，在任意偏移量上读写指定宽度的整数
# 一次调用可以包含多个子命令，按顺序执行并返回每个子命令的结果数组
# GET encoding offset 读取指定偏移量处、指定编码宽度的整数值，不修改数据
# SET encoding offset value 将指定偏移量处、指定编码宽度的位设置为 value，返回旧值
# INCRBY encoding offset increment 对指定偏移量处、指定编码宽度的整数值加上 increment，返回新值
# OVERFLOW WRAP|SAT|FAIL 设置溢出策略，仅影响其后的 INCRBY/SET 子命令
# WRAP（默认）：回绕，无符号溢出从0开始，有符号溢出从最小负数开始
# SAT：饱和，溢出后停留在类型的最大/最小值
# FAIL：失败，溢出时不执行操作，返回 nil 
# encoding 支持 u8 i16 u1 等，无符号整数最大支持 u63，有符号整数最大支持 i64
BITFIELD key [GET encoding offset] [SET encoding offset value] [INCRBY encoding offset increment] [OVERFLOW WRAP|SAT|FAIL]
```

## 使用案例

```sh
# 用户 1001 在第 1 天签到（1月1日，offset=0）
SETBIT sign:1001:2024 0 1
# 用户 1001 在第 2 天签到
SETBIT sign:1001:2024 1 1
# 用户 1001 在第 5 天签到
SETBIT sign:1001:2024 4 1

# 检查用户第 3 天是否签到
GETBIT sign:1001:2024 2
# 返回：0（未签到）

# 统计用户全年签到天数
BITCOUNT sign:1001:2024
# 返回：3

# 统计用户前 7 天的签到天数（第 0~6 位，即第 1 个字节）
BITCOUNT sign:1001:2024 0 0

# 查找用户第一次签到是哪天
BITPOS sign:1001:2024 1
# 返回：0（第 1 天）

# 统计某天所有用户的活跃情况（每天一个 key，offset 为用户 ID）
SETBIT active:2024-01-01 1001 1
SETBIT active:2024-01-01 1002 1
SETBIT active:2024-01-02 1001 1
SETBIT active:2024-01-02 1003 1

# 连续两天都活跃的用户（AND 运算）
BITOP AND active:both active:2024-01-01 active:2024-01-02
BITCOUNT active:both
# 返回：1（只有用户 1001）
```