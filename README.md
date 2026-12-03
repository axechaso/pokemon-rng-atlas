# Pokémon RNG Atlas — 宝可梦乱数资料库

一个可以离线打开、无需 Node.js / npm 的静态网站，以 **实机 / 模拟器 → 世代 → 游戏 → 乱数项目** 为唯一主导航结构。收录日文、英文和意大利语原始资料，提供中文索引与原创摘要。

## 在线访问

- 网站：<https://axechaso.github.io/pokemon-rng-atlas/>
- 源码：<https://github.com/axechaso/pokemon-rng-atlas>

推送到 `main` 的网站内容变更会通过 GitHub Actions 自动构建并部署到 GitHub Pages。

## 立即预览

直接打开 `dist/index.html` 即可浏览。内容采用相对链接，因此子目录与文章页同样可以离线打开。若要本地服务器预览，运行：

```bash
cd dist
python -m http.server 8000
```

在浏览器访问 `http://localhost:8000/`。

## 更新文章

唯一文章数据库为 `data/articles.json`，每一条记录包含：

- `id`：全站唯一 ID
- `title` 和 `original_title`：中文标题与原文标题
- `url`、`author`：原始来源信息；个人作者未明确时注明来源社区，方法或工具贡献不等同于文章作者
- `language`：原文语言，`ja` 为日文，`en` 为英文，`it` 为意大利语；按正文判断，不以英文标题或网站标签判断。不收录中文来源或中文翻译页
- `source_type`：资料形式，可选 `article`（图文）、`wiki`、`tool`（工具／插件）、`video`（YouTube）、`post`（X）或 `discord`（Discord 原始讨论）；旧记录未填写时按 GitHub URL 推断 Wiki／工具，其余归为图文
- `date`：原文发表日期（`YYYY-MM-DD`）；来源未注明时填 `null`，页面显示“发布日期未注明”，日期排序始终将其放在末尾。不要用收录时间、提交时间或更新时间代替发表日期
- `summary`：本站自行编写的中文技术摘要
- `evidence`：证据类别，如“实机实践”或“机制实验”；这不是准确性担保
- `status`：译文/摘要状态
- `tags`：关键词
- `routes`：一个或多个 `[环境, 世代, 游戏, 乱数项目]` 四级目录
- `related_sources`：可选的配套资料 ID；页面自动展示双向关联，不重复创建来源记录
- `source_links`：可选的补充链接列表，每项包含 `label` 和 `url`，用于直达工具分发、网页版、作者说明或数据表下载
- `review_notes`：可选的核对范围说明，如视频只核对公开元数据、帖子未核对完整讨论串、源码确认的兼容范围

同一原文只能存在一条文章记录，但可被多个 `routes` 收录。例如同一篇 DPt 游戏厅文章同时包含实机调整与 DeSmuME Lua 实验，因而可以分别进入实机和模拟器栏目。

资料卡和列表均标记原文语言。首页搜索“英文”或“English”可筛选英文来源，搜索“意大利语”“Italian”或“Italiano”可筛选意大利语来源，也可直接搜索原标题。搜索“DevonStudios”或“DevonStudio”可查看已收录的 Devon Studios 资料，搜索“Smogon”可查看第七世代孵化指南。实机栏目包含普通硬件、破解读取和硬件自动化方法，各篇摘要会注明相应条件；离线计算参考与种子编辑文档也会单独标明用途。

各级列表可按图文、GitHub Wiki、工具／插件、YouTube 视频、X 帖文和 Discord 讨论筛选，并与关键词搜索组合。查询参数 `?type=video`、`?type=wiki`、`?type=tool`、`?type=post`、`?type=discord` 可直接打开对应形式，`q` 可指定搜索词。详情页展示配套教程、工具和演示的关联入口，视频和帖子分别提供原始观看／阅读链接。

录入后执行：

```bash
python scripts/build.py
```

`dist/` 会自动重新生成网站所有目录和文章资料卡。注意：**不要编辑 `dist/` 内的生成页面**，这些会被覆盖。

## 自动发现与原文修订监测

每天自动生成[待审核更新清单](reports/discovery-review.md)，分别列出新来源线索、已收录原文变化与获取失败。**候选不等于已收录；脚本不修改 `data/articles.json`，也不会未经审核创建网站资料卡。** 原始候选尚未完成语言和相关性审核，可能包含其他游戏或不适合收录的页面。

发现范围不再限于预先登记的 11 个博客：

- Hatena Bookmark 的跨博客搜索 RSS：按宝可梦、初期 Seed、ID、孵化及游戏名组合查询，兼顾近期结果和历史热门结果，不设近五年限制。它只覆盖书签搜索索引可见的页面，**不是对 Hatena 全平台的穷举**。
- 读取已登记和新发现博客的 Atom／RSS2／RSS1；从已收录文章的正文引用寻找其他作者。
- 按博客轮换读取归档分页，持续回溯旧文；新博客进入独立的发现来源登记表，不直接成为已核实作者。

第一期修订监测覆盖已收录的 **44 篇 Hatena 原文**。首次成功读取仅建立基线；后续比较文章标题、正文段落、正文链接、图片地址和源站日期元数据。导航、侧栏、评论、分享按钮与广告不参与正文指纹。只有日期元数据变化时会单独标明相应字段，不能据此判断技术内容已修正。图片地址不变但图片文件被替换、嵌入视频内容变化，目前无法识别。**Hatena 以外的其他网站、GitHub、YouTube、X 来源暂未纳入正文修订监测**。

保留首次基线、最近成功观察与待审变化历史；重复运行不清空待审记录，获取失败或正文提取失败不覆盖有效基线。只保存标题、日期、段落和链接的哈希及变化数量，**不保存或公开原文全文**。`published_raw`、`source_updated_raw`、书签索引日期、HTTP ETag／Last-Modified 与抓取时间分别记录；缺失发表日期不会用更新时间替代，未来置顶日期需要人工核实。

| 文件 | 用途 |
| --- | --- |
| `data/sources.json` | 人工登记的初始博客来源 |
| `data/discovery_config.json` | 搜索词、每轮 Feed／归档／候选页数量和请求间隔 |
| `data/discovery_sources.json` | 自动发现的博客、首次发现时间和依据 |
| `data/discovery_candidates.json` | 待审新来源、发现途径、元数据和审核状态 |
| `data/source_watch_state.json` | 原文基线、最近观察、HTTP 条件请求、轮换游标及获取错误 |
| `data/revision_candidates.json` | 原文变化历史及审核状态 |
| `reports/discovery-review.md` | 可直接阅读的待审核更新清单 |
| `reports/discovery-run.json` | 本次请求、覆盖范围、预算与失败明细 |

```bash
python scripts/check_feeds.py
# 增加本轮归档回溯和候选原文核对，仍受请求预算约束
python scripts/check_feeds.py --backfill --request-limit 180
# 人工核实某条修订并说明处理结果；如需改摘要，仍须另行编辑 articles.json
python scripts/check_feeds.py --accept-revision <修订ID> --note "核对结果与本站处理说明"
```

已收录到 `articles.json` 的候选下次运行会标记为 `published`。不合适的候选可将 `review_status` 改为 `dismissed` 并填写 `review_note`，保留记录以避免再次加入。修订审核命令保留变化历史；仅当该条变化仍对应最近观察时更新已审核基线，不会把基线回退至旧版本。运行巡检可刷新审核清单。

默认每轮最多 180 次获取调用、14 分钟、每个响应 3 MB；遵守 `robots.txt` 及其抓取间隔。每轮最多读取 24 个 Feed、8 个归档页、12 篇候选原文，归档与候选在 `--backfill` 时加倍。页面按最近尝试时间轮换，候选核对名额的三分之一优先重试之前失败的页面；获取受限与预算未覆盖部分均在报告列出。返回 HTTP 304 时保留已有指纹。关键词、索引排名、Feed 留存和旧博客模板会造成漏检，正文哈希变化只是人工复核信号。

`.github/workflows/check-new-articles.yml` 每天约北京时间 **08:17** 运行，也可在 [Actions](https://github.com/axechaso/pokemon-rng-atlas/actions/workflows/check-new-articles.yml) 手动启动并选择回溯模式。Actions 可能延迟。工作流展示报告、保留 30 天运行附件并提交候选与监测状态；任一关键通道（原文检测、跨博客搜索）完全不可用时会报告失败，同时保留已经取得的结果。状态提交不触发 Pages 重建。并发巡检串行执行，推送前先 rebase，出现冲突时停止而不覆盖他人修改。

ChatGPT 里的“Hatena 宝可梦乱数资料巡检”定时任务与此 GitHub 工作流相互独立，**不会自动把 ChatGPT 报告写入这个网站**。

## 其他资料来源与核对范围

其他来源包括 [Devon Studios](https://devonstudios.it/) 的意大利语专题、[官方 GitHub](https://github.com/DevonStudios) 的英文工具说明、[Admiral-Fish / RNGWriteups](https://github.com/Admiral-Fish/RNGWriteups) 的英文机制文档，以及 [Smogon](https://www.smogon.com/ingame/rng/)、[3DSRNGTool](https://github.com/wwwwwwzx/3DSRNGTool)、[PokeLua](https://github.com/Real96/PokeLua)、[BDSP RNG Reference](https://github.com/zaksabeast/BDSP-RNG-Reference) 和 [Tera Finder](https://github.com/Manu098vm/Tera-Finder) 的英文指南与工具文档。此前已收录 [PokemonRNG.com](https://www.pokemonrng.com/) 及其[原始指南仓库](https://github.com/zaksabeast/PokemonRNGGuides) 的 9 篇指南，后续补充按要求未新增该站来源。这些来源目前人工核对后收录。

此前沿工具与插件的原始说明扩展 [CaptureSight](https://github.com/zaksabeast/CaptureSight)、[PokeReader](https://github.com/zaksabeast/PokeReader)、[TinyFinder](https://github.com/Bambo-Rambo/TinyFinder)、[Project_Xs](https://github.com/Lincoln-LM/Project_Xs)、[owoow](https://github.com/LegoFigure11/owoow) 及 [Moarencounterbots Wiki](https://github.com/Lusamine/SysBot.NET/wiki)，并收录 [Bambo-Rambo](https://github.com/Bambo-Rambo/RNG-Guides)、[Billo](https://billo-guides.github.io/) 与 [Pokemon Automation](https://pokemonautomation.github.io/) 的英文操作文档。作者明确弃用的旧 Wiki、空白占位页及受限帖文不作为新来源。

本轮继续沿作者的其他仓库、贡献者与引用追溯到 [Ten Lines](https://github.com/lincoln-lm/ten-lines)、[Pokémon RNG Docs](https://lincoln-lm.github.io/pokemon-rng-docs/)、[Real96](https://github.com/Real96) 的每日遭遇及道具工具、[zep715 的 RBY Lua](https://github.com/zep715/rbylua)、[GSC Lua](https://github.com/wwwwwwzx/gsclua) 和 [KnownUnown 原作者页面](https://co291424.com/tool/KnownUnown.php)。主动扩展 [Smogon RNG 专区](https://www.smogon.com/ingame/rng/) 的 BW、DPt／HGSS、PPRNG 与剑盾团体战指南，并补充 Anubis 的野生生成研究、Billo 的 GRASS／PickyUppy 指南、サイファー的日版 N64 礼物与 BDSP 蛋尺寸等实机研究。工具、机制原文、操作教程和公开演示通过关联来源连接。

Switch 版 FRLG 统一归入“火红／叶绿（Switch 版）”；日版《ポケモンスタジアム2》对应欧美版 Pokémon Stadium，按第一世代单独归类。自动搜索、条件读取、预测和补丁／种子编辑依据原文注明。简短 README 与概率表仅作为工具参考，未补写原作者没有提供的完整操作流程。Iris 当前 README 只有 Project_Xs 后续项目的简短介绍，迁移线索放在原资料卡核对说明中。

YouTube 原题与频道通过公开播放页元数据或 oEmbed 核对，摘要按可读标题、简介、章节和配套原文描述主题；未逐段观看或实机验证。新一轮 75 支视频的发表日期取自 YouTube `publishDate` 元数据，保留源端时区中的日期；其他未确认的绝对发布日期继续保留为 `null`，不采用上传日期或搜索结果中的相对时间代填。简介中的跨世代通用资源列表不等于视频实际使用了其中每个工具，当前工具版本也不等于旧视频版本。X 公开帖的正文、作者和日期通过公开 oEmbed 核对，保留当前规范账号链接；只概括可读原帖，不把演示、进展或短帖写成完整教程。Anubis 的道具打印机 [Gist 索引](https://gist.github.com/Lusamine/112d4230919fadd254f0e6dfca850471) 与其公开研究帖互相关联。

本轮从 YouTube 频道与视频简介继续追溯 [Retail Pokémon RNG](https://retailrng.com/) 的狩猎地带、钓鱼、高个体值定点、NPC／天气干扰及既有存档 SID 指南，以及 [夜綱的工具原始索引](https://scrapbox.io/yatsuna827827-12010999/%E4%BD%9C%E3%81%A3%E3%81%9F%E3%82%82%E3%81%AE)、ChatotTool 与 CoSearch 说明。Retail Pokémon RNG 的所选教程页面未明确署个人作者或发表日期，按站点署名，日期留空；不采用主题模板中的默认作者元数据。Coming Soon 占位页未收录。

Devon Studios 的作者与发表日期按官网文章元数据核对；其部分英文标题、English 标签对应的正文实际为意大利语，均按正文标注。官方工具 README 未注明发表日期，记为 `null`。旧版 [LuaScripts](https://github.com/DevonStudios/LuaScripts) 已停止维护，维护者指向 [Real96/PokeLua](https://github.com/Real96/PokeLua)；教程依赖的旧模拟器、插件及存档工具条件在各资料卡中注明。

已索引本次核对到的全部 **79 篇 Devon 官网教程**及 4 份官方英文工具说明。PokeLua 归属 Real96，第二世代在其 README 中仍标记为 `soon`。Tera Finder 文档用于朱紫种子枚举和编辑研究：每日 Seed 使用加密安全随机数，不能将计算器描述成可预测自然调日期推进的乱数流程。

## 发布到 GitHub Pages

1. 新建一个 GitHub 仓库并把项目文件推送到 `main`。
2. 在 Settings → Pages → Build and deployment → Source 中选择 **GitHub Actions**。
3. 在 Settings → Actions → General 中确认工作流具备必要权限（候选发现工作流会尝试写入仓库）。
4. 在 Actions 手动运行 `Deploy static archive` 一次，之后代码更改将自动构建并发布网站。

网站通过上面的 GitHub Pages 地址发布，HTML 为纯静态页面，没有后端服务。新版可继续迁移到 Astro，但当前版本为零依赖静态生成器，更便于修改验证。

## 版权与质量原则

- 仅使用日文、英文和意大利语原始资料，保留作者、原文标题、已注明的发表日期、原文 URL 与语言。
- 只公开自行撰写的简要索引与摘要；未经作者许可不直接公开原文完整机器翻译。
- 不把文章的发表日期误写成网站发现日期；不把猜想冒充已证实机制。
- 注明实机与模拟器的适用差异，以及 CFW、硬件自动化、旧版工具、草稿和实验性方法等条件。
- 插件读取、RNG 预测、自动输入和存档／内存编辑按实际用途注明。部分阿尔宙斯流程允许玩家本机无需破解，但仍需 SysBot 导出数据；朱紫团体战的循环调日期扫描不等于预测未来每日 Seed。

## 当前范围

当前 **417 条来源资料（日文 129 条、英文 209 条、意大利语 79 条）**，已包含第一至第九世代的代表性资料。覆盖红蓝黄、日版 N64 竞技场2、金银／水晶、红蓝宝石、绿宝石、GBA 与 Switch 版 FRLG、Pokémon BOX RS、Pokémon Channel、圆形竞技场及 Bonus Disc、XD、DPt、HGSS、BW／BW2、白森林、梦境雷达、XY／ORAS、SM／USUM、虚拟控制台传送、Let's Go、剑盾、BDSP、传说 阿尔宙斯及朱紫等游戏与场景。

2026-12-03 补录 Discord 社区公开资料与原发布页，共 21 条（日文 17 条、英文 4 条）。资料卡提供中文技术摘要、适用版本、已核对的下载或工具入口以及配套教程。来源包括 GBA 与 GameCube 工具、绿宝石日英对照表、HGSS 广播推进、BW Timer0、第七世代读针和剑盾巢穴 Seed。[浏览本批资料](https://axechaso.github.io/pokemon-rng-atlas/?q=Discord%E8%B5%84%E6%96%99#articles)。

2026-10-27：按周计划完成一次带回溯巡检和人工审核，新增 **8 条日文资料**，全站共 **396 条**。处理 TinyMT 状态逆算、HGSS 两种硬件的 ID 教程、BW2 PWT、WISHMKR／CHANNEL 自动化、彩票 SID 本地搜索、蒼玉玛纳霏和 HGSS 狩猎地带等资料；审核 12 条候选（8 条收录、4 条排除），并完成朱紫道具打印机原文修订审核。确认原文发生变化但没有证据证明技术结论改变；旧 Hatena 地址迁移、404 和正文提取失败均保留记录。[周维护记录](reports/weekly-maintenance-2026-10-27.md)列出本轮来源、限制和处理结论。

2026-10-26：同步「Blastoise-X RNG 资料挖掘」对话 10 月 21–26 日的研究成果，核对原始来源后新增 **40 条日文资料**（29 份图文研究／指南、11 份工具或源码说明），全站共 **388 条**。补充聒噪鸟 64 位 Seed 恢复、第四世代彩票 SID、BW2 孵化、对战地铁、迷人之躯、FRLG／绿宝石速通工具、GameCube 和 WISHMKR 校验和研究，并建立配套互链。活动日期不代替未注明的发表日期，历史停用、推测、失败实验与未运行工具分别说明；通用谜题及受限原始讨论留作补充线索。[同步核对说明](reports/blastoise-sync-2026-10-26.md)列出全部收录与保留项；网站搜索“Blastoise-X资料挖掘”可筛选本次 40 条。新增两处 Hatena Feed 入口，新收录 Hatena 正文将在后续巡检首次成功读取时建立基线；さき等非 Hatena 原文仍为人工核对。

2026-10-16：新增 **96 条来源**（英文 84 条、日文 12 条），包括 **75 支 YouTube 视频、14 份图文指南、7 份工具说明**，全站共 348 条、其中视频 93 条。补充早期世代 DV／状况复现、GBA 与 Switch 版 FRLG、GameCube Poké Spot／基拉祈、梦境雷达、第六／七世代钓鱼与特殊遭遇、BDSP 和道具打印机。新增 Retail Pokémon RNG 的实机指南、夜綱原作者工具页和 Scrapbox 操作说明，以及 EonTimer、FlowTimer、GC RNG Assistant、Offset Calculator 与 Auto Controller 2；视频、工具与图文互链。核对日期、硬件／破解／模拟器／ACE 条件及历史工具限制；未新增 PokemonRNG.com 来源。

2026-10-16：扩展 Hatena 跨博客发现、历史归档回溯与已收录原文修订检测，自动生成待审核清单和失败报告。新增资料巡检说明入口。候选等待人工核实，正式资料仍为 252 条。

2026-10-16：新增 **55 条来源**（英文 49 条、日文 6 条），包括 19 份工具说明、33 份图文教程与机制文档、1 支配套 YouTube 演示及 2 条 X 研究者原帖。沿 GitHub 作者、贡献者和原始引用补充 GB／GSC、第四世代每日物种与道具、Switch 版 FRLG、LGPE 隐藏道具及第三至第五世代机制，并主动扩展 Smogon、作者资料站和博客。增加配套互链，区分工具用途、补丁条件和历史结论；未新增 PokemonRNG.com 来源。

2026-10-16：新增 **55 条来源**（英文 49 条、日文 6 条），包括 13 份 GitHub Wiki、5 份工具／插件说明、17 份图文教程与研究索引、17 支 YouTube 视频、3 条 X 公开帖文。补充第六世代野生、群战、图鉴导航、剑盾道具项目及 BDSP 工具环境，增加资料形式筛选和配套来源互链；已注明元数据核对范围、工具条件和不可预测范围，未新增 PokemonRNG.com 来源。

2026-10-16：新增 **38 条来源**（意大利语 29 条、英文 9 条），补齐 Devon 官网当前 79 篇教程的索引，重点补充第三至第五世代捕获、孵化、ID 与配信基础流程，以及 CitraRNG 环境和 GameCube／GBA 联机配置。新增 Smogon 的 SM／USUM 孵化系列、TinyMT 参数表、3DSRNGTool、PokeLua、BDSP 参考实现与朱紫太晶团体战种子研究文档；核对旧工具限制、游戏范围与发布日期，未新增 PokemonRNG.com 来源。

2026-10-16：新增 **54 条 Devon Studios 来源**，包括 50 篇意大利语专题及 4 份英文工具说明。重点补充 GameCube 配信、礼物蛋、赠送与交换，第三至第五世代特殊遭遇，以及 3DS 校准、配信和动态 PID 孵化；扩展意大利语显示与语言关键词搜索。公开内容为原创摘要和来源索引，未转载完整正文。

2026-10-16：在首批 14 篇的基础上新增 36 篇（日文 26、英文 10），补充缺少的世代与游戏。收录范围尚未穷尽所有游戏和资料。
