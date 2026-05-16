# go-assert

基于 Go 泛型的业务断言库，提供丰富的运行时断言功能，支持自定义错误处理

## 安装

```bash
go get github.com/kamalyes/go-assert
```

## 快速开始

```go
package main

import "github.com/kamalyes/go-assert"

func main() {
    assert.Equal(42, 42)                          // 通过
    assert.NotNil(&someValue)                      // 通过
    assert.True(1 > 0, "basic math should work")  // 通过，带自定义消息
}
```

## API 文档

### 错误处理

| 函数/类型 | 说明 |
|-----------|------|
| `SetGlobalHandler(handler ErrorHandler)` | 设置全局错误处理器 |
| `AssertionError` | 断言错误类型 |
| `ErrorHandler` | 自定义错误处理函数类型 `func(err *AssertionError)` |

默认情况下，断言失败会直接 `panic`你可以通过 `SetGlobalHandler` 设置自定义处理逻辑，例如记录日志后返回错误、发送告警等

```go
assert.SetGlobalHandler(func(err *assert.AssertionError) {
    log.Printf("Assertion failed: %s", err)
})
```

### 基础断言

| 函数 | 说明 |
|------|------|
| `True(condition bool, message ...string)` | 断言条件为真 |
| `False(condition bool, message ...string)` | 断言条件为假 |

### 相等性断言

| 函数 | 说明 |
|------|------|
| `Equal[T comparable](expected, actual T, message ...string)` | 断言两个值相等（泛型，支持可比较类型） |
| `NotEqual[T comparable](expected, actual T, message ...string)` | 断言两个值不相等 |
| `DeepEqual(expected, actual interface{}, message ...string)` | 断言两个值深度相等（适用于 slice、map、struct 等） |
| `NotDeepEqual(expected, actual interface{}, message ...string)` | 断言两个值深度不相等 |

### Nil 断言

| 函数 | 说明 |
|------|------|
| `Nil(value interface{}, message ...string)` | 断言值为 nil |
| `NotNil(value interface{}, message ...string)` | 断言值不为 nil |

`Nil` 和 `NotNil` 正确处理了 typed nil 问题，对于指针、接口、slice、map、channel、函数类型，会使用 `reflect` 进行 `IsNil()` 检查

### 空值断言

| 函数 | 说明 |
|------|------|
| `Empty(value interface{}, message ...string)` | 断言值为空（支持 string、slice、map、array、channel） |
| `NotEmpty(value interface{}, message ...string)` | 断言值不为空 |

### 零值断言

| 函数 | 说明 |
|------|------|
| `Zero[T comparable](value T, message ...string)` | 断言值为类型零值 |
| `NotZero[T comparable](value T, message ...string)` | 断言值不为类型零值 |

```go
assert.Zero(0)          // 通过
assert.Zero("")         // 通过
assert.NotZero(42)      // 通过
assert.NotZero("hello") // 通过
```

### 数值比较断言

支持 `int`、`int64`、`float32`、`float64` 类型

| 函数 | 说明 |
|------|------|
| `Greater[T](a, b T, message ...string)` | 断言 a > b |
| `GreaterOrEqual[T](a, b T, message ...string)` | 断言 a >= b |
| `Less[T](a, b T, message ...string)` | 断言 a < b |
| `LessOrEqual[T](a, b T, message ...string)` | 断言 a <= b |
| `InRange[T](value, min, max T, message ...string)` | 断言 value 在 [min, max] 范围内 |
| `NotInRange[T](value, min, max T, message ...string)` | 断言 value 不在 [min, max] 范围内 |

### 字符串断言

| 函数 | 说明 |
|------|------|
| `Contains(str, substr string, message ...string)` | 断言字符串包含子串 |
| `NotContains(str, substr string, message ...string)` | 断言字符串不包含子串 |
| `HasPrefix(str, prefix string, message ...string)` | 断言字符串有指定前缀 |
| `HasSuffix(str, suffix string, message ...string)` | 断言字符串有指定后缀 |

### 集合断言

| 函数 | 说明 |
|------|------|
| `InSlice[T comparable](value T, slice []T, message ...string)` | 断言值在切片中 |
| `NotInSlice[T comparable](value T, slice []T, message ...string)` | 断言值不在切片中 |
| `Length(value interface{}, expectedLen int, message ...string)` | 断言容器长度为指定值 |

### 错误断言

| 函数 | 说明 |
|------|------|
| `Error(err error, message ...string)` | 断言错误不为 nil |
| `NoError(err error, message ...string)` | 断言错误为 nil |
| `ErrorIs(err, target error, message ...string)` | 断言错误是指定类型（使用 `errors.Is`） |

### Panic 断言

| 函数 | 说明 |
|------|------|
| `Panic(fn func(), message ...string)` | 断言函数会 panic |
| `NotPanic(fn func(), message ...string)` | 断言函数不会 panic |

### 类型断言

| 函数 | 说明 |
|------|------|
| `Type(value interface{}, expectedType interface{}, message ...string)` | 断言值的类型与期望类型一致 |
| `Implements(value interface{}, interfaceType interface{}, message ...string)` | 断言类型实现了指定接口 |

```go
assert.Type(42, 0, "expected int type")           // 通过
assert.Type("hello", "", "expected string type")  // 通过

var w io.Writer = os.Stdout
assert.Implements(w, (*io.Writer)(nil))           // 通过
```

## 自定义错误处理

默认情况下断言失败会触发 `panic(AssertionError)`你可以通过 `SetGlobalHandler` 覆盖此行为：

```go
assert.SetGlobalHandler(func(err *assert.AssertionError) {
    fmt.Println("断言失败:", err.Error())
    // 根据需要处理：记录日志、发送通知、返回错误等
})
```

## 许可证

Copyright (c) 2025 by kamalyes, All Rights Reserved.
