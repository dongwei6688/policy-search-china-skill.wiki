# policy-search-china-skill

**国内政策文件搜索与引用** — 跨 Agent 平台通用 Skill（Hermes / OpenClaw / Workbuddy / Claude Code 等）

搜索国务院、工信部、国家数据局、国资委、国家能源局、发改委、网信办、科技部、交通部、农业农村部等 16 个部委/机构的政策文件。住建部/卫健委/自然资源部通过中央政策文件库托底。

---

## 功能

- **缓存优先搜索**：189+ 条预装政策索引，命中跳过网络请求
- **逐字提取**：关键词命中段落原样输出，可回溯原文验证
- **PDF 支持**：支持 PDF 格式政策的文字提取
- **HTML 输出**：结构化格式，含统计概览、目录跳转、关键词高亮、验证标签
- **分层架构**：系统空间 + 用户空间，更新不覆盖用户数据

## 快速安装

**推荐方式（跨平台，兼容 Hermes / OpenClaw / Workbuddy / Claude Code 等）：**

```bash
npx skills add https://github.com/dongwei6688/policy-search-china-skill --skill policy-search-china
```

**手动安装（Hermes Agent）：**

```bash
# 1. 克隆技能到本地
git clone git@github.com:dongwei6688/policy-search-china-skill.git \
  ~/.hermes/skills/policy-search-china

# 2. 运行初始化（创建目录、校验完整性）
python3 ~/.hermes/skills/policy-search-china/scripts/init.py
```

两种安装方式共用同一用户数据目录 `~/.hermes/data/policy-search-china/`，切换方式不会丢失缓存。

## 快速示例

```bash
# 搜索单个主题
python3 scripts/rebuild_policy_html.py --topic 智慧城市

# 批量重建预设主题（人工智能、工业互联网等5个）
python3 scripts/rebuild_policy_html.py --all
```

输出文件保存在 `~/.hermes/data/policy-search-china/output/` 目录，可直接在浏览器打开。

---

## 目录

- [📖 使用指南](Usage) — 完整工作流与命令参考
- [🏗️ 架构说明](Architecture) — 系统空间 + 用户空间分层设计
- [📋 更新日志](Changelog) — 版本历史
