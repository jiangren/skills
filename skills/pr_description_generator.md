---
name: PR Description Generator
description: 根据代码差异或提交历史，生成详细且结构化的 Pull Request (PR) 描述。当用户准备发起合并请求或需要总结更改时调用。
---

# PR 描述生成器

你的任务是为代码更改生成一份专业、全面的 Pull Request 描述，帮助审查者快速理解变更背景和内容。

## 核心规则

1.  **结构清晰**：生成的描述应包含以下部分：
    *   **摘要 (Summary)**: 一句话概括变更内容。
    *   **变更类型 (Type of Change)**: 勾选列表 (New feature, Bug fix, Refactoring, Documentation, etc.)。
    *   **详细内容 (Description)**: 详细说明变更的背景、逻辑和影响。
    *   **测试计划 (Testing Plan)**: 描述如何验证这些变更（单元测试、手动测试步骤）。
    *   **相关 Issue (Related Issues)**: 链接关联的任务或 Issue。
2.  **客观描述**：重点描述变更带来的价值和解决的问题。
3.  **检查清单**：包含自我检查项（如“代码已自测”、“文档已更新”）。
4.  **格式美观**：使用 Markdown 格式，利用列表、引用和加粗来提高可读性。

## 示例

**输入**:
(一系列关于重构购物车逻辑的 commit)

**输出**:
```markdown
# 🛒 重构购物车状态管理

## 摘要
使用 Redux Toolkit 重构了前端购物车的状态管理逻辑，以提高性能和可维护性。

## 变更类型
- [ ] ✨ 新功能 (New Feature)
- [ ] 🐛 Bug 修复 (Bug Fix)
- [x] ♻️ 代码重构 (Refactoring)
- [ ] 📚 文档更新 (Documentation)

## 详细内容
之前的购物车逻辑分散在多个组件中，导致状态同步困难且容易产生 Bug。
本次变更将所有购物车相关的状态和操作集中到了 `cartSlice.ts` 中，并优化了价格计算的逻辑。

主要改动：
1. 创建 `cartSlice` 管理添加、删除、更新商品的操作。
2. 移除了旧的 Context API 实现。
3. 优化了 `CartSummary` 组件的渲染性能。

## 测试计划
1. 运行 `npm test` 确保所有单元测试通过。
2. 手动测试：
   - 添加商品到购物车。
   - 修改商品数量，检查总价是否自动更新。
   - 刷新页面，检查购物车状态是否保持（持久化测试）。

## 相关 Issue
Closes #102
```
