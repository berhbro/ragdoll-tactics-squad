# 布娃娃战术小队 · Web MVP

一个纯前端的战术小队小游戏：三人小队穿过 30×30m 的低模森林，探雷、排雷、交火，救起倒下的队友，最后站在电台黄圈里读条 10 秒完成占领。

技术栈：**TypeScript + Vite + Three.js + Rapier3D**。无后端、无外部音频素材（音效由 Web Audio 合成），可直接部署到任意静态服务器。

![开始界面](docs/screenshots/menu.png)

![游戏画面](docs/screenshots/gameplay.png)

![演示模式](docs/screenshots/demo.png)

---

## 快速开始

### 线上试玩

直接访问 https://berhbro.github.io/ragdoll-tactics-squad/

### 本地部署

本地浏览器游玩：
```bash
npm ci
npm run dev
# 浏览器打开终端输出的地址（默认 http://localhost:5173）
```

生产构建：

```bash
npm run build
npm run preview
```

类型检查：

```bash
npx tsc --noEmit
```

构建产物在 `dist/`，`vite.config.ts` 使用 `base: './'`，可部署到子路径。

---

## 操作
| Shift / Alt + 左键 | 追加、切换单位选择；拖框时合并选择 |

| 输入 | 功能 |
|---|---|
| 左键点选 / 拖框 | 选择单个 / 多个队员 |
| 右键点地面 | 小队移动（多选时自动展开队形） |
| Shift / Alt + 右键 | 追加移动路径 |
| `1` / `2` / `3` | 快速选中工兵 / 步枪手 / 机枪手 |
| `Space` | 停止当前选中队员的移动 |
| `F` | 智能交互：攻击悬停敌人 / 排雷 / 救援倒地队友 |
| `Q` / `E` | 旋转视角；中键拖动也可旋转 |
| 鼠标滚轮 | 缩放（同时改变俯角） |
| `M` | 静音 / 取消静音 |
| `Esc` | 暂停 / 继续；演示模式中退出演示 |

### 一局怎么打

1. 出生点在地图西南角 `(2, 2)`，电台在地图东北角 `(27, 27)`。开局自动选中三人，右键向东北方向移动；多选移动时小队会自动拉开队形，避免一颗雷把全队带走。
2. 工兵前方的探雷器会显示黄色提示，并把地雷从隐藏状态显示出来；工兵接近地雷时会自动停下。再次右键可以强行通过。
3. **选中工兵**，把鼠标移到显示的地雷上按 `F`：工兵自动走到 1.75m 处，读条 3 秒，10% 概率失败（失败会直接引爆）。
4. 敌人会在 8m 内停下开火，不会贴脸。步枪手 / 机枪手会自动索敌开火；按 `F` 悬停敌人可让选中的队员集火并进入射程。
5. 队友倒地后有 10 秒救援窗口。把鼠标移到倒地队友上按 `F`，系统优先安排当前选中的第一名存活队员救援；没有可用的指定队员时，优先选择工兵，否则选择最近的存活队员。工兵救援需要 2 秒，其他角色需要 4 秒，救起后血量恢复至 20。
6. 电台 6m 内还有存活敌人时无法占领。清空守军后，任意一名存活队员站进黄圈读条 10 秒即可通关。

---

## 已实现

- **相机**：平滑跟随小队质心、滚轮 10–25m 缩放、40°–65° 动态俯角、Q/E 旋转、中键拖动、屏幕震动。相机**不做**防穿模拉近，始终保持在设定距离。
- **输入**：左键点选、拖框、Shift 追加路径、右键移动、快速选人、停止、F 智能交互、暂停、静音、滚轮缩放。
- **单位与物理**：所有单位使用 Rapier 胶囊角色控制器处理地形/掩体碰撞；单位之间做完整软分离，防止穿模；移动、射击、朝向、行走动画联动。
- **AI**：8 名敌人共享启发式状态机（守卫 / 巡逻 / 追击 / 攻击 / 搜索）。15m / 90° 视野、爆炸听觉、射线遮挡、防御区栓绳、在 7.2m 停下并开火；哨兵、巡逻兵、精英三种参数。
- **战斗**：统一 `DamageSystem` 处理双方血量；玩家自动索敌开火；按 F 集火；倒地 / 阵亡 / 流血计时 / 救援。
- **布娃娃**：每个单位倒地或死亡时使用 7 刚体 Rapier 布娃娃（躯干、骨盆、头、四肢 + 球形关节）；爆炸冲量按质量缩放，倒地球员可被 F 救援，救起后恢复模型。
- **地雷**：12 颗（10 固定 + 2 随机）、3m / 120° 探测锥、显示、排雷读条、10% 失败、0.8 秒延迟爆炸、100 伤害、2.5m 半径击飞；探雷器滴滴声随距离加快。
- **UI**：纯 HTML/CSS，保留队友编写的 `StartMenu` / `PauseMenu` / `ResultPanel` / `HUD` 组件；`UIManager` 作为门面统一挂载与切换。左下小队血条、右上音量/静音与电台占领进度、顶部计时/目标、中间 Toast、悬停交互提示、排雷/救援进度条、地雷脉冲、受伤红屏、选中框、暂停与结算面板。
- **音效**：Web Audio 合成探雷器、枪声、地雷点击、爆炸、胜利音效；静音设置写入 `localStorage`。
- **Demo**：`DemoPlayer` 读取 `demoPath01.json`，通过 EventBus 驱动选人、移动、排雷、集火和占领；脚本已按东北角新电台布局更新。
- **菜单 / 暂停 / 结算 / 重新开始 / 返回主菜单** 全流程接通。

---

## 代码结构

```
src/
  Data/Types.ts          唯一共享类型来源（Vec3、UnitRecord、事件 payload 等）
  core/                  EventBus、GameState、GameLoop、Stats
  app/Game.ts            应用壳：渲染器、输入、菜单、关卡生命周期
  app/Battle.ts          一局任务的组装与更新顺序
  camera/                动态俯角战术相机
  input/                 鼠标/键盘事件
  interaction/           射线拾取、悬停提示
  managers/              小队、移动、工兵探雷器、排雷
  ai/                    敌人 AI
  units/                 单位状态仓库、模型 visual、Rapier 布娃娃
  systems/               伤害、射击、玩家自动战斗、地雷爆炸、救援
  capture/               电台读条
  physics/               Rapier 封装：角色控制器、静态体、布娃娃刚体、射线
  scene/                 关卡加载与低模森林/电台
  effects/               弹道、爆炸、落点标记
  audio/                 Web Audio 合成音效
  ui/                    StartMenu / PauseMenu / ResultPanel / HUD + UIManager 门面
  demo/                  Demo 脚本播放器
```

设计约束：

- 游戏状态只保留在 `UnitStore` / 各系统中，`Game.ts` 不承载具体玩法逻辑。
- 系统间可观察的交互都通过 `eventBus.emit/on`（`moveCommand`、`selectionRequested`、`interactionRequested`、`damage`、`defuse*`、`rescue*`、`capture*`、`gameOver` 等）。
- 所有共享类型定义在 `src/Data/Types.ts`。
- `src/ui/UIManager.ts` 是 UI 门面：实例化并挂载队友的 `StartMenu` / `PauseMenu` / `ResultPanel` / `HUD`，监听它们发出的 `resumeRequest` / `restartRequest` / `mainMenuRequest` 并转发给 `Game`。
- 队友组件和样式保持独立（`src/ui/*.ts`、`src/styles/ui.css`），`UIManager` 只负责组合、显隐和补充计时/Toast/进度条等外围状态。

## Contributors

下表归纳的是本项目初始开发阶段的职责分工（据小组《分工.md》整理），不代表 Week 07 的实际贡献完成情况。

| 成员 | 负责内容 |
|---|---|
| 朱恩正（A） | 工程架构与公共接口、相机/输入/交互、游戏状态与电台占领、敌人 AI，以及工程整合。 |
| 熊政豪（B） | 地图与关卡数据、小队移动和战斗、伤害结算，以及队员布娃娃接入。 |
| 刘璗琳（C） | 角色模型与资源加载、地雷探测和排除、布娃娃基础组件及队友救援。 |
| 吕圣浩（D） | 游戏演示脚本与 Demo 模式、演示流程及项目视频相关工作。 |
| 万俊聪（E） | 菜单、HUD 与结算界面、音效接入、演示入口及项目说明文档。 |

### Week 07 可核实的 README 改动

- @berhbro：补充本 Contributors 分工说明（本 PR）。
- @WM871：修订操作说明、停止行为和队友救援选择规则（[PR #5](https://github.com/berhbro/ragdoll-tactics-squad/pull/5)）。

上述记录仅列出可核实的本周 README 改动；其他成员的个人贡献、评审和学习记录请见私有小组报告并由本人填写。

---

## 素材、来源与署名（Assets / Sources / Attribution / AI Assistance）

### 必要静态资源

| 路径 | 内容 | 用途 / 加载方式 |
|---|---|---|
| `public/models/squad_engineer.glb` | 工兵低模角色 | `src/managers/AssetLoader.ts` 用 GLTFLoader 加载一次，再按单位克隆骨架 |
| `public/models/squad_rifleman.glb` | 步枪手低模角色 | 同上 |
| `public/models/squad_machinegunner.glb` | 机枪手低模角色 | 同上 |
| `public/models/enemy_basic.glb` | 敌人低模角色 | 只加载一次，运行时克隆为 8 个敌人 |
| `public/data/level01.json` | 关卡布局（地形、雷、电台等） | `src/config/assets.ts` 的 `DataPaths.level01` |
| `public/data/demoPath01.json` | 演示模式脚本 | `DataPaths.demoPath01` |
| `public/favicon.svg` | 站点图标 | `index.html` 引用 |
| `docs/screenshots/*.png` | 菜单 / 游戏 / 演示 / 暂停 / 结算截图 | 本 README 展示，由项目运行时截取 |

完整清单与角色模型约定见 [`public/models/ASSETS.md`](public/models/ASSETS.md)：模型采用 1 单位 = 1 米、脚部靠近 Y=0、面朝 +Z 的约定，敌人模型只下载一次后克隆。Vite 使用 `base: './'`，`src/config/assets.ts` 的 `assetUrl()` 负责拼出相对资源路径，以适配 GitHub Pages 子路径部署。

### 来源与授权

- **角色模型（4 个 GLB）**：由本小组在 Blender 5.2.3 LTS 于 2026-10-31 用基础立方体、圆柱、圆锥和球体自行建模并导出为 glTF Binary，属于自产素材，无外部下载、无第三方素材授权。`public/models/ASSETS.md` 记录了每个文件的角色、来源与约定；骨骼名（`Hips`、`Spine`、`Head`、`UpperArm.L/R`、`UpperLeg.L/R`）为后续布娃娃与动画预留，当前没有动画剪辑。
- **地图 / UI / 音效 / 截图**：关卡数据、UI、Demo 脚本、favicon 和截图均为项目内程序化生成或运行时截取，未引入外部图片、音频或模型素材。音效由 `src/audio/AudioManager.ts` 使用 Web Audio 振荡器与噪声缓冲实时合成，不依赖外部音频文件。
- **遗留声明说明**：`src/config/assets.ts` 中的 `AudioPaths` 仍列出 7 个 `.ogg` 路径，但仓库 `public/audio/` 中没有这些文件，源码里也没有任何模块导入 `AudioPaths`；实际音频由 `AudioManager` 合成。因此不会因这些路径产生资源 404，但它们不应被误认为已存在的外部音频素材。
- **第三方库**：通过 npm 安装，按其各自许可证使用，仓库不复制其源码。

| 依赖 | 许可证 | 上游 |
|---|---|---|
| `three` | MIT | https://github.com/mrdoob/three.js |
| `@dimforge/rapier3d-compat` | Apache-2.0 | https://github.com/dimforge/rapier |
| `vite` | MIT | https://github.com/vitejs/vite |
| `typescript` | Apache-2.0 | https://github.com/microsoft/TypeScript |
| `@types/three` | MIT | https://github.com/DefinitelyTyped/DefinitelyTyped |

仓库目前没有根级 `LICENSE` 文件；自产素材与代码的对外授权方式待小组和课程统一决定，本 PR 不擅自添加许可证文件。

### AI Assistance 披露

本小节由 C 成员在 AI 辅助下整理，依据仓库中已有的 `public/models/ASSETS.md`、`package.json`、`src/config/assets.ts`、`src/managers/AssetLoader.ts` 与 `src/audio/AudioManager.ts` 核对事实后撰写，提交前由成员本人确认。AI 未用于生成任何个人观察、同伴评审意见、学习总结或私有报告内容；其他小节的贡献归各负责人所有，本 PR 不修改。

---

## 已知取舍 / MVP 限制

- **寻路**：为了先保证可玩，移动是直线移动 + 角色控制器滑动，没有 A* 绕障；树木是实体，必要时右键绕一下。
- **布娃娃表现**：使用 7 个低模刚体部件替换骨骼蒙皮模型，而不是逐骨骼物理；视觉是低模积木风格，但物理、关节、爆炸冲量和救援目标都是真实的 Rapier 刚体。
- **敌人掩体**：当前 AI 有防御区、视野、听觉和射击距离，但没有完整的“找掩体 / 低血量撤退”决策；这是下一轮可扩展点。
- **相机**：为了让树木不把镜头“怼”到角色脸上，已彻底移除防穿模拉近；相机可能被树冠短暂遮挡，需要玩家自行旋转或缩放。
- **电台**：电台位于东北角 `(27, 27)`，与西南出生点 `(2, 2)` 相对；电台附近配置了 2 颗雷和 3 名守军。
- **地雷伤害**：为了确保踩雷一定进入布娃娃，MVP 将反步兵雷伤害设为 **100**（设计文档写 80）。数值在 `src/config/constants.ts` 的 `MINE.damage`。
- **音量**：HUD 右上角提供音量滑杆和静音按钮，设置写入 `localStorage`。
- **Demo**：固定脚本路线，不响应玩家输入；按游戏时间推进，Esc 可退出。当前路线约 67 秒完成。
- 地图、UI、音效均为程序化 Low-poly / 合成，没有引入新的外部素材。

---

## 验证记录

在开发环境完成过以下浏览器联调（Playwright + Chromium headless）：

- `npx tsc --noEmit` 零报错。
- `npm run build` 成功（`dist/` 已生成）。
- 开始任务、左键点选、拖框选人、右键移动、Shift 追加路径。
- 相机跟随小队质心移动，缩放、旋转，始终保持设定距离（无防穿模拉近）。
- 探雷器发现地雷、真实鼠标悬停 + `F` 排雷、进度条、排雷完成。
- 踩雷爆炸、布娃娃、HUD 倒地状态、真实鼠标悬停 + `F` 救援、救起后 20 HP。
- 敌人 8m 停下开火、玩家自动索敌、集火。
- 清空守军后电台读条 10 秒、胜利结算。
- 暂停 / 继续、重新开始、返回主菜单、失败结算；UI 门面通过 EventBus 转发子组件请求。
- 演示模式按新电台路线跑通：排雷 → 交火 → 占领 → 胜利结算，并完整展示 HUD、排雷进度和占领进度。

如果要在自己的机器上复现一次完整流程，建议先 `npm run dev`，用正常模式打一局；也可以从开始菜单点“观看演示”。

## 部署到 GitHub Pages

本项目提供了 GitHub Actions 工作流 `.github/workflows/deploy.yml`，推送到 `main` 分支后会自动安装依赖、构建并部署，无需手动提交构建产物。仓库当前不包含 `dist/`；每次推送 `main` 由 Actions 重新构建并发布。

1. 将项目推送到 GitHub 的 `main` 分支。
2. 在仓库的 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**。
3. 在 **Actions** 页面查看 **Deploy to GitHub Pages** 工作流；如需重新部署，可手动运行该工作流。
4. 当前线上试玩地址：https://berhbro.github.io/ragdoll-tactics-squad/

使用 Node.js 24 及 npm：本地运行 `npm ci`（或 `npm install`），再运行 `npm run dev`。本地构建使用 `npm run build`，用 `npm run preview` 预览。Vite 使用相对资源路径，适用于 GitHub Pages 仓库子路径。

## CI/CD exploration

- Inspected deployment: run `45965805791`（`Deploy to GitHub Pages`），commit `57a7453…`
- Trigger: workflow_dispatch
- Steps observed: checkout → setup-node → npm ci → npm run build → upload-pages-artifact → deploy-pages
- Published files: dist 构建产物，线上 `index.html` 实际引用 index-DpxRI23W.js，index-CBdbxATz.css
- Automatic vs manual: 人工点击 Run workflow，构建与部署全自动，自动触发仅 main 分支
- Checks that actually ran: tsc, 作为 `npm run build` 的一部分, 无 lint、无 test
- Missing check worth adding: smoke test after deployment



## 已知限制

1. 演示视频没有进度条／暂停按钮。
