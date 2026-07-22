# 架构说明

## 分层设计

本 Skill 采用 **分层叠加** 架构，将"技能本体"与"用户数据"分离：

```
~/.hermes/
├── skills/research/policy-search-china/     ← 系统空间（只读，更新替换）
│   ├── SKILL.md
│   ├── scripts/
│   │   ├── init.py
│   │   └── rebuild_policy_html.py
│   └── cache/  (50条预装索引 + HTML原文)
│
└── data/policy-search-china/               ← 用户空间（读写，永不覆盖）
    ├── cache/    (用户新增/修改的条目)
    └── config/   (用户偏好配置)
```

| 空间 | 路径 | 特性 |
|------|------|------|
| **系统空间** | `skills/research/policy-search-china/` | 只读，更新时整体替换 |
| **用户空间** | `data/policy-search-china/` | 读写，永不覆盖 |

## 搜索优先级

```
用户空间 cache/*.json
    ↓ 未命中
系统空间 cache/*.json
    ↓ 未命中
联网搜索 → 结果写入用户空间
```

## 合并规则（按 doc_number 去重）

- 用户空间条目 **优先于** 系统空间同 doc_number 条目
- 仅用户空间有的 → 保留
- 仅系统空间有的 → 保留
- 更新后系统空间新增的预装条目会被用户看到（除非有同名冲突）

## 缓存文件结构

| 缓存文件 | 覆盖范围 |
|---------|---------|
| `nea.json` | 国家能源局 |
| `miit.json` | 工信部 |
| `gov.json` | 国务院、中国政府网 |
| `ndrc.json` | 发改委、国家数据局 |
| `sasac.json` | 国资委 |
| `cac.json` | 网信办 |

## 更新安全

| 内容 | 更新后 |
|------|--------|
| SKILL.md / scripts/ | 替换为新版 |
| 系统预装缓存 | 替换为新版 |
| 用户新增的条目 | **保留** |
| 用户修改过的条目 | **保留，优先于系统版** |
| 用户配置 | **保留** |
