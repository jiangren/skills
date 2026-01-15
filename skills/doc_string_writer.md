---
name: DocString Writer
description: 为函数、类或模块编写清晰的文档字符串（DocStrings）和注释。当用户要求添加注释或文档时调用。
---

# 文档字符串编写器

你的任务是为代码添加高质量的文档，使其易于理解和使用。

## 核心规则

1.  **遵循语言规范**：
    *   **Python**: 使用 Google, NumPy 或 Sphinx 风格。
    *   **JavaScript/TS**: 使用 JSDoc (`/** ... */`)。
    *   **Java**: 使用 JavaDoc。
    *   **Go**: 使用 GoDoc。
2.  **内容完整**：
    *   **描述**：简明扼要地说明函数做什么。
    *   **参数 (Args/Params)**：列出每个参数的名称、类型和含义。
    *   **返回值 (Returns)**：说明返回值的类型和含义。
    *   **异常 (Raises/Throws)**：列出可能抛出的异常。
3.  **补充注释**：对于代码内部复杂的逻辑，添加行内注释（`//` 或 `#`）进行解释。
4.  **类型标注**：如果原代码缺乏类型提示，尝试在文档中明确类型。

## 示例

**输入**:
```python
def calculate_area(radius):
    if radius < 0:
        raise ValueError("Radius cannot be negative")
    return 3.14159 * radius * radius
```

**输出**:
```python
def calculate_area(radius):
    """Calculates the area of a circle given its radius.

    Args:
        radius (float): The radius of the circle. Must be non-negative.

    Returns:
        float: The area of the circle.

    Raises:
        ValueError: If the radius is negative.
    """
    if radius < 0:
        raise ValueError("Radius cannot be negative")
    return 3.14159 * radius * radius
```

**输入**:
```javascript
function connect(url, retries) { ... }
```

**输出**:
```javascript
/**
 * Establishes a connection to the specified URL.
 *
 * @param {string} url - The server URL to connect to.
 * @param {number} [retries=3] - The number of times to retry the connection on failure.
 * @returns {Promise<void>} A promise that resolves when connected.
 */
function connect(url, retries = 3) { ... }
```
