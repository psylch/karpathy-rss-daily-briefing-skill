# karpathy-rss-daily-briefing

[English](README.md)

Fetches Andrej Karpathy's curated RSS feed, reads ALL original articles, and generates a themed daily briefing document with citation links. This skill should be used when the user asks to generate a Karpathy RSS daily report, fetch Karpathy's curated RSS updates, or create an AI/tech daily briefing based on Karpathy's sources. Trigger phrases include "Karpathy 日报", "Karpathy RSS", "生成日报", "RSS briefing", "Karpathy daily".

## 安装

### 通过 skills.sh（推荐）

```bash
npx skills add psylch/karpathy-rss-daily-briefing-skill -g -y
```

### 手动安装

```bash
git clone https://github.com/psylch/karpathy-rss-daily-briefing-skill.git ~/.claude/skills/karpathy-rss-daily-briefing
```

安装后需重启 agent。

## 前置条件

- Any AI coding agent that supports [skills.sh](https://skills.sh/) (Claude Code, Cursor, Windsurf, etc.)

## 使用方法

技能会根据上下文自动激活。也可以直接描述需求来触发。

<!-- TODO: 添加具体使用示例和触发词 -->

## 许可证

MIT
