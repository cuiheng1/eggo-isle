# eggo-isle

桌面放置游戏，萌萌的小恐龙陪你度过每一天

## 介绍

Eggo Isle 是一款轻松有趣的桌面放置游戏，玩家可以与小恐龙互动，看着它成长、玩耍，享受悠闲的时光。

### 核心特性

- 萌萌的小恐龙角色
- 轻松的放置游戏玩法
- 温馨治愈的视觉体验
- 非侵入式桌面伴侣

## 游戏设计文档 (GDD)

完整的游戏策划案位于 [`docs/gdd/`](./docs/gdd/) 目录：

| 模块 | 文档 | 内容概要 |
|:---|:---|:---|
| 📑 总览 | [00-index.md](./docs/gdd/00-index.md) | 文档索引、设计理念、里程碑规划 |
| 🎨 产品定位 | [01-product-positioning.md](./docs/gdd/01-product-positioning.md) | 美术风格、窗口形态、交互逻辑 |
| 🎮 核心玩法 | [02-core-gameplay.md](./docs/gdd/02-core-gameplay.md) | 挂机产出、数值转化、进化转生 |
| 📊 数值系统 | [03-growth-system.md](./docs/gdd/03-growth-system.md) | 基础属性、五行系统、成长率评级 |
| ⚔️ 战斗关卡 | [04-combat-stages.md](./docs/gdd/04-combat-stages.md) | 自动战斗、推图机制、Boss系统 |
| 📈 进度规划 | [05-progression-curve.md](./docs/gdd/05-progression-curve.md) | 20小时内容节奏、阶段目标 |
| 👕 皮肤系统 | [06-skin-system.md](./docs/gdd/06-skin-system.md) | 动态特效、获取路径、收集体系 |
| 🧮 战斗公式 | [07-battle-formula.md](./docs/gdd/07-battle-formula.md) | 伤害计算、属性克制、数值校验 |
| 📝 新手引导 | [08-tutorial.md](./docs/gdd/08-tutorial.md) | 前2小时引导流程、任务节点 |
| 🖼️ UI/UX规范 | [09-ui-ux-spec.md](./docs/gdd/09-ui-ux-spec.md) | 界面布局、交互热区、反馈设计 |
| ⚙️ 技术规格 | [10-technical-spec.md](./docs/gdd/10-technical-spec.md) | 性能指标、资源规范、存档结构 |

## 设计理念

### 非侵入式体验

- **窗口置顶+半透明**：始终可见但不遮挡工作内容
- **灵动岛形态**：可收缩至桌面角落，仅显示核心状态
- **静默模式**：一键隐藏所有视觉反馈，仅保留后台挂机

### 轻量化数值追求

- **数值天花板上限清晰**：20小时体验90%内容
- **外观化长线追求**：高数值解锁稀有皮肤，不破坏平衡
- **离线收益友好**：12小时堆积上限，适合上班族节奏

## 技术栈

| 层级 | 技术方案 |
|:---|:---|
| 桌面框架 | Electron / Tauri |
| 渲染引擎 | Phaser / PixiJS |
| UI框架 | React / Vue |
| 本地存储 | SQLite |

## License

MIT
