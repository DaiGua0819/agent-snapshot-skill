# 智能体 Snapshot Skill

这个 Codex skill 用多个 Markdown 文档记录智能体执行任务时的阶段性快照，方便在上下文过长、会话重启或换新智能体时快速恢复项目记忆。

## 主要作用

- 记录智能体做了什么修改。
- 记录修改涉及哪些文件。
- 记录修改目的、问题背景和实现细节。
- 记录验证命令和结果。
- 记录当前上下文、未完成事项和下一步建议。
- 生成可以直接发给新会话的 handoff 文档。

## 默认快照目录

```text
docs/agent-snapshots/
  README.md
  handoff/
    CURRENT_CONTEXT.md
  archive/
    YYYY-MM-DD-topic.md
```

## 安装方式

把本仓库作为 Codex skill 安装到：

```text
C:\Users\<你的用户名>\.codex\skills\agent-snapshot-journal
```

或者使用 Codex skill installer 从 GitHub 仓库安装。

## 使用场景

当你需要智能体记录当前工作状态时，可以这样说：

```text
请使用 agent-snapshot-journal 记录当前修改和交接上下文。
```

这个 skill 会优先更新 `docs/agent-snapshots/handoff/CURRENT_CONTEXT.md`，并把一组相关修改归档到 `docs/agent-snapshots/archive/`，避免一个小修改就创建一个新文件。

## 设计原则

- 快照是交接记忆，不替代正式项目文档。
- 一个 Markdown 文件可以记录多个相关修改。
- 必须记录失败的检查和原因。
- 避免粘贴完整 diff，除非用户明确要求。
- 记录要足够具体，让新会话能继续工作。
