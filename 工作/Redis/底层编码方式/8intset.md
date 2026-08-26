# intset

当一个 Set 对象只包含整数值元素，并且元素数量不多时，就会使用整数集这个数据结构作为底层实现

虽然 Set 是无序的，只保证元素的唯一性，但 `intset` 将整数按从小到大排列存储，目的是为了支持二分查找，使查找操作达到 O(log n)

`intset` 本质上是一块连续内存空间，支持高效的插入、删除和查找操作

## 数据结构

```cpp
#define INTSET_ENC_INT16 (sizeof(int16_t))
#define INTSET_ENC_INT32 (sizeof(int32_t))
#define INTSET_ENC_INT64 (sizeof(int64_t))

typedef struct intset {
    // 支持 INTSET_ENC_INT16、INTSET_ENC_INT32、INTSET_ENC_INT64
    uint32_t encoding;
    uint32_t length;    //集合包含的元素数量
    int8_t contents[];  //保存元素的数组
} intset;
```

- `contents` 的 `int8_t` 只是一个占位类型，真正的元素类型由 `encoding` 字段决定

## 普通插入

当新元素不需要触发升级时，走普通插入逻辑：

1. 二分查找定位：在有序数组中通过二分查找确定插入位置，同时判断元素是否已存在（Set 要求唯一性）
2. 扩展空间：调用 `intsetResize` 将数组扩展一个元素的位置（精确分配，不做预分配）
3. 搬移元素：将插入位置之后的所有元素向后移动一位，腾出空间
4. 写入新元素：将新值写入目标位置
5. 更新长度

```cpp
intset *intsetAdd(intset *is, int64_t value, uint8_t *success) {
    uint8_t valenc = _intsetValueEncoding(value);
    uint32_t pos;
    if (success) *success = 1;

    // 如果需要升级编码，走升级逻辑
    if (valenc > intrev32ifbe(is->encoding)) {
        return intsetUpgradeAndAdd(is,value);
    } else {
        // 二分查找：确定插入位置，同时检查元素是否已存在
        if (intsetSearch(is,value,&pos)) {
            // 元素已存在，插入失败
            if (success) *success = 0;
            return is;
        }

        // 扩展空间：精确分配 length+1 个元素的空间
        is = intsetResize(is,intrev32ifbe(is->length)+1);
        // 将 pos 及之后的元素整体后移一位，为新元素腾出位置
        if (pos < intrev32ifbe(is->length)) intsetMoveTail(is,pos,pos+1);
    }

    // 在目标位置写入新元素
    _intsetSet(is,pos,value);
    is->length = intrev32ifbe(intrev32ifbe(is->length)+1);
    return is;
}

static uint8_t intsetSearch(intset *is, int64_t value, uint32_t *pos) {
    int min = 0, max = intrev32ifbe(is->length)-1, mid = -1;
    int64_t cur = -1;

    // 空集合，直接返回位置 0
    if (intrev32ifbe(is->length) == 0) {
        if (pos) *pos = 0;
        return 0;
    } else {
        // 快速判断：如果 value 大于最大值或小于最小值，直接确定位置
        if (value > _intsetGet(is,max)) {
            if (pos) *pos = intrev32ifbe(is->length);
            return 0;
        } else if (value < _intsetGet(is,0)) {
            if (pos) *pos = 0;
            return 0;
        }
    }

    // 标准二分查找
    while(max >= min) {
        mid = ((unsigned int)min + (unsigned int)max) >> 1;
        cur = _intsetGet(is,mid);
        if (value > cur) {
            min = mid+1;
        } else if (value < cur) {
            max = mid-1;
        } else {
            break;
        }
    }

    // 找到了：返回 1，pos 为元素所在位置
    if (value == cur) {
        if (pos) *pos = mid;
        return 1;
    } else {
        // 未找到：返回 0，pos 为应插入的位置
        if (pos) *pos = min;
        return 0;
    }
}

static void intsetMoveTail(intset *is, uint32_t from, uint32_t to) {
    void *src, *dst;
    uint32_t bytes = intrev32ifbe(is->length)-from;
    uint32_t encoding = intrev32ifbe(is->encoding);

    // 根据编码类型计算源地址、目标地址和搬移字节数
    if (encoding == INTSET_ENC_INT64) {
        src = (int64_t*)is->contents+from;
        dst = (int64_t*)is->contents+to;
        bytes *= sizeof(int64_t);
    } else if (encoding == INTSET_ENC_INT32) {
        src = (int32_t*)is->contents+from;
        dst = (int32_t*)is->contents+to;
        bytes *= sizeof(int32_t);
    } else {
        src = (int16_t*)is->contents+from;
        dst = (int16_t*)is->contents+to;
        bytes *= sizeof(int16_t);
    }
    memmove(dst,src,bytes);
}
```

## 升级操作

```cpp
static intset *intsetUpgradeAndAdd(intset *is, int64_t value) {
    uint8_t curenc = intrev32ifbe(is->encoding);
    uint8_t newenc = _intsetValueEncoding(value);
    int length = intrev32ifbe(is->length);
    // 当前已经明确需要升级数据类型，那么这里就可以判断是头插还是尾插
    int prepend = value < 0 ? 1 : 0;

    // 先设置新编码
    is->encoding = intrev32ifbe(newenc);
    // 原地 realloc 扩展空间
    is = intsetResize(is, intrev32ifbe(is->length) + 1);

    // 从后往前搬移，避免覆盖
    while(length--)
        _intsetSet(is, length + prepend, _intsetGetEncoded(is, length, curenc));

    // 新元素插入头部或尾部
    if (prepend)
        _intsetSet(is, 0, value);
    else
        _intsetSet(is, intrev32ifbe(is->length), value);

    is->length = intrev32ifbe(intrev32ifbe(is->length) + 1);
    return is;
}
```

当一个新元素加入到 `intset` 里面时，如果新元素的类型比现有编码方式要长时，`intset` 需要先进行升级

1. 按新类型扩展 `contents` 数组的空间大小
2. 将 `contents` 现有的所有元素都转换成新的编码格式，并将转换后的元素放到正确的位置。内部调用的是 `zrealloc`，所以升级操作属于原地扩展，因此旧数据迁移的时候需要从后往前进行迁移
3. 插入新元素且保持数组的有序性。新元素的插入触发升级，那么新元素一定是超出当前编码范围的极值（要么是最大值，要么是最小值），所以它一定插入在数组的头部或尾部，不需要在中间查找位置

## 优缺点

- 使用连续的内存空间存储整数，这使得它在内存占用方面非常紧凑
- 使用数组来存储整数，因此查找时间复杂度 O(log n)，插入、删除需要移动元素所以时间复杂度 O(n)
- 整数是有序存储的，这使得它支持范围查询操作
- 当 `intset` 中的整数超出当前编码范围时，它会自动升级到更大的编码类型，以确保能够存储更大的整数，但是升级操作需要 O(n) 时间重新分配和搬移所有元素
- 不支持降级操作，且只能存储整数
