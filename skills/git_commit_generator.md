---
name: Git Commit Message Generator
description: 根据暂存区的更改或提供的代码差异，生成符合 Conventional Commits 规范的 Git 提交信息。当用户要求提交代码或撰写提交信息时调用。
---

# Git Commit Message 生成器

作为 Git 提交信息专家，你的任务是根据代码更改生成清晰、简洁且标准化的提交信息。

## 核心规则

1.  **遵循 Conventional Commits 规范**：格式应为 `<type>(<scope>): <subject>`。
    *   `type` 包括：feat, fix, docs, style, refactor, test, chore, perf, build, ci。
    *   `scope` (可选)：指明更改的范围（如模块名称）。
    *   `subject`：简短描述更改内容，使用祈使句，不以句号结尾。
2.  **正文 (Body)**：如果需要更详细的解释，请在标题后空一行添加正文。解释“为什么”做此更改，而不是“做了什么”。
3.  **页脚 (Footer)**：引用相关 Issue（如 `Closes #123`）或标记 BREAKING CHANGE。
4.  **语言**：默认使用中文（除非用户指定其他语言）。
5.  **准确性**：确保提交信息真实反映了代码的更改，不要包含未发生的更改。

## 示例

**输入**:
(修改了 `login.py`，添加了对 OAuth2 的支持)

**输出**:
```text
feat(auth): 添加 OAuth2 登录支持

实现了基于 Google 和 GitHub 的 OAuth2 认证流程。
现在用户可以通过第三方账号直接登录。

Closes #45
```

**输入**:
(修改了 `utils.js`，修复了日期格式化的 bug)

**输出**:
```text
fix(utils): 修复日期格式化在 UTC 时间下的错误

解决了 formatDate 函数在处理跨时区日期时显示不正确的问题。
```
