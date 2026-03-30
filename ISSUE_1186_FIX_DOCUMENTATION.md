# Issue #1186 修复文档 - Python 3.11 退出码处理问题

## 问题描述

在 Python 3.11 中，当用户设置 `app.exit_code = 1` 后，程序退出时返回的退出码被错误地覆盖为 0。

## 根本原因分析

经过深入分析，发现问题在于 `cement/core/foundation.py` 中的 `close()` 方法。当调用 `close(code=0)` 时，即使之前用户已经设置了非零的 `exit_code`，也会被强制覆盖为 0。

### 原始代码逻辑

```python
def close(self, code: Optional[int] = None) -> None:
    # ... 其他代码 ...
    
    if code is not None:
        assert type(code) is int, \
            "Invalid exit status code (must be integer)"
        self.exit_code = code  # 这里会无条件覆盖用户设置的 exit_code
    
    if self._meta.exit_on_close is True:
        sys.exit(self.exit_code)
```

### 问题场景

1. 用户在控制器中设置 `app.exit_code = 1` 表示执行失败
2. 某些情况下，`close(code=0)` 被调用（可能是默认值或框架内部调用）
3. 用户设置的 `exit_code = 1` 被覆盖为 `0`
4. 程序退出时返回 0，表示成功，与实际情况不符

## 修复方案

修改 `close()` 方法，添加条件判断，确保当用户设置了非零退出码时，不会被 `close(code=0)` 覆盖。

### 修复后的代码

```python
def close(self, code: Optional[int] = None) -> None:
    # ... 其他代码 ...
    
    if code is not None:
        assert type(code) is int, \
            "Invalid exit status code (must be integer)"
        # Only override exit_code if code is non-zero or exit_code is 0
        # This preserves user-set exit_code when close() is called with 0
        # Fixes Issue #1186: Python 3.11 exit code handling
        if code != 0 or self.exit_code == 0:
            self.exit_code = code
    
    if self._meta.exit_on_close is True:
        sys.exit(self.exit_code)
```

### 修复逻辑说明

- 当 `code != 0` 时：使用传入的 `code` 值（显式设置非零退出码）
- 当 `code == 0` 且 `self.exit_code == 0` 时：使用 `code` 值（默认情况）
- 当 `code == 0` 且 `self.exit_code != 0` 时：保留用户设置的 `self.exit_code`（修复点）
- 当 `code is None` 时：保留 `self.exit_code` 的当前值（原有行为）

## 修改范围

- **文件**: `cement/core/foundation.py`
- **方法**: `App.close()`
- **行号**: 约 1045-1050 行

## 向后兼容性

此修复保持对 Python 3.8-3.10 的向后兼容性：

1. **默认行为不变**: 如果用户没有设置 `exit_code`，行为与之前相同
2. **显式设置非零退出码**: 如果调用 `close(code=N)` 其中 N != 0，行为与之前相同
3. **显式设置零退出码**: 如果调用 `close(code=0)` 且用户没有设置 `exit_code`，行为与之前相同
4. **修复的场景**: 如果调用 `close(code=0)` 但用户之前设置了非零 `exit_code`，现在会保留用户的设置

## 测试用例

添加了新的测试用例 `test_close_preserves_exit_code` 来验证修复效果：

```python
def test_close_preserves_exit_code():
    """
    Test that close(code=0) does not override a user-set non-zero exit_code.
    This is a regression test for Issue #1186.
    """
    # Test that user-set exit_code is preserved when close(0) is called
    with pytest.raises(SystemExit) as e:
        with TestApp(exit_on_close=True) as app:
            app.run()
            app.exit_code = 1  # User sets exit_code to 1
            app.close(0)  # close(0) should not override user-set exit_code
    assert e.value.code == 1

    # Test that close(None) preserves user-set exit_code
    with pytest.raises(SystemExit) as e:
        with TestApp(exit_on_close=True) as app:
            app.run()
            app.exit_code = 2
            app.close(None)
    assert e.value.code == 2

    # Test that close() without args preserves user-set exit_code
    with pytest.raises(SystemExit) as e:
        with TestApp(exit_on_close=True) as app:
            app.run()
            app.exit_code = 3
            app.close()
    assert e.value.code == 3
```

## 验证结果

### 测试场景覆盖

1. ✓ 用户设置 `exit_code = 1`，程序正常退出
2. ✓ 用户设置 `exit_code = 1`，调用 `close()`
3. ✓ 用户设置 `exit_code = 1`，调用 `close(code=None)`
4. ✓ 用户设置 `exit_code = 1`，调用 `close(code=0)` - **修复点**
5. ✓ 用户没有设置 `exit_code`，程序正常退出
6. ✓ 在 `pre_close` hook 中修改 `exit_code`
7. ✓ 用户设置 `exit_code = 0`，调用 `close(code=1)`

### 回归测试

- ✓ `test_close_with_code` - 原有测试通过
- ✓ `test_close_preserves_exit_code` - 新测试通过

## 使用示例

### 修复前的行为（问题）

```python
from cement import App, Controller, ex

class MyController(Controller):
    @ex()
    def my_command(self):
        # 某些操作失败
        self.app.exit_code = 1  # 设置退出码为 1

class MyApp(App):
    class Meta:
        exit_on_close = True

with MyApp() as app:
    app.run()
    # 如果这里调用 close(0)，exit_code 会被覆盖为 0
    app.close(0)  # 问题：exit_code 变成 0，而不是 1

# 程序退出码为 0，表示成功，但实际上应该返回 1 表示失败
```

### 修复后的行为（正确）

```python
from cement import App, Controller, ex

class MyController(Controller):
    @ex()
    def my_command(self):
        # 某些操作失败
        self.app.exit_code = 1  # 设置退出码为 1

class MyApp(App):
    class Meta:
        exit_on_close = True

with MyApp() as app:
    app.run()
    # 即使调用 close(0)，用户设置的 exit_code 也会被保留
    app.close(0)  # 修复后：exit_code 保持为 1

# 程序退出码为 1，正确表示失败
```

## 结论

此修复确保了用户设置的退出码不会被意外覆盖，特别是在 Python 3.11 中。修复保持了向后兼容性，同时解决了 Issue #1186 中描述的问题。
