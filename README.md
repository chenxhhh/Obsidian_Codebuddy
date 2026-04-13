# CodeBuddy × Obsidian 多Agent任务管理工作流

基于改良版PARA框架的Obsidian仓库，配合CodeBuddy Agent实现任务状态可视化管理、上下文无缝恢复和知识持续沉淀。

## 📦 仓库内容

```
Obsidian_Codebuddy/
├── obsidian-vault-builder.zip      # Skill 1: 仓库构建工具
├── codebuddy-task-manager.zip      # Skill 2: 任务管理Agent
└── README.md
```

| Skill | 用途 | 触发方式 |
|:---|:---|:---|
| **obsidian-vault-builder** | 一键构建Obsidian仓库目录结构、部署模板、配置插件 | 告诉Agent"构建Obsidian仓库" |
| **codebuddy-task-manager** | Agent自动管理任务、会话恢复、结论保存 | 使用 `/t1s2`、`/pause`、`/done` 等标记 |

## 🚀 快速开始

### 第一步：安装前置软件

1. **下载并安装 [Obsidian](https://obsidian.md/)**
2. **下载并安装 [CodeBuddy](https://codebuddy.cn/)**（IDE插件或独立客户端均可）

### 第二步：构建Obsidian仓库

1. 在CodeBuddy中安装 `obsidian-vault-builder.zip` 作为Skill
2. 新建对话，告诉Agent：

   ```
   帮我在 D:\Obsidian\MyVault 下构建任务管理仓库
   ```

   > 将路径替换为你自己的Obsidian Vault路径

3. Agent会自动完成以下工作：
   - 创建7个主目录（00_Dashboard ~ 05_Resources + Templates）
   - 部署5个模板文件（任务/会话/结论/技能/恢复卡）
   - 生成3个Dashboard面板（主控面板/看板/今日工作台）
   - 创建4个索引文件
   - 检查并配置Obsidian插件（Dataview/Templater/Tasks/Kanban）

4. 用Obsidian打开该目录作为Vault，按Agent提示安装缺失的插件

### 第三步：使用Agent管理任务

1. 在CodeBuddy中安装 `codebuddy-task-manager.zip` 作为Skill

2. **首次使用时，Agent 会自动询问你的 Obsidian 仓库路径**，告诉它路径即可完成配置：

   ```
   Agent: 检测到仓库路径尚未配置，请告诉我你的 Obsidian Vault 路径
   你: D:\Obsidian\MyVault
   Agent: ✅ 仓库路径已配置为 D:/Obsidian/MyVault，现在可以使用 /t+:描述 等命令了
   ```

   > 无需手动解压修改文件，Agent 会自动完成路径替换。

3. 配置完成后，在对话中使用以下标记命令：

   | 命令 | 作用 | 示例 |
   |:---|:---|:---|
   | `/t+:描述` | 新建任务 | `/t+:实现用户登录模块` |
   | `/t1s1` | 继续已有任务的指定会话 | `/t1s1`（继续Task-1的Session-1） |
   | `/t1s+` | 在已有任务下新建会话 | `/t1s+`（在Task-1下新建Session） |
   | `/t:关键词` | 搜索任务 | `/t:登录` |
   | `/pause` | 暂停当前会话，生成恢复卡 | `/pause` |
   | `/done` | 完成当前会话 | `/done` |
   | `/save-doc` | 保存结论到Docs | `/save-doc` |
   | `/save-skill` | 提取技能到Skills | `/save-skill` |

3. Agent会自动操作你的Obsidian仓库：创建文件、更新状态、生成恢复卡、保存结论

## 📁 构建后的仓库结构

```
YourVault/
├── 00_Dashboard/
│   ├── _index.md              # 主控面板（DataView统计查询）
│   ├── Agent状态看板.md        # Kanban看板视图
│   └── 今日工作台.md           # 每日聚焦视图
├── 01_Tasks/
│   ├── T-001_任务标题/
│   │   ├── _index.md          # 任务主页
│   │   ├── S-001.md           # 会话记录
│   │   └── S-002.md
│   └── _task_registry.md      # 任务注册表
├── 02_Docs/
│   └── _doc_index.md          # 结论索引
├── 03_Areas/
│   └── Skills/_skill_index.md # 技能索引
├── 04_Archives/
│   └── _archive_log.md        # 归档日志
├── 05_Resources/               # 参考资料
└── Templates/                  # 模板文件（5个）
```

### 各模块定位与数据温度

| 模块 | 定位 | 数据温度 | 生命周期 |
|:---|:---|:---|:---|
| **01_Tasks** | 编程任务的执行过程记录（含所有 Session） | 🔥→🧊 活跃时热，完成后冷 | 有限——完成后归档 |
| **02_Docs** | 从任务中提炼的决策结论与设计方案 | 🔥 长期热数据 | 长期——可被后续任务持续引用和更新 |
| **03_Areas/Skills** | 从任务中萃取的可复用技能模式 | 🔥 长期热数据 | 长期——mastery 和 use_count 持续成长 |
| **04_Archives** | 已完成任务的冷藏仓库 | 🧊 冻结快照 | 永久——归档后基本不再变动 |

### 模块间的关系

**核心原则：归档只封存"过程"，不封存"成果"。**

任务完成归档时，只有 `01_Tasks/T-xxx/` 整个文件夹被移动到 `04_Archives/`。Docs 和 Skills 始终留在原位，因为它们是跨任务的活跃资产，生命周期远长于任何单一任务。

```
01_Tasks/T-001_xxx/
    ├── _index.md
    ├── S-001.md           ── /save-doc ──→  02_Docs/D-xxx.md（结论萃取）
    └── S-002.md           ── /save-skill ─→  03_Areas/Skills/SK-xxx.md（技能萃取）
         │
         │  任务完成 /done
         ▼
04_Archives/2026-Q2/T-001_xxx/（整体归档，Docs 和 Skills 不动）
```

**溯源机制**：Docs 通过 `source_tasks` / `source_sessions` 字段、Skills 通过 `source_task` 字段记录来源任务 ID（字符串引用，非文件路径），即使任务物理归档后溯源链接也不会断裂。

**Tasks ↔ Docs（先蒸馏精华，再封存原料）**：

- 结论可以在任务进行中随时通过 `/save-doc` 提取
- 任务完成时系统会再次提醒是否有遗漏的结论
- 一个 Doc 可以汇聚多个 Task 的结论（`source_tasks: ["T-001", "T-003"]`）
- Task 的 `_index.md` 通过 DataView 自动反查所有引用了该 task_id 的 Docs

**Tasks ↔ Skills（先萃取能力，再封存任务）**：

- 技能在任务进行中通过 `/save-skill` 提取
- 一个 Skill 从某个 Task 中诞生后，会在后续多个任务中被反复应用
- `use_count` 持续累加、`mastery` 从 🌱→🌿→🌳 逐步升级

**Tasks → Archives（过程冷藏）**：

- 归档采用"逻辑归档"（修改 `status=archived`）或"物理归档"（移动文件夹到 `04_Archives/`）
- 归档后的任务仍可通过 DataView 搜索 Archives 目录检索

## 🔌 所需Obsidian插件

| 插件 | 重要程度 | 用途 |
|:---|:---|:---|
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | ⭐⭐⭐ 必装 | Dashboard查询引擎 |
| [Templater](https://github.com/SilentVoid13/Templater) | ⭐⭐⭐ 必装 | 模板自动化 |
| [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | ⭐⭐⭐ 必装 | 多态任务状态 |
| [Kanban](https://github.com/mgmeyers/obsidian-kanban) | ⭐⭐ 推荐 | 可视化看板 |
| [Obsidian Git](https://github.com/denolehov/obsidian-git) | ⭐⭐ 推荐 | 版本控制备份 |

> 使用 `obsidian-vault-builder` Skill构建仓库时，Agent会自动检测已安装的插件并配置，未安装的会提醒你手动安装。

## 🔄 工作流概览

```
开始工作                        暂停/下班                     继续工作
   │                               │                            │
   ▼                               ▼                            ▼
/t+:新任务  ──→  Agent工作中  ──→  /pause  ──→  恢复卡保存     /t1s1
   │              │                                              │
   ▼              ▼                                              ▼
自动创建       /save-doc                                    读取恢复卡
Task+Session   /save-skill                                  加载上下文
               结论/技能沉淀                                无缝继续
```

## ❓ 常见问题

**Q: 不用CodeBuddy，能纯手动操作Obsidian仓库吗？**

A: 可以。仓库本身是纯Obsidian原生设计。手动新建文件夹、用Templater插入模板、手写恢复卡都可以。`codebuddy-task-manager` Skill只是让Agent帮你自动化这些操作。

**Q: Dashboard显示为空怎么办？**

A: 检查任务文件的frontmatter中是否包含 `type: task` 字段。DataView查询依赖此字段过滤。

**Q: Kanban看板报JSON错误？**

A: Kanban文件格式特殊，不能包含DataView代码块。列下面只能是 `- [ ] 内容` 格式的列表项。

## 📋 TODO

- [ ] **weekly-report-generator** — 自动周报生成Skill
  - 读取Obsidian仓库中本周的任务（`01_Tasks/`）和会话记录，自动汇总为结构化周报
  - 数据来源：本周 `status` 变更为 `done` 的任务、本周 `updated` 的Session工作日志和关键发现、新增的Doc结论和Skill
  - 输出内容：本周完成事项、进行中事项、阻塞/风险项、下周计划、关键结论沉淀
  - 支持自定义周报模板和输出格式（Markdown / 腾讯文档）

## 📄 License

MIT
