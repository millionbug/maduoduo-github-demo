# 码多多 GitHub 集成演示仓库

这个仓库用于演示码多多的两个 GitHub 能力：

- 设置 → 集成里的 GitHub 账号：侧栏「Issue 和 PR」看板读取这里的 Issue、PR。
- 设置 → 集成目录里的 GitHub：会话里的模型通过 GitHub MCP 工具查询和评论 Issue、PR。

## 内容

- 两条 Issue，用来观察看板的筛选和详情。
- 一个 Pull Request，用来观察 PR 状态、分支和合并操作。
- 一个小的示例脚本 `scripts/hello.js`。

## 使用说明

```bash
node scripts/hello.js
```

运行后会输出 `Hello from maduoduo GitHub demo`。

## 环境要求

Node.js 18 及以上，无需安装额外依赖。

