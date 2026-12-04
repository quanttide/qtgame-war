# qtgame-war

量潮战旗 — 孟良崮战役（六纵）六角格兵棋推演，单文件 HTML 可玩原型（`index.html`），浏览器直接打开即玩。

长期方向：兵棋引擎作底座，指挥官的决策与意图作上层，两者之间由 LLM「参谋长」把意图翻译成可执行的作战选项——既降低战棋的入门门槛，也让指挥官游戏不再完全依赖预先写死的剧本。元目标是探究**复杂情境的建模与模拟机制**。

## 当前状态

| 模块 | 状态 |
|------|------|
| 孟良崮·六纵推演（`index.html`） | 可玩：六边形地图、移动/攻击、垛庄封口、援军、战报；教学层已拆，只留首回合一条操作提示 |
| 参谋长（LLM）层 | 仅历史原型验证（见 git 记录），未接入 |
| 站点发布 | push main → OSS + CDN（见 `.github/workflows/deploy-site.yml`） |

旧引擎（Flutter `src/studio`）与实验原型（`examples/`）已下线，历史见 git 记录。

## 目录结构

```
qtgame-war/
├── index.html                  孟良崮·六纵兵棋推演（单文件，零外部依赖）
├── assets/                     素材（作战态势示意图、史料）
├── docs/                       玩家反馈整合（供下一轮迭代取用）
├── .github/workflows/          deploy-site.yml（push main 发布站点）
├── STATUS.md                   现状与差距
├── CONTRIBUTING.md             工作流程与文档规范
└── AGENTS.md                   AI 协作规范
```

## 运行

浏览器打开 `index.html`，无构建、无外部依赖。

## 文档导航

| 文档 | 内容 |
|------|------|
| 创始人档案仓 `qtgame-war/` 分区 | 现行设计的唯一来源（核心机制、架构约束、分层结构） |
| [STATUS.md](STATUS.md) | 已实现 / 未实现 / 差距 |
| [docs/feedback.md](docs/feedback.md) | 玩家反馈整合（issue #1–#4）与迭代候选 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 层级判断、重构红线、提交与文档规范 |
| [AGENTS.md](AGENTS.md) | AI 协作原则与技术约束 |

## 工作约定

- 增量优先：只改 `index.html` 直接动手；涉及 3 个以上文档才动概念层，先写 PRD。
- 功能未完成前不重构。
- 主干开发，提交即发布。规范见 [CONTRIBUTING.md](CONTRIBUTING.md)。
