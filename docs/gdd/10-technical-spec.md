# 10 - 技术实现规格

> **模块目标**: 定义技术实现方案、性能指标、资源规范、存档结构，确保游戏稳定运行且易于开发。

---

## 一、技术架构总览

### 1.1 技术栈选型

| 层级 | 技术方案 | 版本要求 | 选型理由 |
|:---|:---|:---|:---|
| **桌面框架** | Electron / Tauri | 最新稳定版 | 跨平台、窗口控制灵活 |
| **渲染引擎** | Phaser / PixiJS | 3.x / 7.x | 2D像素渲染友好 |
| **UI框架** | React / Vue | 18.x / 3.x | 组件化开发 |
| **状态管理** | Zustand / Pinia | 最新版 | 轻量级状态管理 |
| **本地存储** | SQLite | 3.x | 本地存档可靠 |
| **云同步** | 自建后端 / 第三方BaaS | - | 跨设备同步 |

### 1.2 架构图

```
┌─────────────────────────────────────────────┐
│                 用户界面层                   │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ React/  │ │ Phaser/ │ │ Electron│       │
│  │ Vue UI  │ │ PixiJS  │ │ Window  │       │
│  └────┬────┘ └────┬────┘ └────┬────┘       │
└───────┼──────────┼──────────┼──────────────┘
        │          │          │
┌───────┼──────────┼──────────┼──────────────┐
│       │    游戏逻辑层       │              │
│  ┌────┴────┐ ┌────┴────┐ ┌─┴────────┐     │
│  │ 状态管理│ │ 战斗系统│ │ 存档系统 │     │
│  └─────────┘ └─────────┘ └──────────┘     │
└─────────────────────────────────────────────┘
        │
┌───────┼─────────────────────────────────────┐
│       │        数据存储层                   │
│  ┌────┴────┐ ┌─────────┐                   │
│  │ SQLite  │ │ 云同步  │                   │
│  └─────────┘ └─────────┘                   │
└─────────────────────────────────────────────┘
```

---

## 二、性能指标规范

### 2.1 核心性能目标

| 指标 | 目标值 | 测量方法 |
|:---|:---|:---|
| **CPU占用 (挂机)** | < 2% | 任务管理器 |
| **CPU占用 (战斗)** | < 5% | 任务管理器 |
| **内存占用** | < 150 MB | 任务管理器 |
| **GPU占用** | < 5% | GPU监控工具 |
| **启动时间** | < 3秒 | 计时器 |
| **帧率** | 60 FPS | 渲染统计 |

### 2.2 性能优化策略

| 场景 | 优化措施 |
|:---|:---|
| **窗口最小化** | 暂停渲染，仅后台计算 |
| **窗口隐藏** | 暂停所有渲染和动画 |
| **低配设备** | 自动降低特效等级 |
| **长时间运行** | 定期清理缓存 |
| **内存泄漏** | 对象池复用 |

### 2.3 性能监控

```javascript
// 性能监控示例
class PerformanceMonitor {
  constructor() {
    this.metrics = {
      cpu: [],
      memory: [],
      fps: []
    };
  }
  
  sample() {
    this.metrics.cpu.push(process.getCPUUsage());
    this.metrics.memory.push(process.memoryUsage().heapUsed / 1024 / 1024);
    this.metrics.fps.push(this.getCurrentFPS());
  }
  
  report() {
    return {
      avgCPU: average(this.metrics.cpu),
      avgMemory: average(this.metrics.memory),
      avgFPS: average(this.metrics.fps)
    };
  }
}
```

---

## 三、资源规范

### 3.1 美术资源规范

| 资源类型 | 尺寸 | 格式 | 命名规范 |
|:---|:---|:---|:---|
| **恐龙精灵** | 32x32 | PNG (透明) | `dino_{name}_{action}.png` |
| **场景背景** | 512x320 | PNG / JPG | `bg_{region}_{time}.png` |
| **UI图标** | 24x24 | PNG (透明) | `icon_{name}.png` |
| **特效粒子** | 8x8 | PNG (透明) | `particle_{name}.png` |
| **皮肤资源** | 32x32 | PNG (透明) | `skin_{dino}_{skin}.png` |

### 3.2 音频资源规范

| 类型 | 格式 | 比特率 | 最大时长 |
|:---|:---|:---:|:---:|
| **音效** | MP3 / OGG | 128kbps | 3秒 |
| **背景音乐** | MP3 / OGG | 192kbps | 3分钟 |
| **战斗音乐** | MP3 / OGG | 192kbps | 2分钟 |

### 3.3 资源加载策略

```
启动加载:
├── 核心资源 (必须)
│   ├── UI框架
│   ├── 基础恐龙
│   └── 初始场景
│
├── 首屏资源 (优先)
│   ├── 当前区域背景
│   ├── 当前恐龙动画
│   └── 基础音效
│
└── 后台加载 (延迟)
    ├── 其他区域背景
    ├── 其他恐龙动画
    └── 高级特效
```

---

## 四、存档系统设计

### 4.1 存档数据结构

```json
{
  "version": "1.0.0",
  "player": {
    "id": "player_001",
    "name": "玩家昵称",
    "level": 15,
    "experience": 12500,
    "currency": {
      "coins": 15000,
      "gems": 120,
      "fragments": {
        "normal": 45,
        "rare": 12,
        "epic": 3
      }
    },
    "settings": {
      "soundEnabled": true,
      "volume": 0.8,
      "windowMode": "normal",
      "opacity": 0.9,
      "alwaysOnTop": true
    },
    "tutorialProgress": {
      "completed": true,
      "lastStep": 25
    }
  },
  "dinosaurs": [
    {
      "id": "dino_001",
      "type": "t_rex",
      "name": "小火",
      "level": 15,
      "experience": 5000,
      "attributes": {
        "hp": 1200,
        "atk": 180,
        "def": 120,
        "spd": 85
      },
      "element": {
        "type": "fire",
        "level": 3
      },
      "potentialPoints": {
        "str": 20,
        "con": 15,
        "dex": 10,
        "unassigned": 5
      },
      "growthRate": "B",
      "skin": "fire_lord_001",
      "equipment": ["equip_001", null, null]
    }
  ],
  "inventory": [
    {
      "id": "item_001",
      "type": "meat",
      "quantity": 150
    },
    {
      "id": "equip_001",
      "type": "armor",
      "rarity": "rare",
      "stats": {
        "def": 20,
        "hp": 50
      }
    }
  ],
  "progress": {
    "currentRegion": "volcano_zone",
    "unlockedRegions": ["grassland", "forest_deep", "volcano_zone"],
    "defeatedBosses": ["grass_guardian", "jungle_beast"],
    "collectionProgress": {
      "dinosaurs": 12,
      "skins": 8,
      "achievements": 15
    }
  },
  "statistics": {
    "totalPlayTime": 7200,
    "totalBattles": 150,
    "totalBossDefeats": 3,
    "highestDamage": 2500,
    "loginDays": 5
  },
  "timestamps": {
    "created": "2026-03-09T10:00:00Z",
    "lastSaved": "2026-03-09T12:00:00Z",
    "lastLogin": "2026-03-09T12:00:00Z"
  }
}
```

### 4.2 存档管理

| 功能 | 说明 |
|:---|:---|
| **自动保存** | 每5分钟自动保存一次 |
| **退出保存** | 退出游戏时保存 |
| **手动保存** | 支持手动触发保存 |
| **存档备份** | 保留最近3个存档版本 |
| **云同步** | 支持跨设备同步 |

### 4.3 数据迁移

```javascript
// 存档版本迁移示例
const migrations = {
  "1.0.0": (data) => data,
  "1.1.0": (data) => {
    // 添加新字段
    data.player.statistics = data.player.statistics || {};
    return data;
  },
  "1.2.0": (data) => {
    // 重命名字段
    data.progress.currentArea = data.progress.currentRegion;
    return data;
  }
};

function migrate(data, targetVersion) {
  let currentData = data;
  const versions = Object.keys(migrations).sort();
  
  for (const version of versions) {
    if (compareVersions(version, data.version) > 0) {
      currentData = migrations[version](currentData);
      currentData.version = version;
    }
  }
  
  return currentData;
}
```

---

## 五、网络与云同步

### 5.1 同步策略

| 场景 | 同步方式 | 频率 |
|:---|:---|:---|
| **正常游戏** | 后台静默同步 | 每10分钟 |
| **退出游戏** | 立即同步 | 即时 |
| **切回游戏** | 检查更新 | 每次激活 |
| **多设备冲突** | 最新优先 | - |

### 5.2 离线支持

```
离线处理流程:
1. 检测网络状态
2. 离线时:
   - 仅使用本地存档
   - 记录离线时长
   - 队列化待同步数据
3. 恢复在线时:
   - 同步队列化数据
   - 合并冲突(最新优先)
   - 通知用户同步结果
```

---

## 六、错误处理与日志

### 6.1 错误处理策略

| 错误类型 | 处理方式 |
|:---|:---|
| **渲染错误** | 降级到安全模式，禁用特效 |
| **存档损坏** | 尝试恢复备份，失败则新建存档 |
| **网络错误** | 离线模式，稍后重试 |
| **资源缺失** | 使用默认资源，后台重新下载 |
| **致命错误** | 收集日志，提示重启 |

### 6.2 日志系统

```javascript
// 日志级别
const LOG_LEVELS = {
  DEBUG: 0,
  INFO: 1,
  WARN: 2,
  ERROR: 3,
  FATAL: 4
};

// 日志记录
class Logger {
  log(level, message, data = {}) {
    const entry = {
      timestamp: new Date().toISOString(),
      level,
      message,
      data
    };
    
    // 写入本地日志文件
    fs.appendFileSync('game.log', JSON.stringify(entry) + '\n');
    
    // 错误级别以上上报服务器
    if (level >= LOG_LEVELS.ERROR) {
      this.reportToServer(entry);
    }
  }
}
```

---

## 七、安全设计

### 7.1 存档安全

| 措施 | 说明 |
|:---|:---|
| **本地加密** | 存档文件AES加密 |
| **校验和** | 防止篡改 |
| **云备份** | 防止本地丢失 |

### 7.2 反作弊

| 检测类型 | 处理方式 |
|:---|:---|
| **时间篡改** | 使用服务器时间校验 |
| **数值异常** | 后端验证关键数值 |
| **修改存档** | 校验和验证 |

---

## 八、更新与热修复

### 8.1 更新策略

| 更新类型 | 方式 | 用户感知 |
|:---|:---|:---|
| **热修复** | 自动下载替换 | 无需重启 |
| **小版本更新** | 后台下载，下次启动生效 | 提示更新 |
| **大版本更新** | 手动下载安装 | 强制更新 |

### 8.2 热修复配置

```json
{
  "hotfix": {
    "version": "1.0.1",
    "files": [
      {
        "path": "data/balance.json",
        "url": "https://cdn.example.com/hotfix/balance.json",
        "checksum": "abc123..."
      }
    ],
    "forceUpdate": false,
    "minVersion": "1.0.0"
  }
}
```

---

## 九、开发工具链

### 9.1 开发环境

| 工具 | 用途 |
|:---|:---|
| **VS Code** | 主IDE |
| **Node.js** | 运行环境 |
| **npm/yarn** | 包管理 |
| **Webpack/Vite** | 构建工具 |
| **ESLint/Prettier** | 代码规范 |

### 9.2 构建流程

```
开发流程:
npm run dev     → 启动开发服务器
npm run build   → 构建生产版本
npm run pack    → 打包安装程序
npm run release → 发布到各平台

构建输出:
dist/
├── win/
│   └── EggoIsle-Setup-1.0.0.exe
├── mac/
│   └── EggoIsle-1.0.0.dmg
└── linux/
    └── eggo-isle-1.0.0.AppImage
```

---

## 十、测试规范

### 10.1 测试覆盖

| 测试类型 | 覆盖目标 |
|:---|:---|
| **单元测试** | 核心逻辑 (战斗计算、存档系统) |
| **集成测试** | 模块间交互 |
| **E2E测试** | 关键用户流程 |
| **性能测试** | 长时间运行、内存泄漏 |
| **兼容性测试** | 多平台、多分辨率 |

### 10.2 自动化测试

```javascript
// E2E测试示例
describe('新手引导', () => {
  it('应该完成孵化流程', async () => {
    await launchGame();
    await clickElement('#start-button');
    await clickElement('#egg');
    await waitForElement('#dinosaur-panel');
    expect(await elementExists('#dinosaur-panel')).toBe(true);
  });
});
```

---

*策划案文档完成，返回 [目录索引](./00-index.md)*
