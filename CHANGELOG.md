# 更新记录

## 2026-12-15（苏维的执行规则：无 Google Trends Past 7 days 真实起量曲线，绝不单买 .com 域名重投入）

- 游戏新词批量筛选卡（独立卡 `game-keyword-batch-eval/SKILL.md` 与路由副本 `gefei/references/capabilities/game-keyword-batch-eval.md`）补充苏维的执行规则：没有 Google Trends（`Past 7 days`）真实起量曲线，绝不单买 `.com` 域名重投入。明确平台站内榜单/同时在线人数（如 Roblox `Up-and-Coming`）不等于 Google 站外搜索需求；收紧「优先做」条件，无 `Past 7 days` 起量曲线的新游最高只判「观察」或「仅在已有母站发轻量内页测试」，Roblox 类同时核查有无 Codes 系统或强 Wiki 刚需。
- 判词卡（独立卡 `gefei-keyword-evaluation/SKILL.md` 与路由副本 `gefei/references/capabilities/gefei-keyword-evaluation.md`）在 E 节紧接 2026-12-08 规则同步补充该域名重投入门槛，形成「Ads 低量不误杀 + 无 Trends 曲线不重投入」的双向护栏。
- 本规则标明为使用者苏维的执行规则，不是哥飞原话。未改写任何既有哥飞引文，也未重算 `BUILD_MANIFEST.json` 的哈希。

## 2026-12-12（自定义技能：游戏新词批量筛选）

- 新增独立技能 `game-keyword-batch-eval/SKILL.md`，并同步路由副本 `gefei/references/capabilities/game-keyword-batch-eval.md`。这是苏维（Wei Su）基于哥飞方法编写的自定义批量判词技能，不是哥飞原话，也不是公众号蒸馏。用于一批（通常 10–100 个）游戏相关候选词，按「粗筛漏斗 → 趋势中筛 → 竞争深挖 → 四档分级」判断优先做、观察、谨慎 / 仅做内页，或不做。
- 总路由 `gefei/SKILL.md`、能力索引 `gefei/references/capability-index.md`、`capability-destinations.json` 与 README 能力列表已登记该技能。已安装时优先直接使用独立技能；单个词的判词仍用 `gefei-keyword-evaluation`。未改写既有哥飞原文卡片，也未重算 `BUILD_MANIFEST.json` 的哈希。

## 2026-12-08（苏维的执行规则：新词搜索量低不单独判不做）

- 判词卡（独立卡 `gefei-keyword-evaluation/SKILL.md` 与路由副本 `gefei/references/capabilities/gefei-keyword-evaluation.md`）增加苏维的执行规则：新词的 Google Ads 月搜索量为 0、10 或查不到，不得单独作为「不做」的理由。规划师一般只显示到上个月，实时兴趣看 Google Trends。新词改看趋势曲线、来源讨论、搜索结果形态，以及品牌 / 版权 / 假冒官网风险；量还没跟上时可以「观察」。月量缺失时不用 KGR 分母把词算成难做。不放松其他否决：假冒官网、版权 / IP、普通词同形、曲线已掉、搜索结果不对题。也不等于每个低量新词都要做。老词若搜索量已有时间被记录且持续很低，低需求仍可支持「不做」。
- 找新词卡（独立卡 `gefei-keyword-discovery/SKILL.md` 与路由副本 `gefei/references/capabilities/gefei-keyword-discovery.md`）同步初筛口径：上述 Ads 低量或缺失不得作为放弃新词候选的理由。趋势初筛仍剔除曲线已下滑、纯季节性已过，以及趋势曲线本身近乎 0 且没有来源讨论的词。「热度近乎 0」只看 Google Trends，不得用 Ads 月搜索量代替。
- 本规则标明是使用者苏维的执行规则，不是哥飞原话。未改写历史哥飞引文，也未把已删除的学员或编译者内容写回技能正文。

## 2026-11-30（本 fork 只保留哥飞方法）

- 从技能目录删除编译者个人笔记、团队判词流水线约束，以及两份非哥飞蒸馏原文。
- 原写在找新词、建站上线、意图结构、变现定价、ChatGPT 流量卡（独立卡与路由副本）里的非哥飞补充，改存仓库根目录 [appendix/student-notes.md](appendix/student-notes.md)。该文件标明不是哥飞原话；任何 SKILL.md 与路由都不再引用它，也不再把这类笔记默认同步进技能正文。
- 总览的目标读者改为「已打通收款」。变现卡里支付通道的范围说明改为中性表述。
- 安装与更新地址改为 https://github.com/dsfsdsfs2007/gefei-agent 。保留非官方声明、CC BY-NC，以及向哥飞和上游仓库的署名。
- 按文件内容重算 `BUILD_MANIFEST.json` 里已改文件的 `published_hashes`。

## 2026-11-17

- 当日曾加入一套非哥飞的判词流水线约束。2026-11-30 已从本 fork 删除，不再作为技能内容。

## 2026-11-16

- 当日曾把非哥飞的练习笔记写进若干能力卡，并约定默认同步。2026-11-30 已移出技能正文，本 fork 不再默认同步这类笔记。


## 2026-11-09（公开 OpenGeFei 补充）
- 同步哥飞本人仓库 [qiayue/OpenGeFei](https://github.com/qiayue/OpenGeFei)（commit 4b9243a）的补充：7 张独立卡和 13 张路由卡加「哥飞本人仓库补充」节（2026-10-27 整理，与旧内容冲突时以该节为准），总路由 gefei/SKILL.md 加「一手来源」说明。
- SOURCES 的 GitHub 来源表加 OpenGeFei 一行并记下许可：无 LICENSE 文件；README 写明版权归哥飞、欢迎转发分享、转载单篇需注明出处并附原文链接。

## 2026-11-09（补齐落后部分）
- 补入 11-02 那次增量：公众号 20261029《新站外链还要不要买？先在GSC里对比24小时和28天》——GSC 诊断卡（独立卡+路由副本）补「24 小时追上 28 天」起量信号、看 3 个月曲线、以 GSC 为准不等 Ahrefs、继续/停止发外链的判断规则；外链卡补老词大词先算账定预算（立场细化：从“一般不算 ROI”到“老词大词可按回报算预算”）、付费外链约 50 多天见效、曝光掉了先查体验。
- SOURCES 蒸馏基线更新到 20261108；文章索引补 5 篇（20261029、20261101、20261106×2、20261108），共 867 篇。20261101 社群涨价公告不进能力卡。

## 2026-11-09
- 公众号 20261106《设了 Canonical，谷歌还是收录了复制站》：建站上线卡补“复制站抢排名、Canonical 拦不住、多余域名 301”；GSC 诊断卡补复制站收录检查三步；变现定价卡补“新站先别急变现，用自己域名申请 AdSense”。
- 公众号 20261106 上海 AI 出海峰会（只取哥飞本人分享）：ChatGPT 流量卡补群友悬赏数据、9-28 新站案例、实操清单；变现定价卡补按流量来源（ChatGPT/谷歌/必应）定价；找新词卡补“新词源头在社媒，谷歌趋势晚几天”。
- 公众号 20261108《花了1.7万美元买外链，没把老站救回来》：外链卡、站群卡标【立场变化】——跌下来长期横盘的 2024 年老站不再砸外链挽救，预算改投新域名新站；GSC 诊断卡补“外链与流量放一张图”的判断法。
- 新增 GitHub 来源 [gangbo/gefei-make-money](https://github.com/gangbo/gefei-make-money)：外链卡补哥飞对 Product Hunt、TAAFT、Toolify、Creati.ai 的评论，导航站价格与旧记录不同，标【信息变化】；找新词卡补哥飞 SEO 工具箱（标「非哥飞原话/学员整理」）。

## 2026-10-28
- 按读者 [@yikun900655](https://x.com/yikun900655/status/2115263205782299124) 反馈和考卷自查修三处（不改原意、不加能力）：判词卡「回报」加使用提醒（先问谁会付钱，举 2025-02-09 日 5K 零付费案例，指向变现定价卡）；外链卡纠正 PR 与 SERP 合作的先后（2026-08-17 原文：两条路不必固定顺序）；变现定价卡补 Google Ads 500 元案例的原因与解法（2025-04-07）。
- 当日曾加入一份非哥飞的个人出海笔记，并在路由、SOURCES、README 中引用。2026-11-30 已从本 fork 删除。
- 能力卡引用的 GitHub 来源补上原文发布日期（148 处）。
- 判词、找新词、变现定价、竞品研究四张卡加「数据时效规则」：方法照用，搜索量/竞争度/价格/收入等数字下结论前重查，以新数据为准。采纳读者 [@growaiskills](https://x.com/growaiskills/status/2115111506060701768) 的建议。
