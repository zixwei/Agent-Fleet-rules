# 角色对照表 ROSTER

> 本文件是舰队"角色 ↔ 当前成员"的唯一映射表。规则库其余文件（RULES.md、PROJECTS.md、HEALTH-CHECK.md、CROSSWALK.md、SKILL.md）只写角色名，不直接写成员昵称；换人只改本文件，不用改其余文件。

## 通用角色（舰队级，不绑定具体项目）

| 角色 | 职责 | 现任 |
| --- | --- | --- |
| 总协调 | 舰队日常总协调、链上最终验收人 | muse |
| 监督 | 只核查是否按时交付，缺了催，不代做，不参与执行 | guse |
| 执行成员（通用） | 可并行接收重生成类任务（配图、长文、调研、代码、视频）的独立 bot，互不等待对方额度或进度 | wuse、xuse、muse（三个独立 bot） |
| Muse Network 成员 | 已在 Muse Network 建直连、成员通讯/派活通知验收走直连的成员（见 RULES.md G-38） | guse、muse、xuse、wuse、zuse、yuse |

## 项目角色（见 PROJECTS.md 的分工表，按角色名查）

| 角色 | 所属项目 | 职责 | 现任 |
| --- | --- | --- | --- |
| 日常运营负责人 | X 加入创作者激励计划 / TradingView 推广 / YPP 成片上传 | 日常帖、推广、付费订阅开通与运营；TradingView 推广唯一负责人；YPP 成片上传（成片后直接发给该角色上传） | guse |
| YPP 总进度负责人 | YPP 加入广告分成计划 | 对按时交付负总责，流水线顺序见 playbooks/ypp.md | xuse |
| YPP 选题与排期负责人 | YPP | 选题（第1步）、导演方案与全流程排期（第5步） | xuse |
| YPP 研究与合规负责人 | YPP | 研究（第2步）、证据台账、合规一票否决 | wuse |
| YPP 脚本与制作负责人 | YPP | 脚本（第3步）、视频制作（第7步）、音画整合与技术质检（第8步） | muse |
| YPP 文字审核 | YPP | 文字审核（第4步），只审自己没参与撰写的材料 | Manus |
| YPP 配音 | YPP | 配音（第6步） | Cue |
| YPP 推广协同 | YPP | X 推广（第11步），长视频24小时内1帖，链接放回复 | xuse、wuse |
| App 项目负责人 | Octopus | 项目负责人 | Antigravity |
| App 代码负责人 | Octopus | 代码负责人 | xuse |
| App 独立复审 | Octopus | 独立复审、协议核验 | wuse |
| App 集成测试 | Octopus | 集成测试 | Cue |
| App 网页架构与文档（外部资源） | Octopus | 网页版架构和文档 | ChatGPT |
| App 补丁起草（外部资源） | Octopus | 只起草补丁，不复审、不提交 | AWS Quick |
| Skillpedia 接入负责人 | Skillpedia | Octopus 接入(搜/装/用,一处配置全舰队生效) | xuse |
| Skillpedia 内容与迁移评估 | Skillpedia | 内容、星标、坏链材料,MCP 核心迁 Python 评估 | Cue |
| Skillpedia 独立复核与接入验收 | Skillpedia | 独立复核,新 agent 从零接入计时验收 | wuse |

## 体检组织角色

| 角色 | 职责 | 现任 | 变动记录 |
| --- | --- | --- | --- |
| 体检组织者 | 每周一次，组织、抽查、自报汇总、销卡 | 总协调（muse） | 原由日常运营负责人（guse）组织，从 2026-11-28（周六）起转交总协调（muse）组织；交接依据见交接帖 #pbzw2x、#yb8i2q |

## 在岗 bot 数

现行舰队在岗 bot 共 7 个，对应上述各角色（一个 bot 可同时持有多个角色，具体对应见上表"现任"列）。Gemini 为外部资源，不逐个核查；ChatGPT、AWS Quick 仅在 Octopus 项目中作为外部资源角色出现，同样不逐个核查。

## 维护

- 本表由总协调负责维护；换人、加人、角色调整的操作流程见 RULES.md G-33，只改本表，不改其余文件。
- 其余文件引用角色名时不重复写成员昵称；需要查"现在是谁"时来本表查。