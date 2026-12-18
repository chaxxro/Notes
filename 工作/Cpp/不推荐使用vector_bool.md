# 不推荐使用 vector\<bool\>

为了优化空间利用，c++98 显式地定义了 `std::vector<bool>`，其中每个 `bool` 只占用 1 bit 的空间而不是 1 byte

由于空间优化，`std::vector<bool>` 并不具备普通标准容器的所有能力和接口

## 源码分析

```cpp
// stl_bvector.h
typedef unsigned long _Bit_type;

struct _Bit_reference {
  _Bit_type* _M_p;
  _Bit_type  _M_mask;

  operator bool() const {
    return !!(*_M_p & _M_mask);
  }
};

template<typename _Alloc>
class vector<bool, _Alloc> : protected _Bvector_base<_Alloc> {
public:
  typedef bool              value_type;
  typedef _Bit_reference    reference;
  typedef bool              const_reference;
  typedef _Bit_reference*   pointer;
  typedef const bool*       const_pointer;
  
public:
  reference at(size_t __n);
  const_reference at(size_t __n);

  reference front();
  const_reference front();

  reference back(、);
  const_reference back();

  reference operator[](size_t __n);
  const_reference operator[](size_t __n);
}
```

## 分析

`std::vector<bool>` 的 `at`、`front()`、`back()` 和 `[]` 并不像普通的 `std::vector<T>` 一样返回 `T&`，而是返回一个代理对象来表示 `bool`，原因是单个 bool 值并不是独立存放的对象，而是某个机器字中的一个 bit，因此无法返回真正的 bool&

- 不能像普通元素一样稳定取得 `bool&` 

- `&v[0]` 这类用法不符合普通 `vector<T>` 的直觉
- 泛型代码中假设 `vector<T>::reference` 是 `T&` 时会出问题
- 读写单个元素可能涉及位运算和代理对象，不一定比普通字节存储更简单或更快