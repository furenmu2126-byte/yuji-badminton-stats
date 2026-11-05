---
name: badminton-match-stat
description: Badminton match rally-by-rally technical statistics workflow with a ready-to-use scoring web app. Covers three-layer recording (9-zone court position → 17 stroke techniques → 10 result attributions), match formats (BWF current 21-point, the 15-point format approved in 2026 for 2027, 11-point variant, custom), live stat reading, and post-match analysis. Use when the user wants to record a badminton match, track scores and techniques (smash, drop, net shots, errors), analyze winners/errors by court zone, produce a post-match technical report, choose badminton scoring rules, or open a badminton stat pad.
name_cn: 羽记 · 羽毛球技术统计
description_cn: 羽毛球比赛逐球记分与三层技战术统计，自带开箱即用的网页版记分工具
create_source: super-agent-skill-creator
---

# 羽球赛场统计（羽记）

## 这个技能能做什么

把一场羽毛球比赛从「只记比分」升级为「逐球技术档案」：
- 每个人在场上用手机/平板记录：谁得分 → 从哪个位置打的 → 用什么技术 → 对方为什么丢分
- 赛后立刻得到：得失分结构、10 类结果归因、手段×结果交叉表、四张 9 宫格热区图（进攻起板/落点/失分位置/对方起板）、分差走势、关键分表现、逐球明细
- 全部能力封装在一个**单文件网页应用**里：`assets/羽记-羽毛球技术统计.html`（零依赖、手机/电脑浏览器直接打开、数据存本机 localStorage、支持 CSV/JSON 导出）

## 快速开始（最重要）

用户说「记录一场羽毛球比赛」「用记分工具」「打开羽记」时，按此顺序执行：

1. **部署文件**：把 `assets/羽记-羽毛球技术统计.html` 复制到用户工作区（保留中文名便于识别；若用户要静态托管，另存为 `index.html`）
2. **立即打开（云电脑环境）**：用户在云电脑中时，可直接在云电脑浏览器里打开该文件供立即使用；否则以文件卡片交付，用户下载后双击打开
3. **给出对应设备的打开步骤**：按 [references/usage-guide.md](references/usage-guide.md) 转述电脑端/手机端/收藏夹/公共网址的具体操作，不要自行编造步骤
4. 记录流程：新建比赛（赛事名/日期/双方/局制）→ 点「我方/对方得分」→ 三步选位置→手段→结果

数据只存在打开它的那台设备浏览器中；换设备用「导出 JSON / CSV」带走。

如需在对话中直接为用户生成一场比赛的记录文件，可用内置测试钩子构造示例数据（浏览器控制台）：

```js
// 仅在需要预置演示数据时使用
window.__yuji.applyPoint(match, 'A', {hitZone:'RB', landZone:'LF', tech:'smashHeavy', techName:'重杀', outcome:'kill', outcomeName:'直接穿透·杀死'})
```

## 三层记录体系（解读数据的前提）

**第 1 层 · 位置（9 宫格，记录席视角，网在上、后场在下）**
`左前 中前 右前 / 左中 中央 右中 / 左后 中后 右后`
- 击球位置：得分方完成最后一拍的位置（起板点）
- 落点：球落在对方场地的区域；「无落点」表示球未过网/违例

**第 2 层 · 技术手段（17 项）**
- 后场：重杀、点杀、劈杀、劈吊、滑板吊、高远/平高球
- 中场：平抽快挡、拦截抽压、接杀反制、抽压追身
- 网前：扑球、搓球、勾对角、推球、放网、挑球
- 其他：发球得分、被动/意外回球、其他

**第 3 层 · 结果归因（10 项，判定口径见 references/stat-guide.md）**
- 直接得分（对方未回击成功）：直接穿透·杀死 / 调动空档·没移动到 / 落点刁钻 / 误判不接
- 对方受迫失误：受迫下网 / 受迫出界
- 对方主动失误：非受迫下网 / 非受迫出界 / 违例
- 运气球：滚网/弹网

对「我方失分」的同一场记录，三层语义自动镜像：对方从哪起板、用什么手段、我方是没接住/跑不到/被迫失误。

## 局制与规则（已按官方最新口径内置）

| 预设 | 规则细节 |
| --- | --- |
| 标准赛 3 局 2 胜 21 分（BWF 现行 2006–2026） | 每球得分；20 平后须净胜 2 分；29 平时先得第 30 分者胜 |
| BWF 新规 3 局 2 胜 15 分 | 2026 年 4 月世界羽联大会通过，2027 年 1 月 4 日起国际赛事启用（2025 年起部分赛事已试行）；每局 15 分、14 平净胜 2 分、20 平先得 21 分封顶 |
| 单局 21 分定胜负 | 业余速战：20 平净胜 2、29 平抢 30 |
| 5 局 3 胜 11 分 | 11 分短局变体（BWF 曾于 2018/2021 年两度试行） |
| 自定义 | 局数 1–7、每局 3–31 分、平分净胜 2 分开关 |

其他规则要点：得分方获得发球权；单打分数为偶数时在右发球区发球、奇数在左；每局领先方到 11 分（21 分制）/8 分（15 分制）/6 分（11 分制）有 60 秒技术间歇；局间休息 120 秒，决胜局半场换边。

## 统计解读（输出给用户时按这个顺序讲）

1. **得失分结构**：直接得分/对方受迫送/对方白送/运气四段；主动得分占比高=杀伤力强，白送占比高=对手失误多
2. **结果细分**：10 类归因哪类最多；「失分大头是自己失误还是被直接杀死」决定训练方向
3. **手段×结果交叉**：某手段的得分主要来自直接得分（真杀招）还是对方白送（其实只是过渡球）
4. **位置热区**：进攻起板集中后场=杀吊模式、集中前场=压网抢攻；失分位置集中前场/中场/后场+左右=防守弱区
5. **发接发与关键分**：发球轮得分率、对方发球被我抢分率、关键段（到 target-3 之后）得分率
6. **走势**：分差曲线连续下坠=被打了一波、缓慢爬升=多拍相持占优

详细判定口径、指标公式与赛后报告模板见 [references/stat-guide.md](references/stat-guide.md)。

## 数据与导出

- 存储：localStorage（key `yuji.matches.v3`），按设备隔离，不跨设备同步
- 导出：单场 CSV（9 列：局/球序/发球方/比分/得分方/手段/击球位置/落点/结果，Excel 可开）、单场 JSON（完整数据备份）
- 打印：统计页内置打印样式，可直接打印技术报告
- 局限：无后端，多设备各自记账；若用户需要多人共享同一场比赛数据，说明需要自建后端/数据库版本

## 常见任务处理

- **「帮我开始记录一场比赛」**：给出提示把 HTML 文件交给用户打开，说明新建比赛填什么
- **「怎么记这一球」**：按三步给出具体点击路径（位置→手段→结果），强调受迫/非受迫判定
- **「帮我分析这份导出数据」**：让用户提供导出的 CSV/JSON，按上节「统计解读」顺序出结论
- **「这局用什么赛制」**：按上表给出对应预设；提到 2027 年 15 分新规时说明其通过时间与启用日期
- **「怎么给教练用」**：把 HTML 文件传给他，或部署到静态托管后发链接；见 usage-guide.md 的手机端打开步骤
- **「发布到公共网页/分享给球友」**：读 usage-guide.md「发布成公共网址」一节，按用户可用平台给出步骤与国内访问性提示；不代用户注册外部平台账号，需要登录授权的环节由用户完成
- **「怎么收藏以后好用」**：读 usage-guide.md「添加到收藏夹」一节，按用户设备（云电脑浏览器/本地电脑/手机）给出对应方法
- **「数据会丢吗/换手机怎么迁移」**：读 usage-guide.md「数据说明」一节作答

## 界面预览

（若当前环境不渲染图片，可按相对路径在技能包 `assets/screenshots/` 内直接查看）

![首页与比赛列表](assets/screenshots/shot-home.jpeg)

![记录页：记分牌与实时简况](assets/screenshots/shot-live.jpeg)

![三步向导 ① 位置（9 宫格）](assets/screenshots/shot-wizard-zones.jpeg)

![三步向导 ② 手段（17 项技术）](assets/screenshots/shot-wizard-tech.jpeg)

![统计页：得失分结构](assets/screenshots/shot-struct.jpeg)

![统计页：位置热区（四张 9 宫格热力图）](assets/screenshots/shot-zones.jpeg)

## 资源

- `assets/羽记-羽毛球技术统计.html`：完整可用的记分与统计网页应用（单文件，约 97KB，零依赖）
- `assets/icon-badminton.png`：512×512 羽毛球图标，上架/展示需要图标时可使用（生图服务自动添加的水印请保留）
- `assets/screenshots/`：界面截图 6 张（首页 / 记录页 / 向导①位置 / 向导②手段 / 得失分结构 / 位置热区）
- `references/stat-guide.md`：三层判定口径、技术术语表、指标公式与赛后报告模板
- `references/usage-guide.md`：面向使用者的完整说明——各设备打开步骤、收藏夹添加、公共网址部署、数据备份与常见问题；转述给用户时以此为准