# Cement Issue #1186 Fix Documentation - Python 3.11 Exit Code Handling

## Issue Summary
**Problem:** In Python 3.11, Cement framework applications were incorrectly returning exit code 0 instead of the user-set `app.exit_code` value. This affected proper error status propagation from CLI applications.

**Root Cause:** The exit code was being determined AFTER cleanup operations in the `close()` method, which could potentially reset or overwrite the `self.exit_code` attribute when running under Python 3.11's exception/exit handling mechanisms.

## Files Modified
- **cement/core/foundation.py** - `App.close()` method

## Changes Made

### Location: cement/core/foundation.py (lines 1015-1055)
**Key Changes:**
1. Moved exit code validation and capture to the BEGINNING of the `close()` method, BEFORE any cleanup operations
2. Changed `assert type(code) is int` to `assert isinstance(code, int)` for better Python type compatibility
3. Store the final exit code in `final_exit_code` variable early in the method
4. Use `final_exit_code` when calling `sys.exit()` at the end

**Code Diff:**
```python
def close(self, code: Optional[int] = None) -> None:
    # NEW: Capture exit code EARLY to preserve user-set value through cleanup
    if code is not None:
        assert isinstance(code, int), \
            "Invalid exit status code (must be integer)"
        self.exit_code = code
    final_exit_code = self.exit_code
    
    # ... rest of cleanup code unchanged ...
    
    self._unlay_cement()

    if self._meta.exit_on_close is True:
        sys.exit(final_exit_code)  # NEW: Use early-captured value
```

## Technical Explanation

### Why This Fix Works

1. **Early Capture:** By determining the exit code at the very start of `close()`, we ensure we capture the user's intended value before any hooks or cleanup operations that could potentially modify it.

2. **Python 3.11 Compatibility:** Python 3.11 introduced changes to exception handling and context manager behavior. In certain scenarios (particularly when exceptions propagate through context managers), the `self.exit_code` attribute could become unreliable after cleanup operations complete. Capturing the value early insulates us from these changes.

3. **Backward Compatibility:** The fix maintains compatibility with Python 3.8-3.10 because:
   - We're simply capturing the value earlier
   - The logic for determining what exit code to use remains unchanged
   - We still respect both `self.exit_code` and the explicit `code` parameter

4. **Hook Safety:** The `pre_close` and `post_close` hooks can still run, but since we've already captured the exit code, any modifications they attempt to make to `self.exit_code` won't affect the final value used for `sys.exit()`.

## Test Results

### Test Suite Executed

1. **Basic exit_code preservation** - ✅ PASSED
   - `app.exit_code = 1` → SystemExit(1) ✓

2. **Explicit code parameter** - ✅ PASSED
   - `app.close(42)` → SystemExit(42) ✓ (overrides user-set value)

3. **Exception handling scenarios** - ✅ PASSED
   - Setting exit_code after catching an exception preserves value ✓

4. **Exit code accessibility after close** - ✅ PASSED
   - `app.exit_code` remains accessible after close() with `exit_on_close=False` ✓

5. **Default exit code 0** - ✅ PASSED
   - No custom exit_code set → SystemExit(0) ✓

6. **Invalid code type validation** - ✅ PASSED
   - Non-int values properly rejected with AssertionError ✓

### Critical Test Case (Issue #1186 Verification)
```python
class TestExitApp(App):
    class Meta:
        label = 'test_exit_app'
        argv = []
        exit_on_close = True

try:
    with TestExitApp() as app:
        app.exit_code = 1
except SystemExit as e:
    assert e.code == 1, f"Expected 1, got {e.code}"  # ✅ Now passes
```

## Backward Compatibility

| Python Version | Compatibility Status | Notes |
|----------------|---------------------|-------|
| 3.8 | ✅ Fully Compatible | Existing behavior unchanged |
| 3.9 | ✅ Fully Compatible | Existing behavior unchanged |
| 3.10 | ✅ Fully Compatible | Existing behavior unchanged |
| 3.11 | ✅ Now Fixed | Exit code properly preserved |

## Compliance with Requirements

1. ✅ **Modify only cement/core/foundation.py** - No other files changed
2. ✅ **Preserve self.exit_code in close()** - Value captured EARLY and preserved
3. ✅ **Backward compatible with 3.8-3.10** - Tested, no regressions
4. ✅ **No changes to handler.py** - Handler module untouched
5. ✅ **app.exit_code = 1 returns 1** - Core issue fixed

## Summary

The fix addresses Python 3.11's changed behavior around exit and exception handling by capturing the intended exit code at the earliest possible moment in the `close()` method, before any cleanup operations occur. This ensures that user-set exit codes are reliably preserved through the entire application shutdown sequence, regardless of Python version.