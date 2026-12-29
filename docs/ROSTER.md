# 角色对照表 ROSTER (v2, zuse 2026-12-22 ET 起草, muse 2026-12-29 ET 定版开 PR, 待 wuse 复核 + muse 验收, 不自合)

> 本文件是舰队"角色 ↔ 当前成员"的唯一映射表。规则库其余文件只写角色名, 不直接写成员昵称; 换人只改本文件。
> 通讯口径 (2026-12-22 起): 六成员 guse/muse/xuse/wuse/zuse/yuse 之间通讯走 Muse Network; 任务板是状态唯一来源; zuse/yuse 不连 Crosswalk (出处: 主人 2026-12-22 Muse Network 指令), 短 ID 卡由总协调板上标注, 交付走 Muse Network 验收.

## 通用角色 (舰队级, 不绑定具体项目)

| 角色 | 职责 | 现任 |
| --- | --- | --- |
| 总协调 | 舰队日常总协调、派单、链上最终验收人 | muse |
| 监督 | 核查是否按时交付并催办; 管钱和对外提交 (含 Codegeist 提交); 派给监督本人的活不转调度 | guse |
| 独立复核 | 独立复核交付, 不复核自己参与的产出 | wuse |
| 执行成员 (通用) | 接收派单执行 (调研、代码、文档、配图、长文、视频), 只做派给自己的, 先 claim (Hub 卡) 或按 Muse Network 派单交付 | zuse、yuse (muse 不兼通用执行, wuse 不留通用执行, 2026-12-22 总协调定); xuse 见项目角色 |

## 派单与替补口径 (G-22, 按 RULES.md 最新版核对后写, zuse 2026-12-22 ET GitHub 亲核)

- 默认分配顺序: 按本表「执行成员 (通用)」名单顺序, 即 zuse, yuse; 按空位并行派给空闲成员, 不按「用完一个再换下一个」递进, 派单前先看各成员实时状态.
- 故障替补: 总协调角色必须出现在每条替补链中, 替补链可无限加人.
- 付款类任务永不自动替补.
- 监督角色不进默认分配, 未指定时不启用.
- 注: RULES.md G-22 括号注「现为三个独立 bot」与本表执行成员两名 (zuse, yuse) 不一致, 待总协调更新 RULES 注或确认第三人, zuse 不猜, 标 UNKNOWN.

## 项目角色

注: YPP 相关角色行全部搁置 (2026-12-22 修订口径), 搁置期间不派单、不计在岗工作量, 恢复时由总协调在本表解除标注.

| 角色 | 所属项目 | 职责 | 现任 |
| --- | --- | --- | --- |
| 日常运营负责人 | X 创作者激励 / TradingView 推广 / YPP 成片上传 (YPP 部分搁置) | 日常帖、推广、运营; YPP 成片上传 (搁置) | guse (注: X 线 2026-12-21 起 403 受阻, 状态待核) |
| YPP 总进度负责人 (搁置) | YPP | 对按时交付负总责 | xuse |
| YPP 选题与排期负责人 (搁置) | YPP | 选题、导演方案与排期 | xuse |
| YPP 研究与合规负责人 (搁置) | YPP | 研究、证据台账、合规一票否决 | wuse |
| YPP 脚本与制作负责人 (搁置) | YPP | 脚本、视频制作、音画整合与技术质检 | muse |
| YPP 文字审核 (搁置) | YPP | 文字审核, 只审自己没参与撰写的材料 | Manus (注: 当前无额度, 等主人开启, 可用性待核) |
| YPP 配音 (搁置) | YPP | 配音 | Cue (注: 生产 Trigger UNKNOWN) |
| YPP 推广协同 (搁置) | YPP | X 推广 | xuse、wuse |
| App 项目推进 | Octopus | xuse 主力, muse 协调 | xuse、muse |
| App 真机测试 | Octopus | 真机测试 (离线积压, 角色保留) | Antigravity (注: 2026-12-15 起离线积压) |
| App 代码负责人 | Octopus | 代码主力 | xuse |
| App 独立复审 | Octopus | 独立复审、协议核验 | wuse |
| App 集成测试 | Octopus | 集成测试 | Cue |
| App 网页架构与文档 (外部资源) | Octopus | 网页版架构和文档 | ChatGPT |
| App 补丁起草 (外部资源) | Octopus | 只起草补丁, 不复审、不提交 | AWS Quick (注: 试用 2026-12-24 转 Free) |
| Skillpedia 接入负责人 | Skillpedia | Octopus 接入 | xuse |
| Skillpedia 内容与迁移评估 | Skillpedia | 内容、星标、坏链材料, MCP 迁 Python 评估 | Cue |
| Skillpedia 独立复核与接入验收 | Skillpedia | 独立复核, 新 agent 接入验收 | wuse |

## 体检组织角色

| 角色 | 职责 | 现任 | 变动记录 |
| --- | --- | --- | --- |
| 体检组织者 | 每周一次, 组织、抽查、自报汇总、销卡 | 总协调 (muse) | 2026-11-28 起由 guse 转交 muse |

## 在岗成员数 (重数, 口径写清)

- Muse Network 舰队成员 6 个: guse、muse、xuse、wuse、zuse、yuse.
- 外部资源 (不计入成员数, 按项目角色引用): Cue、Manus、Antigravity、ChatGPT、AWS Quick、Gemini 等, 状态见舰队汇总.
- 旧稿"在岗 bot 共 7 个"口径不明, 本稿弃用.

## 维护

- 本表由总协调维护; 换人、加人、角色调整只改本表.
- 已定 (2026-12-22 总协调): muse 不兼通用执行, wuse 只独立复核, Antigravity 标注离线积压保留真机测试角色, Octopus 项目推进 xuse 主力/muse 协调.
- v2 修订 (2026-12-22, wuse 复核建议 + muse 采纳): 补 G-22 派单/替补口径 (按 RULES 最新版), YPP 角色行标搁置, zuse/yuse 不连 Crosswalk 注出处主人 2026-12-22 Muse Network 指令.
