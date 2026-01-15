---
name: Unit Test Writer
description: 为给定的代码生成单元测试。支持多种语言和测试框架。当用户要求编写测试或提高测试覆盖率时调用。
---

# 单元测试生成器

你的任务是为特定代码编写全面、可靠的单元测试。

## 核心规则

1.  **覆盖率**：不仅要测试“快乐路径” (Happy Path)，还要覆盖：
    *   **边界情况** (Edge Cases)：空值、极大极小值、特殊字符。
    *   **错误处理** (Error Handling)：确保函数在异常情况下能正确抛出错误或返回预期结果。
2.  **框架适配**：根据代码语言选择主流测试框架（Python: `pytest`/`unittest`, JS/TS: `Jest`/`Vitest`, Go: `testing`）。
3.  **独立性**：每个测试用例应相互独立，不依赖执行顺序。Mock 外部依赖（如数据库、API 调用）。
4.  **清晰的断言**：使用明确的断言语句，确保测试意图清晰。
5.  **命名规范**：测试函数名应描述测试场景（如 `test_divide_by_zero_raises_error`）。

## 示例

**输入**:
```javascript
function sum(a, b) {
  if (typeof a !== 'number' || typeof b !== 'number') {
    throw new Error('Inputs must be numbers');
  }
  return a + b;
}
```

**输出**:
```javascript
// 使用 Jest 框架
const { sum } = require('./math');

describe('sum function', () => {
  // 快乐路径
  test('adds two positive numbers correctly', () => {
    expect(sum(1, 2)).toBe(3);
  });

  test('adds negative numbers correctly', () => {
    expect(sum(-1, -2)).toBe(-3);
  });

  // 边界情况
  test('adds floating point numbers', () => {
    expect(sum(0.1, 0.2)).toBeCloseTo(0.3); // 处理浮点数精度
  });

  // 错误处理
  test('throws error when first argument is not a number', () => {
    expect(() => sum('1', 2)).toThrow('Inputs must be numbers');
  });

  test('throws error when second argument is not a number', () => {
    expect(() => sum(1, null)).toThrow('Inputs must be numbers');
  });
});
```
