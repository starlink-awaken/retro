# Retro - 复盘知识系统

**一站式复盘解决方案**：复盘工具 + 知识库 + 场景引擎 + PAI Gateway 集成

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📖 简介

Retro 是一个完整的复盘知识系统，从真实项目中提炼核心原则和最佳实践，帮助团队：

- 🔄 **复盘项目** - 快速回顾任务，提炼经验教训
- 📚 **查询知识** - 搜索核心原则和最佳实践
- 🎯 **场景推荐** - 根据场景动态推荐行动
- ⚠️ **自动提醒** - 关键决策点自动触发警告

## 🎯 核心功能

| 功能 | 命令 | 说明 |
|------|------|------|
| **复盘项目** | `/retro "项目描述"` | 快速复盘，提炼教训 |
| **查询原则** | `/principles "关键词"` | 搜索核心原则 |
| **场景分析** | `/scenario "场景"` | 场景引擎分析 |
| **检查清单** | `/checklist` | 项目启动前检查 |
| **案例查询** | `/case "项目名"` | 查看历史案例 |
| **知识提醒** | `/reminder "场景"` | 获取场景提醒 |

## 📚 10 条核心原则

| # | 原则 | 级别 | 一句话 |
|---|------|------|--------|
| 1 | 用户需求验证 | 铁律 | 没问过用户 = 猜 |
| 2 | ROI 保守主义 | 铁律 | 乐观是幻想，保守是智慧 |
| 3 | XY Problem 警惕 | 金律 | 问 5 次"为什么"再动手 |
| 4 | 多代理分析 ROI | 建议 | 花小钱防大祸 |
| 5 | 竞品沉默 | 银律 | 90% 有原因 |
| 6 | 文档金字塔 | 建议 | 5% 结论，20% 方案，75% 细节 |
| 7 | 隐性成本 | 银律 | 算到的成本只是冰山 |
| 8 | 可测量 | 金律 | 模糊 = 无效 |
| 9 | 技术选型 | 铁律 | 先 POC 再上车 |
| 10 | 分阶段决策 | 银律 | 每个阶段必须有退出点 |

## 📁 项目结构

```
retro/
├── README.md              # 本文件
├── LICENSE               # MIT 许可证
├── .gitignore            # Git 忽略配置
├── CHANGELOG.md         # 版本变更
├── CONTRIBUTING.md       # 贡献指南
├── knowledge/           # 知识库
│   ├── principles/       # 核心原则
│   │   └── core.json     # 10 条核心原则
│   ├── cases/           # 案例库
│   │   └── cases.json    # 历史案例
│   └── scenarios/       # 场景配置
│       └── scenarios.json # 8 个预定义场景
├── skill/               # Skill 入口
│   └── SKILL.md         # Skill 定义
├── tools/               # CLI 工具
│   ├── retro.ts         # 复盘 CLI
│   ├── query.ts         # 原则查询
│   └── scenario.ts       # 场景引擎
├── gateway/             # Gateway 集成
│   └── rules.yaml       # 触发规则
└── docs/                # 文档
    └── examples.md      # 使用示例
```

## 🚀 快速开始

### 方式 1：PAI Skills 安装

```bash
# 复制到 PAI skills 目录
cp -r retro ~/.claude/skills/Retro
```

### 方式 2：直接使用 CLI

```bash
# 复盘项目
bun tools/retro.ts "完成了 Context Compression 项目分析"

# 查询原则
bun tools/query.ts "用户需求"

# 场景分析
bun tools/scenario.ts "启动新项目"
```

## 🎮 使用示例

### 示例 1：复盘项目

```bash
$ bun tools/retro.ts "完成了 BMad 安装"

╔══════════════════════════════════════════════════════╗
║              📋 复盘结果                          ║
╚══════════════════════════════════════════════════════╝

项目: 完成了 BMad 安装

核心教训:
1. 技术选型未验证 - clack/prompts 库有 bug
2. 缺少 POC 验证 - 浪费 30 分钟

改进建议:
1. 先做 POC 再上生产
2. 检查依赖健康度

关联原则:
- 技术选型验证律
```

### 示例 2：查询原则

```bash
$ bun tools/query.ts "技术选型"

🔍 搜索: "技术选型"

找到 1 条原则:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**9. 技术选型验证律** [铁律]

📝 先 POC 再上车

**验证清单**:
[ ] 最小 POC 完成 (2 小时内)
[ ] 依赖健康检查
[ ] 替代方案备选
[ ] 失败回滚计划
```

### 示例 3：场景分析

```bash
$ bun tools/scenario.ts "我想启动一个新项目"

╔══════════════════════════════════════════════╗
║              🎯 场景分析结果                  ║
╚══════════════════════════════════════════════╝

场景: 启动新项目

推荐原则:
- 用户需求验证
- 分阶段决策框架
- 可测量 = 可管理

关键问题:
1. 用户真正需要什么？
2. 如何验证我们的假设？
3. 什么时候是 Go/No-Go 点？

行动建议:
1. 制定用户调研计划 (≥5 访谈)
2. 设置里程碑和决策点
3. 定义成功指标
```

## 🎯 8 个预定义场景

| 场景 | 关键词 | 推荐原则 |
|------|--------|---------|
| 启动新项目 | "新项目", "启动", "立项" | 用户需求验证, 分阶段决策 |
| 技术选型 | "技术选型", "选框架", "选工具" | 技术选型验证, 竞品分析 |
| 用户调研 | "用户调研", "访谈", "需求" | 用户需求验证 |
| 成本预算 | "成本", "预算", "ROI" | ROI 保守主义, 隐性成本 |
| 重大决策 | "决策", "选择", "评估" | 多代理分析, XY Problem |
| 文档编写 | "文档", "汇报", "总结" | 文档金字塔 |
| 风险管理 | "风险", "问题", "挑战" | 多代理分析 |
| 验证测试 | "验证", "测试", "检查" | 技术选型验证 |

## 🔗 PAI Gateway 集成

### 自动触发提醒

```yaml
# ~/.claude/skills/pai-gateway/rules/retro.yaml
rules:
  - name: "启动新项目"
    trigger: "新项目|启动|立项"
    skill: "Retro"
    action: "scenario"

  - name: "技术选型"
    trigger: "技术选型|选框架|选工具"
    skill: "Retro"
    action: "principles"

  - name: "重大决策"
    trigger: "决策|选择|评估"
    skill: "Retro"
    action: "checklist"
```

### 触发流程

```
用户: "我想启动一个新项目"
↓
PAI Gateway → Retro Skill
↓
场景引擎 → 推荐原则 + 行动清单
↓
输出: 📋 场景分析报告
```

## 📖 案例库

### Context Compression 项目

- **教训**: 用户需求未验证
- **问题**: 写了 2,813 行文档，但 0 个用户访谈
- **关联原则**: 用户需求验证, ROI 保守主义, 文档金字塔

### BMad 安装失败

- **教训**: 技术选型未验证
- **问题**: clack/prompts 库 bug，浪费 30 分钟
- **关联原则**: 技术选型验证律

### ROI 计算过度乐观

- **教训**: 成本估算过于乐观
- **问题**: 声称 ROI 654%，实际保守情景 -8%
- **关联原则**: ROI 保守主义, 隐性成本倍增器

## 🔧 配置

### 自定义场景

编辑 `knowledge/scenarios/scenarios.json`：

```json
{
  "my-scenario": {
    "keywords": ["我的关键词"],
    "principles": ["原则名"],
    "questions": ["问题1", "问题2"],
    "actions": ["行动1", "行动2"],
    "warnings": ["警告1", "警告2"]
  }
}
```

### 自定义原则

编辑 `knowledge/principles/core.json`：

```json
{
  "id": 11,
  "name": "新原则",
  "summary": "一句话总结",
  "level": "建议",
  "content": "详细描述",
  "tags": ["标签1", "标签2"],
  "scenarios": ["场景1", "场景2"]
}
```

## 🛠️ 开发

### 安装依赖

```bash
bun install
```

### 运行测试

```bash
bun test
```

### 构建

```bash
bun build
```

## 📦 相关项目

| 项目 | 说明 |
|------|------|
| [PAI](https://github.com/danielmiessler/PAI) | Personal AI Infrastructure |
| [retro-skill](https://github.com/starlink-awaken/retro-skill) | 独立复盘工具 |
| [retro-principles](https://github.com/starlink-awaken/retro-principles) | 独立原则库 |

## 🤝 贡献

欢迎贡献！请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)

1. Fork 本仓库
2. 创建功能分支
3. 提交更改
4. 推送到 GitHub
5. 创建 Pull Request

## 📄 许可证

MIT License - see [LICENSE](./LICENSE)

## 👤 作者

starlink-awaken

---

**项目地址**: https://github.com/starlink-awaken/retro
