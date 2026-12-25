[English](README.md) · [中文](README.zh-CN.md)

# Rick Zhou（周义涵）

[Noesyx Lab](https://noesyx-lab.com) 创始人 · [Zenno-X](https://www.zenno-x.com/) 联合创始人 · ENDGAME（残局）创始人

香港大学计算机科学与人工智能本科在读（HKU CDS，2025–2029）。在做
本地优先的 agent 系统、开源 harness 和领域工具。同时运营 ENDGAME，
一个给真正尝试过并失败过的学生 builder 的小型 private club，
约 20 名成员、分布在多个国家，每位申请者由我亲自审核。

公开与私有仓库合计 2,000+ commits。

[![Noesyx Lab](https://img.shields.io/badge/Noesyx%20Lab-noesyx--lab.com-black)](https://noesyx-lab.com) [![Website](https://img.shields.io/badge/website-beckettsapere824.github.io-blue)](https://beckettsapere824.github.io/) [![Email](https://img.shields.io/badge/email-beckett114191%40gmail.com-lightgrey)](mailto:beckett114191@gmail.com) [![X](https://img.shields.io/badge/X-%40RickXofficial-black)](https://x.com/RickXofficial)

## 技术栈

| 领域 | 栈 |
| --- | --- |
| 语言 | TypeScript · Python · Rust · Lean · JavaScript |
| 前端 | React · Next.js · Vite · Tailwind · @xyflow/react |
| 桌面 / 运行时 | Tauri 2 · Zustand |
| Agents / AI | Grok（xAI Responses API）· repo-native harness · grok.com 上的多 agent 编排 |
| 数据 / ML | NumPy · SciPy · scikit-learn · 谱方法 |
| 其他 | Fastify · PostgreSQL · 文件原生状态 · 确定性评测门禁 |

---

## 代表项目

### [Agent-GUI](https://github.com/Beckettsapere824/Agent-GUI) · 公开 · MIT

本地桌面控制面板，用来观察和审批通用 agent。图谱是 agents、工具、
文件与所有权的地图；仓库里的 harness 文件是系统记录本体。接入本地
agent（file-tail、stdio、scripted 或 handoff），检查工具调用和文件
修改，审批那些会改文件或跑命令的动作。审批与交接会回写成普通的
Markdown 和 JSON，Git 可追踪，任何能读这些文件的 agent 都能接续工作。

- 界面：Graph、Harness、Runtime（窗口、任务栏、命令面板）
- 工具调用与双 agent 交接共用一个审批门
- 可执行工具：`read_file`、`write_file`、`bash`（allowlist 在 Tauri 进程内二次校验）
- 可选 Grok 适配器，走公开的 xAI Responses API（非必需；demo 与本地传输不需要 key）
- 栈：Tauri 2、React、TypeScript、Vite、@xyflow/react、Zustand
- 状态：完成度最高的公开项目；`v0.1.0-pre.1` 已发布 Linux 版（deb/rpm/AppImage）；开源过渡进行中

### [agent-harness](https://github.com/Beckettsapere824/agent-harness) · 公开 · MIT

Repo-native harness，让 Grok（以及任何能读 git 仓库的 coding agent）
只靠仓库文件就能跨对话续作。对话不是系统记录；契约、证据和下一条
命令都住在仓库里。新对话读 `AGENT.md`、跑 `./init.sh`，继续文件
指定的那一个 feature。

- 可移植文件契约：`AGENT.md`、`feature_list.json`、`progress.md`、`session-handoff.md`、`runs.md`、skills、push gates
- 15 个 process skills、审计与退出标准；structural + continuity 双多会话评测包
- 为 grok.com 上的 Grok Bot + GitHub connector 而写；可选公开 API smoke 脚本
- Agent-GUI 的姊妹仓（桌面外壳 vendored 这套模式；本仓保持上游契约）

### [geiger-trng](https://github.com/Beckettsapere824/geiger-trng) · 公开

和学材料工程的同学一起做的真随机数 demo：完整盖革计数器的计数
LED 节点（空闲噪声约 20–40mV、脉冲 1.86–1.88V）接入 Arduino Uno
模拟口，脉冲间隔用 HotBits 式两两比较提取，上面再做 SHA-256
条件化。附完整调试复盘——我们追的第一个信号是 164mV 的噪声，
LED 节点才是藏在明处的干净数字信号。仅为 demo，不当真密钥用。

### [Lumenplay](https://github.com/Beckettsapere824/Lumenplay) · [在线 demo](https://egsp-web.vercel.app)

教育游戏流媒体平台，我第一个上线的产品（2026 年 5–8 月）：TikTok 式信息流，任何人都能在浏览器里创作、发布、游玩教育游戏。游戏是内置引擎上的纯数据定义（GDF，经校验的 JSON），不可能黑屏；两个 studio 创作（积木生成器 + 可走动的 3D 房子，城市场景约 55–60 fps），SDK/MCP 供 agent 写入，学习信号与玩法解耦。我在里面写了 50 多个游戏，并改造 coding-in-games benchmark 测试数据复用；数据这条路技术可行但商业不闭环，于是基于证据搁置。已作为独立仓开源（代码正从私有 monorepo 提取中）。

### [COMP3314-Group-Project](https://github.com/Beckettsapere824/COMP3314-Group-Project) · 公开

Ng–Jordan–Weiss 谱聚类（NIPS 2001）的从零实现与实验研究，
HKU COMP3314 小组项目。NJW 算法自己实现（亲和矩阵、归一化
Laplacian、特征向量选择、行归一化），带矩阵性质与论文理想情形的
单元测试。在同心圆、双月、高斯团上做实验；sigma 敏感性、
噪声桥消融、wrong-k 情形、以及对论文假设的检验。不是论文
Figure 1 的精确复现（数据和指标是我们自己的）。

### [cocrea-skills](https://github.com/Beckettsapere824/cocrea-skills) · 公开

早期 agent engineering 时期做的中文创意 Skills 库——方法 / 工具 /
护栏三层技能包（25 个 skills），兼容 Claude 插件市场，一行订阅，
catalog 自动生成并有 CI 校验。早期的作品集一件：把内容和判断力
当产品，零后端。

### [Deep-Learning-from-Scratch](https://github.com/Beckettsapere824/Deep-Learning-from-Scratch) · 公开 · 进行中

每个深度学习核心机制都亲手重建（标量 autograd → MLP → CNN/ResNet
→ Transformer → 字符级 LM → JEPA 迷你复现），概念笔记从 Prince 的
*Understanding Deep Learning* 推导，并与 PyTorch 对照。核心代码
按规矩手写；脚手架和验收测试已就位，Module 01 是第一件手写作品。

---

## 其他公开仓库

- [human-lang](https://github.com/Beckettsapere824/human-lang) — 把面向 agent 的内容转成人可读的形式；人类优先的持久记忆（Markdown + git），agent 行动前先查。原创方向的早期 demo。
- [P-NP](https://github.com/Beckettsapere824/P-NP) — pequalnp.com 公开 AI 舰队攻 P vs NP 的本地 Orches 工作仓。Agent-harness 移植 + Lean 校验的引理尝试。不宣称已解决；结论仍开放。
- [FRONTENDIVINATION](https://github.com/Beckettsapere824/FRONTENDIVINATION) + [BACKENHACKTHON](https://github.com/Beckettsapere824/BACKENHACKTHON) — Hackathon 占卜项目（八字 / 塔罗 / 答案之书），前后端，和队友一起做的。
- [study-helper](https://github.com/Beckettsapere824/study-helper) — 本地优先的知识图谱学习工具原型（2026-06），Noesyx learn-and-produce 方向的早期前身。
- [Library](https://github.com/Beckettsapere824/Library) — 策展的双语知识库：量化金融/交易与软件工程 + AI agents。
- [Beckettsapere824.github.io](https://github.com/Beckettsapere824/Beckettsapere824.github.io) — 个人站

## 部分私有工作

- **trading-rec** — 交易与宏观论断的 claim-review 证据层。确定性 Knowledge Cards、可执行公式、时点序列、结构化 ClaimReview 输出。数字来自注册的序列和公式，不来自 LLM。CLI / web / REST / MCP 多个界面，5 个领域带 goldens 和硬 CI 门禁。非投资建议。
- **Orches + grok.com 多 agent** — 基于仓库的多 agent 系统的中央编排器。每个 agent 对话加载一个身份、认领它、镜像 harness、在目标仓库里工作。人类读同一批文件作为全局仪表盘。公开 agent-harness 契约的配套。
- **OIOLaw** — 创始工程团队成员，与两位港大同学从零全栈搭建跨境法律服务平台。
- **Noesyx Lab / ex-memo-rick** — Agent-native 知识与记忆工作流；lab 的 learn-and-produce 认知层在 [noesyx-lab.com](https://noesyx-lab.com)。
- **Zenno-X** — 大湾区 AI 创造者平台/社群（香港–深圳）。联合创始人、head of tech；共同组织 AIx Origin Summit（约 300 位创造者、5 天、48 小时 hackathon）。官网：[zenno-x.com](https://www.zenno-x.com/)。

---

独立开源工作，与 xAI 无隶属关系。Grok 集成是可选适配器或基于公开 API 的 connector 工作流。

[Noesyx Lab 招聘中 | 合作请邮件](mailto:beckett114191@gmail.com)
