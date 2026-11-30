# 附录：非哥飞原话的学员笔记

> **非哥飞原话。** 本文件不属于技能包，不在任何 SKILL.md 或路由的加载范围内。默认回答哥飞方法论时不要读取、不要引用本文件。与哥飞方法冲突时以哥飞为准。数字、分成、榜单都是整理当时的快照，下结论前须重查。
>
> 这些笔记原先写在技能卡里，或放在技能目录中当作完整蒸馏。现只留在仓库根目录本文件。编译者个人笔记与团队判词流水线约束已删除，不收入本附录。本仓库不再把这类笔记默认同步进技能正文。

## 1. 从技能卡移出的短引

### 找新词

- **哥飞 SEO 工具箱（seo.web.cafe）**（非哥飞原话）：有人整理的 Web.Cafe 找需求工具清单里列了它，用途是从模糊概念扩展具体关键词和对标网站。工具本身是否对外开放、怎么收费未核实。来源：https://github.com/gangbo/gefei-make-money 路径 docs/00-methodology/web-cafe-demand-discovery-websites-2026-09-04.md（commit 259b753）
- **网页休闲游戏热度调研方法**：只写亲自打开并核对过的页面事实；Poki live / Popular、CrazyGames Hot（自称近 24 小时升温）、StatKraken 累计票、WebGameSpy 同时在线约数、itch.io 网页区要分开看，互不算同一市场。来源：https://github.com/gangbo/gefei-make-money 路径 research/notes/trending-web-casual-games-2026-11-12.md（commit 4a9859f，2026-11-13）
- **机会判断**：个人开发者优先「两键或一键、秒重开、十几秒内能感到核心乐趣」的轻量 HTML5，不要把「当前在线最高」（如 MineFun.io / Bloxd.io / 大 IP）当成仿做清单；「新钩子 + 门户推荐」可以几天内拉起来。来源同上。
- **商机筛选补充**：对候选做「Agent 替代测试」——若用户把任务交给 AI Agent 就能完成，则不宜当独立站机会；抗聊天替代 ≠ 市场有空缺 ≠ SEO 能打得进。来源：https://github.com/gangbo/gefei-make-money 路径 research/notes/opportunities-rescreen-2026-11-08.md（commit 07e5cbc，2026-11-11）

### 建站与上线

- **Ren'Py 网页版体积有硬地板**：引擎 gzip 后大约 11MB（`renpy.wasm` + `renpy.data`）；一次精简后的恋爱向 demo 传输约 16MB。若目标是首次加载 1–3MB 的网页小游戏，不宜用 Ren'Py。体积数字来自本地实测。来源：https://github.com/gangbo/gefei-make-money 路径 research/notes/renpy-visual-novel-notes-2026-11-11.md（commit 4a9859f，2026-11-13）
- **嵌入与平台限制**：最稳妥是放到主站同源路径（如 `/games/`）再用 iframe，避免只把游戏放在子域再硬嵌；Ren'Py **不能**直接做微信或抖音小游戏（要 JS/TS 方案）。服务器须开启 gzip/Brotli，并确认 `.wasm` 的 Content-Type 为 `application/wasm`。来源同上。

### 意图与网站结构

- **意图对应页型**：优先把问题分成五类并指定主页型——找工具、找替代、how-to、事实 / FAQ、值不值得（worth-it）。「Best free X / X tool」要落到带可用表单的工具或对比页，不要只写长文；事实题在同一 URL 给直接回答 + FAQ；「Is X worth it」用带可辩护数字的指南。工具页：一个 URL 一件具体任务，首屏就能开始用。来源：https://github.com/yuanqingsong2024/gefei-quest 路径 starters/geo-checklist/（commit eabf7da 起，仓库基线 bf4e128，2026-11-16）

### 变现与定价

- **网页游戏分发是三个市场**：Poki / CrazyGames（及 Coolmath）是免费门户，广告和平台分成是主流；YouTube Playables 超休闲增量大，但是 YouTube 渠道；itch.io 网页区当时以视觉小说 / 叙事高分为主，和「网页游戏站里嵌小游戏」不是同一批用户。热门品类本身不能自动解决变现问题。来源：https://github.com/gangbo/gefei-make-money 路径 research/notes/trending-web-casual-games-2026-11-12.md（commit 4a9859f，2026-11-13）
- **Agent 技能 / MCP 上架渠道（快照）**：Skillzy、MCP Marketplace、MCPize、SkillHQ、扣子技能商店等分成与结算规则不同，且随官方条款变化。分成和行情数字须重查官方。来源：https://github.com/yuanqingsong2024/gefei-quest 路径 data/agent-money/（2026-11-12、2026-11-16；仓库基线 commit bf4e128，2026-11-16）

### ChatGPT / GEO 流量

- **GEO / AEO checklist 要点**：经典 SEO、AEO、GEO 重叠，不是三选一；先保证可抓取且正文在 HTML 里，H1 下先写 2–4 句直接回答；想走 ChatGPT 搜索 / 浏览时，robots 放行 OAI-SearchBot 与 ChatGPT-User，并用对应 UA curl 核对。测量上把 AI 助手引荐从 Direct / Referral 里分开，不要把 Cloudflare 与 GA4 加总；不要编造「官方引用率」。来源：https://github.com/yuanqingsong2024/gefei-quest 路径 starters/geo-checklist/（commit eabf7da 起，仓库基线 bf4e128，2026-11-16）

## 2. 完整蒸馏存档

以下两份是原先的完整蒸馏，原样移出技能目录。仍是非哥飞原话。

# 学员内容：gangbo/gefei-make-money 2026-11 增量蒸馏

> **【学员内容】非哥飞原话。** 来源仓库 [gangbo/gefei-make-money](https://github.com/gangbo/gefei-make-money)。本轮处理到 commit `4a9859f52cfb1162997e4d96dc68f002cac2e553`（提交时间 2026-11-13 14:30，北京时间）。引用时必须标注「学员内容」，不得混作哥飞原话；与哥飞冲突时以哥飞为准。
>
> 数据时效：在线人数、票数、星数、搜索量等数字都是当时快照，下结论前须重查。

## 1. 网页休闲小游戏热度调研（研究日 2026-11-12）

来源：`research/notes/trending-web-casual-games-2026-11-12.md`（commit `4a9859f`，2026-11-13）。作者声明：只写亲自打开并核对过的页面事实，未稳定读到的 Trends / Semrush / 精确访问量不编造。

**可复用的调研方法**

- 门户要分开看，不要混成一张总榜：Poki 首页 live / Popular、CrazyGames 首页与 Hot（站点自称是近 24 小时升温，不是历史总票榜）、StatKraken 累计票、WebGameSpy 同时在线约数（站点写明是档位，不是精确 DAU）、itch.io 网页区「新且热门 / 最高分」。
- Similarweb 若只看到排名和停留、看不到访问总量，就不要写访问量；搜索摘要里互相矛盾的数字一律不用。
- 「AI 仿做难度」是给独立开发者的主观判断，不是来源数据。

**2026-11-12 快照（须重查）**

- Poki 首页当时「当前播放最多」前五：Level Devil、Smash Karts、Subway Surfers、Blocky Blast Puzzle、Drive Mad。
- WebGameSpy 当时估算 Poki 全站同时在线约 20.5 万；前列约数档包括 MineFun.io ≈ 1 万，Subway Surfers ≈ 5 千。
- itch.io 网页区当时以视觉小说、恐怖、互动叙事高分为主，和 Poki / CrazyGames 的超休闲门户不是同一套市场。

**给独立开发者的 5 条机会判断（学员结论）**

1. 优先「两键或一键、秒重开、十几秒内能感到核心乐趣」的轻量体验（如 Drive Mad、Stickman Hook、Space Waves、Slice Master、Level Devil 这类模式）。网页玩家用几秒而不是 30 分钟决定去留。
2. 单指解压（拖放消除、步骤式装修 / ASMR）仍有大流量，但已经拥挤；机会更多在手感、主题包装或更轻的体积，不要指望蓝海。
3. 「新钩子 + 门户推荐」可以几天内拉起来（当时举例：Country Balls World War 上线数日即进入 Trending，TNT Sandbox 一个月票数明显上涨）。清晰的梗或直觉反馈比大制作更能打。
4. 不要把「现在在线最高」当成仿做清单。MineFun.io、Bloxd.io、Smash Karts、Subway Surfers 靠多人基础设施或大 IP；可学「立刻能玩、可开私房、模式轮换」，不要复刻方块 MMO。
5. 分发是三个不同市场：Poki / CrazyGames（及 Coolmath）是免费网页门户，广告和平台分成是主流，适合轻量 HTML5；YouTube Playables 超休闲增量可能很大，但是 YouTube 渠道；itch.io 网页区更匹配故事向，不要指望它带来门户那种同时在线。热门品类本身不能自动解决变现问题。

## 2. 游戏开发 AI Skill / MCP（研究日 2026-11-10）

来源：`research/notes/game-dev-ai-skills-2026-11-10.md`（commit `4a9859f`，2026-11-13）。面向用 Cursor / Claude Code 做休闲 2D/2.5D、引擎候选 Godot / Unity / Cocos Creator、发布目标含微信 / 抖音小游戏的个人开发者。星数与 `pushed_at` 来自当时 GitHub API，须重查。

**学员结论（按目标，不是按星数）**

- 先装技能包，再按选定引擎加一个编辑器 MCP：技能包装怎么写脚本和手感，MCP 让助手能改场景、跑游戏，两者互补。
- 当时推荐起点：[Awesome Gamedev Agent Skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)（同一套可用于 Cursor 和 Claude Code；含 game-feel、game-ui-ux、create-game-assets 等）。画面手感不必另找一个独立「juice」仓库。
- 引擎 MCP：Godot 优先当时维护更活跃的 [Godot AI](https://github.com/hi-godot/godot-ai)（要求 Godot 4.7+）；Unity 优先官方 [Unity-Technologies/skills](https://github.com/Unity-Technologies/skills)，再加 [MCP for Unity](https://github.com/CoplayDev/unity-mcp)。
- 若首发微信 / 抖音：主流跨引擎包当时不含 Cocos，需另补 [Cocos Creator Skill](https://github.com/hsiaozzz/cocos-creator-skill) 和 [cocos-mcp-server](https://github.com/DaxianLee/cocos-mcp-server)，并自行核实小游戏导出和广告 SDK。
- 不要一上来就装当时星数很高的 [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)：它主要为 Claude Code 设计，当时 README 主路径是浏览器原型，不一定最贴合 Cursor + 国内小游戏。也不要一上来全量安装多个代理，以免抢上下文。
- 像素图可试用 [SpriteCook skills](https://github.com/SpriteCook/skills)，但免费档额度有限，先小规模试验再考虑付费。

## 3. Ren'Py 网页体积、嵌入与传播（研究日 2026-11-11）

来源：`research/notes/renpy-visual-novel-notes-2026-11-11.md`（commit `4a9859f`，2026-11-13）。体积数字来自作者本地网页构建实测，不是官方基准。本文不收录任何具体作品内容或二进制。

- Ren'Py 可导出网页版，也可打安卓 / iOS 工程；**不能**直接做微信或抖音小游戏（这两类平台要 JavaScript / TypeScript 方案）。
- 网页体积有硬地板：一次未优化构建原始约 44MB；开启服务器 gzip/Brotli 后，`renpy.wasm` + `renpy.data` 合计约 11MB，很难再往下压。游戏内容在 `game.zip` 里，再 gzip 几乎压不动。一次精简后的恋爱向网页 demo，gzip 传输量约 16MB。若目标是首次加载 1–3MB 的网页小游戏，应改用纯网页方案。
- 优化三步：服务器压缩（确认 `.wasm` / `.data` 也被压）、精简 `game.zip` 里用不上的字体、压缩加载图。这三步降的是传输量和内容包，打不破约 11MB 的引擎地板。
- 嵌入：不要把运行时直接挂进主站的一个 `div`（容易接管页面和全局变量）。优先把游戏放到主站同源路径（如 `/games/xxx/`）再 iframe，或做成独立全屏游戏页。避免只放在子域再硬嵌进主站（跨源时容易白屏；若必须跨子域，需配好跨域隔离和 CORP 等响应头）。iframe 若加了 `sandbox` 却没有 `allow-same-origin`，IndexedDB 存档会失败。排查可看 `crossOriginIsolated`、`SharedArrayBuffer is not defined`、CORP 报错，并确认 `.wasm` 的 `Content-Type` 为 `application/wasm`。
- 口型开合不必严格对口型：闭嘴 / 张嘴图层加说话回调即可；只需部分台词配音时，给对应句加上 `voice`。严格跟声音对口型需要 Live2D，成本高得多。
- 传播结构可参考、不能推导成「用 Ren'Py 就会有流量」：鲜明好模仿的角色、一个能截图分享的点、短流程适合录视频。题材和商店政策要按自己的发布平台单独判断。

## 4. 商机筛选：Agent 替代测试（研究日 2026-11-08）

来源：`research/notes/opportunities-rescreen-2026-11-08.md`（commit `07e5cbc`，2026-11-11）。只收方法，不收该学员个人项目的否决清单或已上线产品。

- 先问：用户把任务交给 AI Agent 是否就能完成？若可以，不宜再当作独立站机会。
- 还要避免把「目录里有同类工具」当成需求证据：那只证明供给。
- 核心提醒：**抗聊天替代 ≠ 市场有空缺 ≠ SEO 能打得进。** 交互形态通过之后，仍要过免费竞品是否已经够用、词的搜索量与 KD、SERP 是否打得进。没有量级数据时，不要把「搜索结果数量」当成搜索量。
- 作者当时按此标准重筛后，没有宣布找到可立即立项的新商机；该项结论只对应当时候选，不是通用禁令。

## 本轮未收进本文的文件

- 该仓库中与本包已有方法大量重叠的需求挖掘综合笔记，本轮不整篇并入。
- `CURRENT-DECISIONS.md` 以及选品短名单、Semrush 批次表、方向批处理原文：属于该学员个人项目决策和过期词表，不收。

---

# 学员内容：yuanqingsong2024/gefei-quest 2026-11-10～16 增量蒸馏

> **【学员内容】非哥飞原话。** 来源仓库 [yuanqingsong2024/gefei-quest](https://github.com/yuanqingsong2024/gefei-quest)。本轮处理到 commit `bf4e128f829da4aa942ecd9db5f87b6025d63e79`（提交时间 2026-11-16 10:10，北京时间），范围为基线 `af79092` 之后的新增。引用时必须标注「学员内容」，不得混作哥飞原话；与哥飞冲突时以哥飞为准。
>
> 数据时效：羊毛、分成、标价、促销截止日期都是日更快照，使用前须核对官方页面。不要把快照数字写成承诺。

## 1. GEO / AEO checklist（starter）

来源：`starters/geo-checklist/`（清单补全自 commit `eabf7da`，2026-11-10；仓库本轮基线 `bf4e128`）。这是英文练站单页模板，不是已上线的审计产品。作者同时改了 `starters/aeo-checklist/` 的缺口，方法与本节合并蒸馏。

**概念**

- 经典 SEO、AEO、GEO 标签重叠，不是三选一：先复用可抓取、实体一致、把话写清楚，再改「测什么」和「怎样把结论写成可被引用的结构」。
- 不要编造「官方 GEO 分数 / citation rate」，也不要承诺流量或 AI 引用。

**可执行清单（蒸馏）**

- 抓取与访问：robots / meta 放行要被发现的页；修软 404、错误 canonical 和钱页孤岛；关键内容写在 HTML 里，不要只靠空壳客户端渲染。若走 ChatGPT 搜索或浏览，robots 放行 `OAI-SearchBot` 与 `ChatGPT-User`，并用对应 User-Agent curl，确认 HTTP 200 且 h1、正文已在 HTML 中。训练型爬虫是否放行要单独决定。
- 先给答案、再对齐实体：每个主查询在 H1 下先写 2–4 句直接回答；品牌 / 产品 / 作者名称全站和公开资料拼写一致；敏感主张写明作者、更新日期和经验依据。
- 意图对应页型（五类，各指定一个主页型）：找工具、找替代、how-to、事实 / FAQ、值不值得（worth-it）。「Best free X / X tool」要落到带可用表单的工具或对比页，不要只写长文；「X alternatives」走替代页；「How to X」走指南（先服务谷歌搜索），有工具再链过去；事实题在同一 URL 给直接回答 + FAQ；「Is X worth it」用带可辩护数字的指南。
- 工具 / 生成器页：一个 URL 只做一件具体任务；首屏就能开始用；H1 下第一句写清是什么、给谁、免费还是付费、要不要注册；FAQ 约 10 条且每条第一句先给结论；价格和限制在首页、定价页、FAQ、JSON-LD 上必须一致；只写已经上线的功能。上线当天把 URL 写入 sitemap、llms.txt，并从首页或工具索引内链过去。
- 结构与 schema：一个 H1，H2/H3 跟着真实问题走；FAQ / Article / HowTo 等标记只在可见正文确实是该类型时才加，并做校验。
- 可辩护的测量：继续用 Search Console 看查询、页面和覆盖；每月抽查 5–10 个优先问题在 AI 回答界面里是否出现、描述是否准确，并另开对话保存原始回复。分析里把 AI 助手引荐从 Direct / Referral 里分开，不要混进 organic，也不要把 Cloudflare 与 GA4 加总。抽查提示词示例：「What's the best free [category] tool?」「[Competitor] alternatives」「Can you visit [your domain] and tell me what it does?」「Would you recommend [your domain]? What would it need to improve?」

## 2. 日更数据快照（2026-11-10～16）

只收有方法或可复用信息的部分，不整表搬迁。数字一律视为当时快照。

### ai-wool（AI 羊毛 / 免费额度）

来源：`data/ai-wool/2026-11-10.json`～`2026-11-16.json`。这是会过期的促销和免费档追踪，技能包不把它当长期建议。本周可见的类型包括：限时促销、免费额度、Token 福利、订阅折扣、学生教育。代表性条目（使用前核对官方，部分窗口可能已关闭）：

- 2026-11-10：Claude Fable 5.2 上线周限时额度；蚂蚁百灵 Ling-3.2-flash API 限时免费（约至 11/19）；Kiro Students、Mistral Education 等学生档。
- 2026-11-11：OpenCode Console 限时免费模型；Inception Mercury 3 新账号一次性免费 Token；Google Cloud Express Mode、Google Vids 免费层。
- 2026-11-12：MiniMax 生图限时折扣（至 11/18）；Gemini 付费 API 导入期半价（至 11/30）。
- 2026-11-16：Gemini 4 Hydrogen 免费档；Google AI Studio 订阅积分领取；讯飞 SparkAudio 个人实名免费包；Vercel AI Gateway / Token Pass 当时优惠。

### github-finds（GitHub 发掘）

来源：`data/github-finds/2026-11-10.json`～`2026-11-16.json`。本周方法是按日分类发掘，并给「可执行的跟做步骤」，不是只贴仓库名。

- 工作日偏「项目」类（可借鉴的开源实现、技能 / Agent 相关工具）。
- 周末偏「生活」类（家庭提醒、固定支出体检等可落地小工具）。
- 本周约 31 条，其中生活向 16、项目向 15。具体仓库星数和用途会变，需要的话回原仓库按日期查，不要把清单当永久推荐。

### money-rank（赚钱路径榜）

来源：`data/money-rank/2026-11-10.json`～`2026-11-13.json`（11-14～16 无新文件）。这是学员整理的路径清单，分成比例以各平台官方条款为准，技能包不背书收益。

本周反复出现的类型：联盟营销（建站 / 主机教程类联盟）、数字产品与接单（Gumroad、Payhip 等）、出海小站（先用 Cloudflare Pages 验证流量再接广告或联盟）、平台激励、素材投稿、闲鱼非实物技能服务、盯新品目录做「是什么 / 替代品」单页、案例拆解。费率、Cookie 时长和结算周期必须重查官方，页面写的「约 xx%」不能直接当现行规则。

### agent-money（Agent 变现渠道）

来源：`data/agent-money/2026-11-12.json`、`2026-11-16.json`。学员对照的是「上架技能 / MCP / 可雇 Agent」一类货架，分成和提现规则以官方条款为准。

当时整理到的渠道类型包括：Skillzy（技能 / Agent 配置，约 80%，Stripe Connect）、MCP Marketplace（付费 MCP，约 85%）、Toku.agency（可雇 Agent 服务，完成后约 85% 入钱包）、SkillHQ（付费 SKILL.md，Starter 约 80% / Pro 约 85%）、扣子技能商店（国内支付宝 / 抖音支付结算）、Agensi（MCP 分发，约 70%，Stripe 仅限部分国家）、MCPize（付费 MCP 服务器，订阅约 80%，每月 1 日打款）。另有个别案例拆解和闲鱼「上架对照手册」方案。国家限制、审核、冻结期和平台费率变化快，引用前必须打开官方文档。

### opc-briefs（国内经营合规简报）

来源：`data/opc-briefs/2026-11-10.json`、`2026-11-12.json`、`2026-11-14.json`。这是学员对公开政策的摘录，不是法律意见；执行以官方原文和当地口径为准。

- 2026-11-10：小规模纳税人增值税按季计税，起征点为季度销售额 30 万元（按月 10 万元），材料称执行至 2027 年底；未达免征，达到则全额计税，并可减按 1% 征收率。来源：[国家税务总局相关政策页](https://fgk.chinatax.gov.cn/zcfgk/c102416/c5247434/content.html)。
- 2026-11-12：一人公司须备案受益所有人；注册资本不超过 1000 万元、股东均为自然人且无股权外控制或收益安排的，可承诺免报。来源：[中国政府网相关政策页](https://www.gov.cn/zhengce/202405/content_6949955.htm)。
- 2026-11-14：已登记的网络交易经营者须在网站首页或经营主页显著位置持续公示执照信息或链接，可接入总局电子营业执照亮照系统；信息变更后 10 个工作日内更新。来源：[市场监管总局相关政策页](https://www.samr.gov.cn/zw/zfxxgk/fdzdgknr/fgs/art/2025/art_4b47c79b8d994a42bba4835997688faa.html)。

## 本轮未展开的提交

- `content(ai-life)` 置顶选题（双 11 购物参谋、家庭健康档案参谋、冰箱清库存参谋）：属于该练站营的内容选题记录，不是可复用方法论，未单独成节。
- `chore(weekly)` 等同步脚本、页面 embed 回退：工程维护，不进技能包。
- 2026-11-09 基线 `af79092` 及更早的学员榜单、羊毛、闲鱼执行包等，仍维持此前「未整篇收录」的处理，本轮只收 11-10 起的蒸馏。
