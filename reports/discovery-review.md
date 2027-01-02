# Hatena 待审核更新清单

抓取时间（UTC）：2027-01-02T06:19:37+00:00

> 自动发现的线索，尚未核实语言、主题、作者和日期。只有人工写入 articles.json 才会公开为资料卡。

- 待审新来源：809；待审原文变化：18。
- 已收录 Hatena 原文：69；已有正文基线：69。首次基线不算修订。
- 其他 362 条来源暂不监测正文修订（含其他网站、GitHub、YouTube、X）。
- 本次请求：164/180；获取或解析失败：5。
- 发现通道：Hatena Bookmark 跨博客搜索（近期／历史热门）、博客 Feed、正文引用、轮换归档页。
- 搜索索引、排名、Feed 留存和请求预算限制覆盖范围，不能穷尽整个平台；未抓到不代表没有更新。
- 原站 updated、HTTP Last-Modified 与发现时间分别保留，均不冒充发表时间；书签日期只记索引时间。

## 本次覆盖与失败

| 通道 | 成功请求 | 失败请求 |
| --- | ---: | ---: |
| blog-archive | 8 | 0 |
| blog-feed | 23 | 1 |
| bookmark-search | 16 | 0 |
| candidate-verify | 8 | 4 |
| revision | 69 | 0 |

- [blog-feed](<https://d.hatena.ne.jp/spring_mao/rss>)：ValueError: redirect outside allowed public Hatena hosts

- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20130205>)：ValueError: redirected to a non-article page

- [candidate-verify](<https://d.hatena.ne.jp/milk4724/20130830/1377713396>)：HTTPError: HTTP Error 404: Not Found

- [candidate-verify](<https://milk4724.hatenablog.com/entry/20130829/1377713396>)：HTTPError: HTTP Error 404: Not Found

- [candidate-verify](<https://milk4724.hatenadiary.org/entry/2021/09/07/214034>)：HTTPError: HTTP Error 404: Not Found

### 尚未恢复的获取问题（含之前轮次）

- [blog-feed](<https://bzl.hatenablog.com/>) · 2026-10-27T01:49:16+00:00：redirect outside allowed public Hatena hosts
- [blog-feed](<https://sina-poke.hatenablog.com/>) · 2026-10-25T04:43:09+00:00：HTTP Error 404: Not Found
- [blog-feed](<https://d.hatena.ne.jp/spring_mao/>) · 2027-01-02T06:19:37+00:00：redirect outside allowed public Hatena hosts
- [blog-archive](<https://bzl.hatenablog.com/>) · 2026-10-27T01:49:16+00:00：robots.txt unavailable: redirect outside allowed public Hatena hosts
- [blog-archive](<https://sina-poke.hatenablog.com/>) · 2026-10-27T01:49:16+00:00：HTTP Error 404: Not Found
- [blog-archive](<https://d.hatena.ne.jp/spring_mao/>) · 2027-01-01T06:56:40+00:00：redirect outside allowed public Hatena hosts
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/20211113/1636737600>) · 2026-12-23T06:01:42+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/20141004/00000000>) · 2026-12-23T06:01:42+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/20220501/1651390812>) · 2026-12-22T06:45:02+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/20220505/1651395351>) · 2026-12-21T05:42:24+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/20220326/1648221467>) · 2026-12-21T05:42:24+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20140106>) · 2026-12-21T05:42:24+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20011202>) · 2026-12-21T05:42:24+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/20130920/1379613201>) · 2026-12-20T05:02:50+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://d.hatena.ne.jp/milk4724/20130830/1377713396>) · 2027-01-02T06:19:37+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20130516>) · 2026-12-30T06:30:54+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20030101>) · 2026-12-30T06:30:54+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020303>) · 2026-12-29T07:09:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020302>) · 2026-12-29T07:09:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020401>) · 2026-12-29T07:09:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020301>) · 2026-12-29T07:09:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020206>) · 2026-12-28T06:37:42+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020205>) · 2026-12-27T05:47:21+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020204>) · 2026-12-27T05:47:21+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020203>) · 2026-12-27T05:47:21+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020202>) · 2026-12-26T05:54:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020201>) · 2026-12-26T05:54:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020105>) · 2026-12-26T05:54:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020104>) · 2026-12-26T05:54:38+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020103>) · 2026-12-25T06:01:30+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020102>) · 2026-12-24T06:06:50+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20020101>) · 2026-12-24T06:06:50+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20130205>) · 2027-01-02T06:19:37+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://housuu2002.hatenadiary.org/entry/20090730/1248977700>) · 2026-12-22T06:45:02+00:00：ValueError: no unambiguous article body (roots=1, characters=67)
- [candidate-verify](<https://housuu2002.hatenadiary.org/entry/20090726/1248597051>) · 2026-12-22T06:45:02+00:00：ValueError: no unambiguous article body (roots=1, characters=36)
- [candidate-verify](<https://housuu2002.hatenadiary.org/entry/20090609/1244551755>) · 2026-12-21T05:42:24+00:00：ValueError: no unambiguous article body (roots=1, characters=84)
- [candidate-verify](<https://bowline-lab.hatenadiary.org/entry/20100206/1265384247>) · 2026-12-31T06:24:02+00:00：ValueError: no unambiguous article body (roots=1, characters=96)
- [candidate-verify](<https://housuu2002.hatenadiary.org/entry/20090927/1254079822>) · 2026-12-28T06:37:42+00:00：ValueError: no unambiguous article body (roots=1, characters=40)
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20220922/00000000>) · 2026-12-25T06:01:30+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20131010/1381338928>) · 2026-12-25T06:01:30+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20120528/0000000>) · 2026-12-22T06:45:02+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://housuu2002.hatenadiary.org/entry/20100102/1262426440>) · 2026-12-30T06:30:54+00:00：ValueError: no unambiguous article body (roots=1, characters=55)
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20250719/00000000>) · 2026-12-31T06:24:02+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20260502/00000000>) · 2026-12-28T06:37:42+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20250507/00000000>) · 2026-12-25T06:01:30+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20250503>) · 2026-12-28T06:37:42+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20130904/1378260865>) · 2026-12-20T05:02:50+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20120825/1345888765>) · 2026-12-23T06:01:42+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20211107/1636220447>) · 2026-12-20T05:02:50+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20130920/1379613201>) · 2026-12-31T06:24:02+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20131224>) · 2026-12-21T05:42:24+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20130810>) · 2026-12-20T05:02:50+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20220501/1651390812>) · 2026-12-22T06:45:02+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/2021/10/14/131539>) · 2026-12-19T05:14:46+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/2021/09/07/214034>) · 2027-01-02T06:19:37+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenadiary.org/entry/20240409/00000000>) · 2026-12-31T06:24:02+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20130829/1377713396>) · 2027-01-02T06:19:37+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/xxsakixx.com/archives/53673681.html%E2%80%9D>) · 2027-01-01T06:56:40+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/www.dropbox.com/sh/tndvd3sweuj19qv/AABKs_D9l7d7yv9iPGOm_DENa?dl=0%E2%80%9D>) · 2026-12-23T06:01:42+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/www.dropbox.com/sh/1rm0e3h2y191b6u/AACTUA1OKosHK_O1NeZ3VHsva?dl=0%E2%80%9D>) · 2026-12-23T06:01:42+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/hunter0245.hatenablog.com/archive%E2%80%9D>) · 2027-01-01T06:56:40+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://mahodoriproject.hatenablog.com/entry/___________________________________>) · 2026-12-31T06:24:02+00:00：ValueError: no unambiguous article body (roots=1, characters=28)
- [candidate-verify](<https://d.hatena.ne.jp/spring_mao/20111218/1324173403>) · 2026-12-30T06:30:54+00:00：ValueError: redirect outside allowed public Hatena hosts
- [candidate-verify](<https://d.hatena.ne.jp/metagross-armor/20090506>) · 2026-12-27T05:47:21+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/metagross-armor/20090102>) · 2026-12-24T06:06:50+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/ayuzak/20070713>) · 2027-01-01T06:56:40+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20140518>) · 2026-12-23T06:01:42+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20140219>) · 2026-12-21T05:42:24+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://d.hatena.ne.jp/buster_poke/20130905>) · 2026-12-20T05:02:50+00:00：ValueError: redirected to a non-article page
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20220505/1651395351>) · 2026-12-24T06:06:50+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://milk4724.hatenablog.com/entry/20220326/1648221467>) · 2026-12-21T05:42:24+00:00：HTTPError: HTTP Error 404: Not Found
- [candidate-verify](<https://bzl.hatenablog.com/entry/2020/01/05/212130>) · 2027-01-01T06:56:40+00:00：ValueError: redirect outside allowed public Hatena hosts

## 原文变化（需核实，不等于技术结论已修正）

### f736bd0314ed3433 · 日本版VCクリスタルでTID00000を狙う

[原文](<https://e52301147.hatenablog.com/entry/2023/03/09/183606>)

- 首次检测：2026-10-31T05:43:22+00:00；最近确认：2027-01-02T06:19:37+00:00。
- 变化字段：body_sha256, links_sha256, source_updated_raw；段落增／删 0/2。
- 正文链接增／删 0/5；图片等媒体地址增／删 0/0。
- 标题：日本版VCクリスタルでTID00000を狙う → 日本版VCクリスタルでTID00000を狙う。
- 字符数：1852 → 1660。
- 原站更新时间：2024-02-12T15:54:08+09:00 → 2026-10-30T19:24:38+09:00。
- 正文 SHA-256：`bc839c19a8466e9056d4154904d6131a2d40c4d71757dca069b8cf925a3b93fd` → `0b095b99f4812eb4f5c530605e20d1e61c92f957e5d43c19412c67ee51899e77`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 22bac1fce2d0470d · 【ポケモンSV】道具プリンター乱数調整ツール(Switch2対応・web版)

[原文](<https://milk4724.hatenablog.com/entry/20260620/00000000>)

- 首次检测：2026-11-01T06:07:06+00:00；最近确认：2026-11-06T06:48:23+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 2/2。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンSV】道具プリンター乱数調整ツール(Switch2対応・web版) → 【ポケモンSV】道具プリンター乱数調整ツール(Switch2対応・web版)。
- 字符数：5317 → 5325。
- 原站更新时间：2026-10-25T09:31:25+09:00 → 2026-10-31T15:19:21+09:00。
- 正文 SHA-256：`6be915f9ab686b9e2ed2a29f2dc49035678126e5abb6d81c9b795abf049b496b` → `901b487ba0ac7adca7168b585d9d7f98b9ea38be3f664bb95a339e2d59d3aade`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### d9462250eb590253 · 【ポケモンHGSS】赤いギャラドスの乱数調整

[原文](<https://milk4724.hatenablog.com/entry/20260922/00000000>)

- 首次检测：2026-11-01T06:07:06+00:00；最近确认：2026-11-01T06:07:06+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 1/1。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンHGSS】赤いギャラドスの乱数調整 → 【ポケモンHGSS】赤いギャラドスの乱数調整。
- 字符数：3172 → 3176。
- 原站更新时间：2026-09-19T12:19:12+09:00 → 2026-10-31T20:31:59+09:00。
- 正文 SHA-256：`88a596998f57b414374ebd12c42112ceeb9e30c2932488edb0b6cddfe8d0f1b6` → `087c2b95578c71a7c30ac64b4f21f4b02ffcf6e0fa84d61e5818cc8937df9365`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 97fe3d0e5d4b8c11 · 【ポケモンHGSS】赤いギャラドスの乱数調整

[原文](<https://milk4724.hatenablog.com/entry/20260922/00000000>)

- 首次检测：2026-11-02T06:06:04+00:00；最近确认：2027-01-02T06:19:37+00:00。
- 变化字段：body_sha256, media_sha256, source_updated_raw；段落增／删 19/1。
- 正文链接增／删 0/0；图片等媒体地址增／删 1/0。
- 标题：【ポケモンHGSS】赤いギャラドスの乱数調整 → 【ポケモンHGSS】赤いギャラドスの乱数調整。
- 字符数：3176 → 3409。
- 原站更新时间：2026-10-31T20:31:59+09:00 → 2026-11-02T07:07:25+09:00。
- 正文 SHA-256：`087c2b95578c71a7c30ac64b4f21f4b02ffcf6e0fa84d61e5818cc8937df9365` → `0273ed852ab84d5c8892d1612f155220f4b9a520ac7100d6619486051a2da4d3`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 749ff5a1a5b78ddb · 【ポケモンBW2】初心者向けの固定乱数(5genSearch-web使用版)

[原文](<https://milk4724.hatenablog.com/entry/20261012/00000000>)

- 首次检测：2026-11-06T06:48:23+00:00；最近确认：2027-01-02T06:19:37+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 1/1。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンBW2】初心者向けの固定乱数(5genSearch-web使用版) → 【ポケモンBW2】初心者向けの固定乱数(5genSearch-web使用版)。
- 字符数：6346 → 6346。
- 原站更新时间：2026-10-11T14:44:30+09:00 → 2026-11-06T10:42:41+09:00。
- 正文 SHA-256：`846f3d21ae206f1568ca88be6d7f84e85b435abd2c7b4912807b0dca9b61ab0e` → `bd0f38a8cd0e0d77c2eb12ecfef086ebc2d68d1ab4eea3f24586c0dd33014e67`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 7b6ef02e76487525 · 【ポケモンSV】道具プリンター乱数調整ツール(Switch2対応・web版)

[原文](<https://milk4724.hatenablog.com/entry/20260620/00000000>)

- 首次检测：2026-11-07T05:59:26+00:00；最近确认：2026-11-14T06:25:31+00:00。
- 变化字段：body_sha256, media_sha256, source_updated_raw；段落增／删 8/2。
- 正文链接增／删 0/0；图片等媒体地址增／删 1/0。
- 标题：【ポケモンSV】道具プリンター乱数調整ツール(Switch2対応・web版) → 【ポケモンSV】道具プリンター乱数調整ツール(Switch2対応・web版)。
- 字符数：5325 → 5484。
- 原站更新时间：2026-10-31T15:19:21+09:00 → 2026-11-07T14:41:31+09:00。
- 正文 SHA-256：`901b487ba0ac7adca7168b585d9d7f98b9ea38be3f664bb95a339e2d59d3aade` → `0af3929dd4dbcda8eeead45fa4e02034fb891167bc7024544875f64a83919399`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### d075b2fa3be786ba · 道具プリンター乱数調整ツール (Switch 1/2 対応・web版)

[原文](<https://milk4724.hatenablog.com/entry/20260620/00000000>)

- 首次检测：2026-11-15T06:33:55+00:00；最近确认：2027-01-02T06:19:37+00:00。
- 变化字段：title, source_updated_raw；段落增／删 0/0。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンSV】道具プリンター乱数調整ツール(Switch2対応・web版) → 道具プリンター乱数調整ツール (Switch 1/2 対応・web版)。
- 字符数：5484 → 5484。
- 原站更新时间：2026-11-07T14:41:31+09:00 → 2026-11-14T19:29:51+09:00。
- 正文 SHA-256：`0af3929dd4dbcda8eeead45fa4e02034fb891167bc7024544875f64a83919399` → `0af3929dd4dbcda8eeead45fa4e02034fb891167bc7024544875f64a83919399`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 3931cb3ef8af2ac1 · 【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』

[原文](<https://dokudenpa.hatenablog.jp/entry/CoSeedSorter>)

- 首次检测：2026-12-24T06:06:50+00:00；最近确认：2026-12-25T06:01:30+00:00。
- 变化字段：body_sha256, links_sha256, media_sha256, source_updated_raw；段落增／删 30/24。
- 正文链接增／删 1/2；图片等媒体地址增／删 19/19。
- 标题：【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』 → 【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』。
- 字符数：10702 → 10840。
- 原站更新时间：2026-09-12T00:59:10+09:00 → 2026-12-24T07:58:39+09:00。
- 正文 SHA-256：`02d0337728def3226c5a5f3c9ffe2654d2b1493412a0fbf00c4712a324eab735` → `7d28c0df06ed9c5c281c39a57efa81e42cdd5b7f58732cd653d442613a5bddf3`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 9745869b27fcb806 · 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/FRLG_EGG_RNG>)

- 首次检测：2026-12-24T06:06:50+00:00；最近确认：2026-12-25T06:01:30+00:00。
- 变化字段：body_sha256, media_sha256, source_updated_raw；段落增／删 20/9。
- 正文链接增／删 0/0；图片等媒体地址增／删 5/5。
- 标题：【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化 → 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化。
- 字符数：8014 → 8490。
- 原站更新时间：2026-09-12T00:54:20+09:00 → 2026-12-24T07:58:09+09:00。
- 正文 SHA-256：`1935598c0f52d8a019f48598834e5853f150cd4527cea7238771d14f9f4a8762` → `3dfb30b9cba4939414caf80f65eb2abaee34639d4e502e6bd2dc0f881d896916`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 9a96aa55931d87c6 · WISHMKR ＆ CHANNELジラーチ乱数完全自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Jirachi>)

- 首次检测：2026-12-24T06:06:50+00:00；最近确认：2026-12-25T06:01:30+00:00。
- 变化字段：body_sha256, media_sha256, source_updated_raw；段落增／删 8/8。
- 正文链接增／删 0/0；图片等媒体地址增／删 1/1。
- 标题：WISHMKR ＆ CHANNELジラーチ乱数完全自動化 → WISHMKR ＆ CHANNELジラーチ乱数完全自動化。
- 字符数：3815 → 3853。
- 原站更新时间：2026-09-12T00:58:55+09:00 → 2026-12-24T07:58:32+09:00。
- 正文 SHA-256：`b60ccda05877b73fcadbffe39396f55bb5f0f40b95a04d5985c7502b7de3ed4b` → `c3415d4429a227680f3cdb0f3e9bdd7f3e244c86fa754afb862399c04b89f27d`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 52019791cde0f85a · 【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』

[原文](<https://dokudenpa.hatenablog.jp/entry/CoSeedSorter>)

- 首次检测：2026-12-26T05:54:38+00:00；最近确认：2026-12-27T05:47:21+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 3/3。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』 → 【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』。
- 字符数：10840 → 10822。
- 原站更新时间：2026-12-24T07:58:39+09:00 → 2026-12-25T22:53:44+09:00。
- 正文 SHA-256：`7d28c0df06ed9c5c281c39a57efa81e42cdd5b7f58732cd653d442613a5bddf3` → `a93159c00e5b0fc5d07c7f590b9e8853b7a089ffc74cba5972457b7139609e5e`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### baf2025086bc53a7 · 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/FRLG_EGG_RNG>)

- 首次检测：2026-12-26T05:54:38+00:00；最近确认：2026-12-26T05:54:38+00:00。
- 变化字段：body_sha256, media_sha256, source_updated_raw；段落增／删 8/4。
- 正文链接增／删 0/0；图片等媒体地址增／删 1/0。
- 标题：【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化 → 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化。
- 字符数：8490 → 8619。
- 原站更新时间：2026-12-24T07:58:09+09:00 → 2026-12-26T10:06:48+09:00。
- 正文 SHA-256：`3dfb30b9cba4939414caf80f65eb2abaee34639d4e502e6bd2dc0f881d896916` → `539ab99ec509eaa7c7bf307eb9f21470102d37915dd7516e5ed04883e2f3d994`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 694e3e812bebf213 · WISHMKR ＆ CHANNELジラーチ乱数完全自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Jirachi>)

- 首次检测：2026-12-26T05:54:38+00:00；最近确认：2026-12-26T05:54:38+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 3/3。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：WISHMKR ＆ CHANNELジラーチ乱数完全自動化 → WISHMKR ＆ CHANNELジラーチ乱数完全自動化。
- 字符数：3853 → 3849。
- 原站更新时间：2026-12-24T07:58:32+09:00 → 2026-12-25T22:53:37+09:00。
- 正文 SHA-256：`c3415d4429a227680f3cdb0f3e9bdd7f3e244c86fa754afb862399c04b89f27d` → `8bb266cbad03b9bcbbc95ea3af0084c15c91f7b07f2484f7645d568611c8b83a`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### fd26aa35e6c03425 · 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/FRLG_EGG_RNG>)

- 首次检测：2026-12-27T05:47:21+00:00；最近确认：2026-12-29T07:09:38+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 3/0。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化 → 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化。
- 字符数：8619 → 8975。
- 原站更新时间：2026-12-26T10:06:48+09:00 → 2026-12-27T12:52:09+09:00。
- 正文 SHA-256：`539ab99ec509eaa7c7bf307eb9f21470102d37915dd7516e5ed04883e2f3d994` → `ed256101bef6bfc0faf30adbf931dcdf1595359fbcc0ab3719e568263f66202b`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 43ac7fc80fe661cb · WISHMKR ＆ CHANNELジラーチ乱数完全自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Jirachi>)

- 首次检测：2026-12-27T05:47:21+00:00；最近确认：2027-01-02T06:19:37+00:00。
- 变化字段：body_sha256, media_sha256, source_updated_raw；段落增／删 4/4。
- 正文链接增／删 0/0；图片等媒体地址增／删 2/2。
- 标题：WISHMKR ＆ CHANNELジラーチ乱数完全自動化 → WISHMKR ＆ CHANNELジラーチ乱数完全自動化。
- 字符数：3849 → 3905。
- 原站更新时间：2026-12-25T22:53:37+09:00 → 2026-12-26T16:38:51+09:00。
- 正文 SHA-256：`8bb266cbad03b9bcbbc95ea3af0084c15c91f7b07f2484f7645d568611c8b83a` → `f7f46a7afd346a9931e0b5981fe4c37efb3a422b322299bedce0a65bb9ddf002`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### b2a3587e2ab006e6 · 【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』

[原文](<https://dokudenpa.hatenablog.jp/entry/CoSeedSorter>)

- 首次检测：2026-12-28T06:37:42+00:00；最近确认：2027-01-02T06:19:37+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 1/1。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』 → 【ポケモンコロシアム】汎用乱数自動化プログラム『CoSeedSorter』。
- 字符数：10822 → 10871。
- 原站更新时间：2026-12-25T22:53:44+09:00 → 2026-12-28T00:01:19+09:00。
- 正文 SHA-256：`a93159c00e5b0fc5d07c7f590b9e8853b7a089ffc74cba5972457b7139609e5e` → `cbb665d4e881b0dc351098e9504c07b522253bb04df9081a9d603af7d23c4600`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 97a5e040f46bcb67 · 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/FRLG_EGG_RNG>)

- 首次检测：2026-12-30T06:30:54+00:00；最近确认：2026-12-30T06:30:54+00:00。
- 变化字段：body_sha256, source_updated_raw；段落增／删 1/1。
- 正文链接增／删 0/0；图片等媒体地址增／删 0/0。
- 标题：【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化 → 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化。
- 字符数：8975 → 8974。
- 原站更新时间：2026-12-27T12:52:09+09:00 → 2026-12-30T12:29:04+09:00。
- 正文 SHA-256：`ed256101bef6bfc0faf30adbf931dcdf1595359fbcc0ab3719e568263f66202b` → `e0d548abd4637ae6ff3705cde9e2fe5d295cb6693fc40d9ac31190c9185593d2`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。

### 24d01497473c7aaf · 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/FRLG_EGG_RNG>)

- 首次检测：2026-12-31T06:24:02+00:00；最近确认：2027-01-02T06:19:37+00:00。
- 变化字段：body_sha256, media_sha256, source_updated_raw；段落增／删 1/1。
- 正文链接增／删 0/0；图片等媒体地址增／删 2/2。
- 标题：【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化 → 【ポケモンFRLG】孵化乱数 徹底解説 ＆ 自動化。
- 字符数：8974 → 8981。
- 原站更新时间：2026-12-30T12:29:04+09:00 → 2026-12-30T21:15:47+09:00。
- 正文 SHA-256：`e0d548abd4637ae6ff3705cde9e2fe5d295cb6693fc40d9ac31190c9185593d2` → `9aaf34d0115c95289b5bbd0031d34be1cca06c0ab74921ea3fd85a21933d2049`。
- 核对原文与本站摘要、工具条件和相关研究后，用 README 中的审核命令确认。重复运行不会清除待审变化。


## 新来源候选

### SV裏ID特定ツール

[原文](<https://milk4724.hatenadiary.org/entry/20270101/1798792057>)

- 首次发现：2027-01-02；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed。
- 原文发表元数据：2027-01-01T17:27:37+09:00；原站更新时间：2027-01-02T11:43:11+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】4genSearch 導入方法

[原文](<https://milk4724.hatenadiary.org/entry/20231203/00000000>)

- 首次发现：2027-01-01；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240424/00000000。
- 原文发表元数据：2023-12-03T00:00:00+09:00；原站更新时间：2025-06-26T07:40:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】捕獲方法 レックウザ

[原文](<https://milk4724.hatenadiary.org/entry/20130904/1378260865>)

- 首次发现：2027-01-01；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240426/00000000。
- 原文发表元数据：2013-09-04T11:14:25+09:00；原站更新时间：2024-08-24T08:48:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター 乱数 (テラピース用の時間設定まとめ)

[原文](<https://milk4724.hatenadiary.org/entry/20240412/00000000>)

- 首次发现：2026-12-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240411/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240412/00000000。
- 原文发表元数据：2024-04-12T00:00:00+09:00；原站更新时间：2025-06-26T07:28:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【FEトラキア】乱数調整コツのちょっとした解説

[原文](<https://notwogetstwo.hatenablog.com/entry/2016/10/08/160812>)

- 首次发现：2026-12-30；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=16。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【聖魔の光石】魔物ドロップアイテム乱数調整

[原文](<https://notwogetstwo.hatenablog.com/entry/2016/09/05/005835>)

- 首次发现：2026-12-30；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=16。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】DP ひかえめ 6Vメタモン

[原文](<https://milk4724.hatenadiary.org/entry/20240102/00000000>)

- 首次发现：2026-12-30；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240103/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240102/00000000。
- 原文发表元数据：2024-01-02T00:00:00+09:00；原站更新时间：2024-03-06T10:21:32+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DP ID乱数 ID00000 SID00153 0x5B121F99 メロボID

[原文](<https://milk4724.hatenadiary.org/entry/20220821/00000000>)

- 首次发现：2026-12-30；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220822/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220821/00000000。
- 原文发表元数据：2022-08-21T00:00:00+09:00；原站更新时间：2026-01-03T16:41:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 初心者向け シント遺跡乱数

[原文](<https://milk4724.hatenadiary.org/entry/20240424/00000000>)

- 首次发现：2026-12-29；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000。
- 原文发表元数据：2024-04-24T00:00:00+09:00；原站更新时间：2024-08-01T15:52:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DP ひかえめ 6Vメタモン (3DS用)

[原文](<https://milk4724.hatenadiary.org/entry/20240103/00000000>)

- 首次发现：2026-12-29；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240201/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240103/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240102/00000000。
- 原文发表元数据：2024-01-03T00:00:00+09:00；原站更新时间：2024-03-06T10:22:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DP(ダイパ) PT(プラチナ) しあわせタマゴの効率的な回収方法

[原文](<https://milk4724.hatenadiary.org/entry/20231221/00000000>)

- 首次发现：2026-12-29；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240201/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231221/00000000。
- 原文发表元数据：2023-12-21T00:00:00+09:00；原站更新时间：2024-01-19T20:46:38+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン HGSS ウツギ御三家乱数 色チコリータ

[原文](<https://milk4724.hatenadiary.org/entry/20231214/00000000>)

- 首次发现：2026-12-29；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240201/00000000。
- 原文发表元数据：2023-12-14T00:00:00+09:00；原站更新时间：2026-03-18T08:43:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 エンカウント乱数

[原文](<https://milk4724.hatenadiary.org/entry/20230202/00000000>)

- 首次发现：2026-12-29；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20230202/00000000。
- 原文发表元数据：2023-02-02T00:00:00+09:00；原站更新时间：2023-11-10T15:43:43+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DP シンオウ御三家乱数

[原文](<https://milk4724.hatenadiary.org/entry/20220822/00000000>)

- 首次发现：2026-12-29；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240201/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220822/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220821/00000000。
- 原文发表元数据：2022-08-22T00:00:00+09:00；原站更新时间：2026-01-03T16:42:17+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW 彗星の欠片泥棒乱数(ペラップなし)

[原文](<https://milk4724.hatenadiary.org/entry/20210827/1630075570>)

- 首次发现：2026-12-29；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000。
- 原文发表元数据：2021-08-27T00:00:00+09:00；原站更新时间：2022-03-17T15:55:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### HGSS臆病4VDUA0用のID調整

[原文](<https://saka-30294.hatenablog.com/entry/20130929/1380452905>)

- 首次发现：2026-12-28；来源博客：saka-30294.hatenablog.com。
- 发现依据：blog-archive · https://saka-30294.hatenablog.com/archive?page=9。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 日本 プラチナ メロメロボディ野生乱数 ID調整

[原文](<https://saka-30294.hatenablog.com/entry/20130525/1369476981>)

- 首次发现：2026-12-28；来源博客：saka-30294.hatenablog.com。
- 发现依据：blog-archive · https://saka-30294.hatenablog.com/archive?page=9。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第5世代乱数】5genSearch用の補足資料

[原文](<https://milk4724.hatenadiary.org/entry/20231231/00000000>)

- 首次发现：2026-12-26；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20231230/00000000。
- 原文发表元数据：2023-12-31T00:00:00+09:00；原站更新时间：2024-02-05T16:17:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】5genSearch 導入方法

[原文](<https://milk4724.hatenadiary.org/entry/20231205/00000000>)

- 首次发现：2026-12-26；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20231230/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231231/00000000。
- 原文发表元数据：2023-12-05T00:00:00+09:00；原站更新时间：2026-01-03T16:44:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】オフセット+1の弊害

[原文](<https://milk4724.hatenadiary.org/entry/20220930/00000000>)

- 首次发现：2026-12-26；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20240107/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220930/00000000。
- 原文发表元数据：2022-09-30T00:00:00+09:00；原站更新时间：2023-10-15T20:03:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1 ジャイアントホールで あまいかおり を使う方法

[原文](<https://milk4724.hatenadiary.org/entry/20220928/00000000>)

- 首次发现：2026-12-26；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20231230/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220928/00000000。
- 原文发表元数据：2022-09-29T00:00:00+09:00；原站更新时间：2022-09-28T10:25:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS】孵化乱数用個体リスト出力ツールのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20261223/00000000>)

- 首次发现：2026-12-26；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed。
- 原文发表元数据：2026-12-23T00:00:00+09:00；原站更新时间：2026-12-24T20:38:49+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS】孵化乱数用個体リスト出力ツール

[原文](<https://milk4724.hatenablog.com/entry/20261222/00000000>)

- 首次发现：2026-12-26；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261223/00000000。
- 原文发表元数据：2026-12-22T00:00:00+09:00；原站更新时间：2026-12-24T20:39:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】PT ポケトレ併用メロボ乱数 陽気ドーブル

[原文](<https://milk4724.hatenadiary.org/entry/20231222/00000000>)

- 首次发现：2026-12-25；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20231225/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231222/00000000。
- 原文发表元数据：2023-12-22T00:00:00+09:00；原站更新时间：2024-04-01T20:20:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 パラメータ特定 (3DS用)

[原文](<https://milk4724.hatenadiary.org/entry/20240106/00000000>)

- 首次发现：2026-12-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20211108/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240107/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240212/00000000。
- 原文发表元数据：2024-01-06T00:00:00+09:00；原站更新时间：2025-10-29T12:49:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】孵化乱数用のカウンターのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20261228/00000000>)

- 首次发现：2026-12-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261227/00000000。
- 原文发表元数据：2026-12-28T00:00:00+09:00；原站更新时间：2026-12-24T15:05:59+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### 【ポケモンDPt用】孵化乱数用のカウンター

[原文](<https://milk4724.hatenablog.com/entry/20261227/00000000>)

- 首次发现：2026-12-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261228/00000000。
- 原文发表元数据：2026-12-27T00:00:00+09:00；原站更新时间：2026-12-24T15:07:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### 【ポケモンDPt・HGSS】孵化乱数調整補助ツール(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20261225/00000000>)

- 首次发现：2026-12-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed。
- 原文发表元数据：2026-12-25T00:00:00+09:00；原站更新时间：2026-12-24T13:22:49+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### 【ポケモンDPt・HGSS】孵化乱数調整ツール(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20261224/00000000>)

- 首次发现：2026-12-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261224/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261225/00000000。
- 原文发表元数据：2026-12-24T00:00:00+09:00；原站更新时间：2026-12-23T17:45:49+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【蒼炎の軌跡】乱数調整メモ

[原文](<https://notwogetstwo.hatenablog.com/entry/2017/05/07/183256>)

- 首次发现：2026-12-23；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=15。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第7世代乱数】色違いサトピカ

[原文](<https://milk4724.hatenadiary.org/entry/20220603/00000000>)

- 首次发现：2026-12-23；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2022-06-03T00:00:00+09:00；原站更新时间：2022-06-02T11:13:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン BW2 パラメータ特定 (初代DS DSlite用)

[原文](<https://milk4724.hatenadiary.org/entry/20211108/00000000>)

- 首次发现：2026-12-23；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20211107/1636220447; article-reference · https://milk4724.hatenadiary.org/entry/20240106/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240212/00000000。
- 原文发表元数据：2021-11-08T00:00:00+09:00；原站更新时间：2025-06-06T12:02:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【Switch版FRLG】初期SEED調査の結果報告

[原文](<https://tsukkakari.hatenadiary.org/entry/2026/12/22/000008>)

- 首次发现：2026-12-22；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-archive · https://tsukkakari.hatenadiary.org/archive?page=2; blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=3。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第5世代乱数】SSS4⇔5genSearchの互換性について

[原文](<https://milk4724.hatenadiary.org/entry/20240125/00000000>)

- 首次发现：2026-12-22；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220531/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231231/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240216/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240525/00000000。
- 原文发表元数据：2024-01-25T00:00:00+09:00；原站更新时间：2024-08-07T07:11:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### こちら

[原文](<https://milk4724.hatenadiary.org/entry/20211113/1636737600>)

- 首次发现：2026-12-22；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220514/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケモン BW1 パラメータ特定 (初代DS DSlite用)

[原文](<https://milk4724.hatenadiary.org/entry/20211107/1636220447>)

- 首次发现：2026-12-22；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220531/00000000。
- 原文发表元数据：2021-11-07T00:00:00+09:00；原站更新时间：2025-07-26T20:36:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### https://milk4724.hatenadiary.org/entry/20141004/00000000

[原文](<https://milk4724.hatenadiary.org/entry/20141004/00000000>)

- 首次发现：2026-12-22；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220602/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### PID孵化乱数検証

[原文](<https://milk4724.hatenadiary.org/entry/20220501/1651390812>)

- 首次发现：2026-12-21；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220505/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 色違いとIDの関連について

[原文](<https://milk4724.hatenadiary.org/entry/20220326/00000000>)

- 首次发现：2026-12-21；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20211113/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220326/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231201/00000000。
- 原文发表元数据：2022-03-26T00:00:00+09:00；原站更新时间：2022-04-25T14:01:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【RSE】大量発生を発生させる乱数調整をしたい。

[原文](<https://hope3gen.hatenablog.com/entry/2026/12/21/000000>)

- 首次发现：2026-12-21；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-feed · https://hope3gen.hatenablog.com/feed; article-reference · https://hope3gen.hatenablog.com/entry/2026/12/21/000000; blog-archive · https://hope3gen.hatenablog.com/archive?page=1; blog-archive · https://hope3gen.hatenablog.com/archive?page=2。
- 原文发表元数据：2026-12-21T00:00:00+09:00；原站更新时间：2026-12-21T02:24:09+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### sina-poke.hatenablog.com

[原文](<https://sina-poke.hatenablog.com/entry/2020/10/31/004455>)

- 首次发现：2026-12-20；来源博客：sina-poke.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220422/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220501/000000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### こちら

[原文](<https://milk4724.hatenadiary.org/entry/20220505/1651395351>)

- 首次发现：2026-12-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220501/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### https://milk4724.hatenadiary.org/entry/20220326/1648221467

[原文](<https://milk4724.hatenadiary.org/entry/20220326/1648221467>)

- 首次发现：2026-12-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220501/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220505/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第7世代乱数】SM・USUM(サンムーン・ウルトラサンムーン)共通 TSV TRV 特定方法

[原文](<https://milk4724.hatenadiary.org/entry/20211113/00000000>)

- 首次发现：2026-12-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20220422/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20211113/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2021-11-13T00:00:00+09:00；原站更新时间：2025-07-27T11:23:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### http://d.hatena.ne.jp/buster_poke/20140106

[原文](<https://d.hatena.ne.jp/buster_poke/20140106>)

- 首次发现：2026-12-20；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### この記事

[原文](<https://d.hatena.ne.jp/buster_poke/20011202>)

- 首次发现：2026-12-20；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20011203/1404880873。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＦＲＬＧ乱数 固定・野生（トップページ）

[原文](<https://buster-poke.hatenablog.com/entry/20020101/1367995421>)

- 首次发现：2026-12-20；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=16。
- 原文发表元数据：2002-01-01T15:43:41+09:00；原站更新时间：2002-01-01T06:43:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ツール解説 RSIDRNGCHK

[原文](<https://buster-poke.hatenablog.com/entry/20011203/1404880873>)

- 首次发现：2026-12-20；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=16。
- 原文发表元数据：2001-12-03T13:41:13+09:00；原站更新时间：2001-12-03T04:41:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ツール解説 RSIDRNG

[原文](<https://buster-poke.hatenablog.com/entry/20011202/1404878728>)

- 首次发现：2026-12-20；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=16。
- 原文发表元数据：2001-12-02T13:05:28+09:00；原站更新时间：2001-12-02T04:05:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ツール解説 RNGReporter

[原文](<https://buster-poke.hatenablog.com/entry/20011201/1404875270>)

- 首次发现：2026-12-20；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=16。
- 原文发表元数据：2001-12-01T12:07:50+09:00；原站更新时间：2001-12-01T03:07:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### https://milk4724.hatenadiary.org/entry/20130920/1379613201

[原文](<https://milk4724.hatenadiary.org/entry/20130920/1379613201>)

- 首次发现：2026-12-19；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/2021/10/11/035019。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 記事

[原文](<https://d.hatena.ne.jp/milk4724/20130830/1377713396>)

- 首次发现：2026-12-18；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20130829/1377713396。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンUSUM】【乱数調整】初期seed特定をより確実にやる方法

[原文](<https://notwogetstwo.hatenablog.com/entry/2018/01/14/230807>)

- 首次发现：2026-12-17；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=14。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### Gen4 孵化乱数ツール(TEST2)

[原文](<https://milk4724.hatenadiary.org/entry/20261214/1797231980>)

- 首次发现：2026-12-15；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2026-12-14T16:06:20+09:00；原站更新时间：2026-12-15T20:02:27+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### http://d.hatena.ne.jp/buster_poke/20130516

[原文](<https://d.hatena.ne.jp/buster_poke/20130516>)

- 首次发现：2026-12-15；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020301/1368498453; article-reference · https://buster-poke.hatenablog.com/entry/20020302/1368499647。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＸＤ乱数メモＴＯＰ

[原文](<https://d.hatena.ne.jp/buster_poke/20030101>)

- 首次发现：2026-12-15；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20030102/1394557182。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 徘徊ラティ編

[原文](<https://d.hatena.ne.jp/buster_poke/20020303>)

- 首次发现：2026-12-15；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020301/1368498453。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＢＶ保存法編

[原文](<https://d.hatena.ne.jp/buster_poke/20020302>)

- 首次发现：2026-12-15；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020301/1368498453; article-reference · https://buster-poke.hatenablog.com/entry/20020303/1368510957。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ３ｇ捕獲要員のすゝめ

[原文](<https://d.hatena.ne.jp/buster_poke/20020401>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107; article-reference · https://buster-poke.hatenablog.com/entry/20020301/1368498453; article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### http://d.hatena.ne.jp/buster_poke/20020301

[原文](<https://d.hatena.ne.jp/buster_poke/20020301>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107; article-reference · https://buster-poke.hatenablog.com/entry/20020302/1368499647; article-reference · https://buster-poke.hatenablog.com/entry/20020303/1368510957; article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### メソッド４乱数編

[原文](<https://d.hatena.ne.jp/buster_poke/20020206>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＲＳ乱数総集編

[原文](<https://d.hatena.ne.jp/buster_poke/20020205>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 電池有り乱数編

[原文](<https://d.hatena.ne.jp/buster_poke/20020204>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 本番編

[原文](<https://d.hatena.ne.jp/buster_poke/20020203>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107; article-reference · https://buster-poke.hatenablog.com/entry/20020202/1368103748。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＩＤ調整編

[原文](<https://d.hatena.ne.jp/buster_poke/20020202>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107; article-reference · https://buster-poke.hatenablog.com/entry/20020203/1368167350。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＲＳ乱数トップページ

[原文](<https://d.hatena.ne.jp/buster_poke/20020201>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020202/1368103748; article-reference · https://buster-poke.hatenablog.com/entry/20020203/1368167350; article-reference · https://buster-poke.hatenablog.com/entry/20020204/1373114742; article-reference · https://buster-poke.hatenablog.com/entry/20020205/1384072454; article-reference · https://buster-poke.hatenablog.com/entry/20020206/1402559144; article-reference · https://buster-poke.hatenablog.com/entry/20020301/1368498453; article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＧＢＡエンカウント編

[原文](<https://d.hatena.ne.jp/buster_poke/20020105>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020104/1367997946; article-reference · https://buster-poke.hatenablog.com/entry/20020203/1368167350; article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 本番編

[原文](<https://d.hatena.ne.jp/buster_poke/20020104>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020103/1367991188; article-reference · https://buster-poke.hatenablog.com/entry/20020105/1368000909; article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RNGReporter編

[原文](<https://d.hatena.ne.jp/buster_poke/20020103>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020102/1367987782; article-reference · https://buster-poke.hatenablog.com/entry/20020104/1367997946; article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### サンダーループ編

[原文](<https://d.hatena.ne.jp/buster_poke/20020102>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020103/1367991188; article-reference · https://buster-poke.hatenablog.com/entry/20020101/1367995421。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＦＲＬＧ乱数トップページ

[原文](<https://d.hatena.ne.jp/buster_poke/20020101>)

- 首次发现：2026-12-14；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20020102/1367987782; article-reference · https://buster-poke.hatenablog.com/entry/20020103/1367991188; article-reference · https://buster-poke.hatenablog.com/entry/20020104/1367997946; article-reference · https://buster-poke.hatenablog.com/entry/20020105/1368000909; article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107; article-reference · https://buster-poke.hatenablog.com/entry/20020301/1368498453。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＸＤ乱数メモ 乱数調整解説

[原文](<https://buster-poke.hatenablog.com/entry/20030102/1394557182>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2003-01-02T01:59:42+09:00；原站更新时间：2003-01-01T16:59:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ｅｍ乱数 固定・野生・徘徊（徘徊ラティ編）

[原文](<https://buster-poke.hatenablog.com/entry/20020303/1368510957>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-03-03T14:55:57+09:00；原站更新时间：2002-03-03T05:55:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ｅｍ乱数 固定・野生・徘徊（ＢＶ保存法編）

[原文](<https://buster-poke.hatenablog.com/entry/20020302/1368499647>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-03-02T11:47:27+09:00；原站更新时间：2002-03-02T02:47:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ｅｍ乱数 固定・野生・徘徊（トップページ）

[原文](<https://buster-poke.hatenablog.com/entry/20020301/1368498453>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-03-01T11:27:33+09:00；原站更新时间：2002-03-01T02:27:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 ＲＳ乱数 固定・野生（メソッド４乱数編）

[原文](<https://buster-poke.hatenablog.com/entry/20020206/1402559144>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-02-06T16:45:44+09:00；原站更新时间：2002-02-06T07:45:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定・野生（総集編）

[原文](<https://buster-poke.hatenablog.com/entry/20020205/1384072454>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-02-05T17:34:14+09:00；原站更新时间：2002-02-05T08:34:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定・野生（電池有り乱数編）

[原文](<https://buster-poke.hatenablog.com/entry/20020204/1373114742>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-02-04T21:45:42+09:00；原站更新时间：2002-02-04T12:45:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定・野生（本番編）

[原文](<https://buster-poke.hatenablog.com/entry/20020203/1368167350>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-02-03T15:29:10+09:00；原站更新时间：2002-02-03T06:29:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定・野生（ＩＤ調整編）

[原文](<https://buster-poke.hatenablog.com/entry/20020202/1368103748>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-02-02T21:49:08+09:00；原站更新时间：2002-02-02T12:49:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定・野生（トップページ）

[原文](<https://buster-poke.hatenablog.com/entry/20020201/1368100107>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-02-01T20:48:27+09:00；原站更新时间：2002-02-01T11:48:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＦＲＬＧ乱数 固定・野生（ＧＢＡエンカウント編）

[原文](<https://buster-poke.hatenablog.com/entry/20020105/1368000909>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-01-05T17:15:09+09:00；原站更新时间：2002-01-05T08:15:09+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＦＲＬＧ乱数 固定・野生（本番編）

[原文](<https://buster-poke.hatenablog.com/entry/20020104/1367997946>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-01-04T16:25:46+09:00；原站更新时间：2002-01-04T07:25:46+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＦＲＬＧ乱数 固定・野生（RNGReporter編）

[原文](<https://buster-poke.hatenablog.com/entry/20020103/1367991188>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-01-03T14:33:08+09:00；原站更新时间：2002-01-03T05:33:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＦＲＬＧ乱数 固定・野生（サンダーループ編）

[原文](<https://buster-poke.hatenablog.com/entry/20020102/1367987782>)

- 首次发现：2026-12-14；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=15。
- 原文发表元数据：2002-01-02T13:36:22+09:00；原站更新时间：2002-01-02T04:36:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Gen4 孵化乱数ツール(TEST)

[原文](<https://milk4724.hatenadiary.org/entry/20261213/1797135147>)

- 首次发现：2026-12-13；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed。
- 原文发表元数据：2026-12-13T13:12:27+09:00；原站更新时间：2026-12-13T19:58:41+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンHGSS 】シンクロ要員を簡単に集める方法

[原文](<https://milk4724.hatenadiary.org/entry/20111206/00000000>)

- 首次发现：2026-12-13；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenadiary.org/entry/20111117/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20111206/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220602/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231216/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240101/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240118/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240201/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240405/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240406/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240407/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240408/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240416/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240417/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240418/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240419/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240420/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240421/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240422/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240423/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240426/00000000。
- 原文发表元数据：2011-12-06T00:00:00+09:00；原站更新时间：2026-03-18T08:41:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS】連続色違いseed検索ツールのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20261220/00000000>)

- 首次发现：2026-12-13；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20261219/00000000。
- 原文发表元数据：2026-12-20T00:00:00+09:00；原站更新时间：2026-12-10T07:13:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### 乱数調整用ツール

[原文](<https://bowline-lab.hatenadiary.org/entry/20090120/1232382214>)

- 首次发现：2026-12-13；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=4。
- 原文发表元数据：2009-01-20T01:23:34+09:00；原站更新时间：2009-01-19T16:23:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数調整用ツール

[原文](<https://bowline-lab.hatenadiary.org/entry/20090118/1232271957>)

- 首次发现：2026-12-13；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=4。
- 原文发表元数据：2009-01-18T18:45:57+09:00；原站更新时间：2009-01-18T09:45:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### tomoka-poke.hatenablog.com

[原文](<https://tomoka-poke.hatenablog.com/entry/2017/12/15/170433>)

- 首次发现：2026-12-12；来源博客：tomoka-poke.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20251101/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンDPt・HGSS】連続色違いseed検索ツール

[原文](<https://milk4724.hatenablog.com/entry/20261219/00000000>)

- 首次发现：2026-12-12；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20261221/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261219/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261220/00000000。
- 原文发表元数据：2026-12-19T00:00:00+09:00；原站更新时间：2026-12-10T17:32:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### 【ポケモンHGSS専用】スマホだけで固定・徘徊乱数などを完結させるための記事(ブクマ用)

[原文](<https://milk4724.hatenablog.com/entry/20261215/00000000>)

- 首次发现：2026-12-12；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261215/00000000。
- 原文发表元数据：2026-12-15T00:00:00+09:00；原站更新时间：2026-12-12T09:42:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### ポケモンのコピー・改造と法律問題 - オシャボ厳選推進委員会

[原文](<https://onigohri362.hatenablog.com/entry/2015/12/05/223851>)

- 首次发现：2026-12-11；来源博客：onigohri362.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンZA】過去作との連動に向けての準備とZA環境のおさらい

[原文](<https://milk4724.hatenablog.com/entry/20251101/00000000>)

- 首次发现：2026-12-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251101/00000000。
- 原文发表元数据：2025-11-01T00:00:00+09:00；原站更新时间：2026-11-14T13:46:49+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【MH3G】護石の乱数調整について色々メモ書き(ほんとにメモ程度(超メモ))

[原文](<https://hope3gen.hatenablog.com/entry/2026/12/10/232005>)

- 首次发现：2026-12-11；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-feed · https://hope3gen.hatenablog.com/feed; article-reference · https://hope3gen.hatenablog.com/entry/2026/12/10/232005; blog-archive · https://hope3gen.hatenablog.com/archive?page=4; blog-archive · https://hope3gen.hatenablog.com/archive?page=5; blog-archive · https://hope3gen.hatenablog.com/archive?page=1; blog-archive · https://hope3gen.hatenablog.com/archive?page=2。
- 原文发表元数据：2026-12-10T23:20:05+09:00；原站更新时间：2026-12-10T23:40:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【Wii,WiiU】自動化環境の構築

[原文](<https://hope3gen.hatenablog.com/entry/2024/04/11/233412>)

- 首次发现：2026-12-11；来源博客：hope3gen.hatenablog.com。
- 发现依据：article-reference · https://hope3gen.hatenablog.com/entry/2026/12/10/232005; article-reference · https://hope3gen.hatenablog.com/entry/2024/04/11/233412。
- 原文发表元数据：2024-04-11T23:34:12+09:00；原站更新时间：2024-05-10T19:56:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンEm】絵画BVSeed保存自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/PaintSeed>)

- 首次发现：2026-12-11；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/2024/03/15/044316。
- 原文发表元数据：2024-06-14T00:00:00+09:00；原站更新时间：2026-09-12T00:47:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンプラチナ】2匹連続で色違いにする乱数調整(実践編)

[原文](<https://milk4724.hatenablog.com/entry/20261221/00000000>)

- 首次发现：2026-12-10；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261221/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261219/00000000。
- 原文发表元数据：2026-12-21T00:00:00+09:00；原站更新时间：2026-12-10T17:33:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### 【ポケモンEm】バトルチューブ完全自動化によるBP稼ぎ

[原文](<https://dokudenpa.hatenablog.jp/entry/2024/03/15/044316>)

- 首次发现：2026-12-10；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/kazanpaimaster。
- 原文发表元数据：2024-03-15T04:43:16+09:00；原站更新时间：2026-09-12T00:43:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### タッツー

[原文](<https://d.hatena.ne.jp/buster_poke/20130205>)

- 首次发现：2026-12-09；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20130207/1360163791。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＲＳ乱数 野生乱数（色ヘイガニ）

[原文](<https://buster-poke.hatenablog.com/entry/20130207/1360163791>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-02-07T00:16:31+09:00；原站更新时间：2013-02-06T15:16:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 野生乱数（色サニーゴ）

[原文](<https://buster-poke.hatenablog.com/entry/20130206/1360163791>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-02-06T00:16:31+09:00；原站更新时间：2013-02-05T15:16:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 野生乱数（色タッツー）

[原文](<https://buster-poke.hatenablog.com/entry/20130205/1359986193>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-02-05T22:56:33+09:00；原站更新时间：2013-02-05T13:56:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 野生乱数（色ヒトデマン）

[原文](<https://buster-poke.hatenablog.com/entry/20130204/1359914662>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-02-04T03:04:22+09:00；原站更新时间：2013-02-03T18:04:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 野生乱数（色ヨマワル）

[原文](<https://buster-poke.hatenablog.com/entry/20130201/1359998810>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-02-01T02:26:50+09:00；原站更新时间：2013-01-31T17:26:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 野生乱数（色コイキング）

[原文](<https://buster-poke.hatenablog.com/entry/20130131/1359642488>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-01-31T23:28:08+09:00；原站更新时间：2013-01-31T14:28:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 孵化乱数（色ラッキー）

[原文](<https://buster-poke.hatenablog.com/entry/20130129/1359469533>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-01-29T23:25:33+09:00；原站更新时间：2013-01-29T14:25:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定ラティアス

[原文](<https://buster-poke.hatenablog.com/entry/20130119/1358615974>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-01-19T02:19:34+09:00；原站更新时间：2013-01-18T17:19:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定ラティオス

[原文](<https://buster-poke.hatenablog.com/entry/20130117/1358399431>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-01-17T14:10:31+09:00；原站更新时间：2013-01-17T05:10:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 固定カイオーガ

[原文](<https://buster-poke.hatenablog.com/entry/20130116/1358320192>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-01-16T16:09:52+09:00；原站更新时间：2013-01-16T07:09:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ｅｍ乱数 徘徊ラティオス

[原文](<https://buster-poke.hatenablog.com/entry/20130112/1357922076>)

- 首次发现：2026-12-08；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=14。
- 原文发表元数据：2013-01-12T01:34:36+09:00；原站更新时间：2013-01-11T16:34:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】ドードリオのきのみどり & ミニポケモンでジャンプの攻略メモ

[原文](<https://dokudenpa.hatenablog.jp/entry/2024/01/09/194501>)

- 首次发现：2026-12-07；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/2024/01/29/000603。
- 原文发表元数据：2024-01-09T19:45:01+09:00；原站更新时间：2026-09-12T00:41:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 原理的にはDPtの初期seedに制限は無い

[原文](<https://bowline-lab.hatenadiary.org/entry/20090720/1248022212>)

- 首次发现：2026-12-07；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=3。
- 原文发表元数据：2009-07-20T01:50:12+09:00；原站更新时间：2009-07-19T16:50:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 初期seed調整？

[原文](<https://bowline-lab.hatenadiary.org/entry/20090205/1233844128>)

- 首次发现：2026-12-07；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=3。
- 原文发表元数据：2009-02-05T23:28:48+09:00；原站更新时间：2009-02-05T14:28:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### シンプルタイマーを基にした新しいポケモン乱数調整用タイマー「スマートジャージタイマー」の紹介

[原文](<https://njsenpai.hatenablog.com/entry/2025/06/17/154452>)

- 首次发现：2026-12-06；来源博客：njsenpai.hatenablog.com。
- 发现依据：blog-feed · https://njsenpai.hatenablog.com/feed; blog-archive · https://njsenpai.hatenablog.com/archive?page=1; blog-archive · https://njsenpai.hatenablog.com/archive?page=2。
- 原文发表元数据：2025-06-17T15:44:52+09:00；原站更新时间：2025-06-20T00:29:12+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンDPt専用】スマホだけで固定・徘徊乱数などを完結させるための記事(ブクマ用)

[原文](<https://milk4724.hatenablog.com/entry/20261212/00000000>)

- 首次发现：2026-12-06；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261221/00000000。
- 原文发表元数据：2026-12-12T00:00:00+09:00；原站更新时间：2026-12-12T09:31:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 上昇負荷レジスチル

[原文](<https://mahodoriproject.hatenablog.com/entry/9>)

- 首次发现：2026-12-06；来源博客：mahodoriproject.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220201/00000000。
- 原文发表元数据：2020-08-19T21:23:16+09:00；原站更新时间：2020-08-19T12:23:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 上昇負荷レジロック

[原文](<https://mahodoriproject.hatenablog.com/entry/8>)

- 首次发现：2026-12-06；来源博客：mahodoriproject.hatenablog.com。
- 发现依据：article-reference · https://miga0547.hatenablog.com/entry/2024/02/14/233000。
- 原文发表元数据：2020-08-19T11:54:07+09:00；原站更新时间：2020-08-19T02:54:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＶＩＲＴＵＡＬＳＥＸ

[原文](<https://mahodoriproject.hatenablog.com/entry/14>)

- 首次发现：2026-12-06；来源博客：mahodoriproject.hatenablog.com。
- 发现依据：article-reference · https://miga0547.hatenablog.com/entry/2024/02/14/233000。
- 原文发表元数据：2020-10-13T23:29:27+09:00；原站更新时间：2020-10-13T14:29:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【GC自動化】GCMA1.0について

[原文](<https://larvesta10.hatenablog.com/entry/2024/05/15/012806>)

- 首次发现：2026-12-06；来源博客：larvesta10.hatenablog.com。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-05-15T01:28:06+09:00；原站更新时间：2024-05-15T01:28:32+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRSE】固定・野生色厳選自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/yaseiirogensen>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation; article-reference · https://dokudenpa.hatenablog.jp/entry/Abra。
- 原文发表元数据：2024-04-26T22:10:29+09:00；原站更新时间：2026-09-12T00:44:17+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRSE】かざんばい集め自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/kazanpaimaster>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-04-13T23:46:42+09:00；原站更新时间：2026-09-12T00:44:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRSE】プレミアボール回収自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/PremierBall>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-07-15T00:00:00+09:00；原站更新时间：2026-09-12T00:49:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRSE】ポケルス感染乱数自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Pokerus>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-04-27T22:13:07+09:00；原站更新时间：2026-12-02T19:44:24+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】きんのたま集め自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Nugget>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-07-04T00:00:00+09:00；原站更新时间：2026-09-12T00:49:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】ちいさなキノコ回収完全自動化 + 泥棒自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Mushroom>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-07-21T00:00:00+09:00；原站更新时间：2026-09-12T00:51:20+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンEm】IDくじ乱数解説＆日替わりイベント自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/LotoID>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-07-05T00:00:00+09:00；原站更新时间：2026-09-12T00:49:20+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRSE】ハートのウロコ回収完全自動化 + 泥棒自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/HeartScale>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation; article-reference · https://dokudenpa.hatenablog.jp/entry/Mushroom。
- 原文发表元数据：2024-07-20T00:00:00+09:00；原站更新时间：2026-09-12T00:51:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンEm】なつき度上げ自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Friendship>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-07-03T00:00:00+09:00；原站更新时间：2026-09-12T00:48:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRSE】ヒンバス釣り自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Feebas>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-05-11T00:00:00+09:00；原站更新时间：2026-09-12T00:45:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】景品受取自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/Abra>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-07-13T00:00:00+09:00；原站更新时间：2026-09-12T00:49:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンEm】トレーナーヒルを利用したゴージャスボール自動回収

[原文](<https://dokudenpa.hatenablog.jp/entry/2024/02/21/070423>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-02-21T07:04:23+09:00；原站更新时间：2026-09-12T00:42:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】発売20周年記念！自動化を使用した令和式じまんシール集め

[原文](<https://dokudenpa.hatenablog.jp/entry/2024/01/29/000603>)

- 首次发现：2026-12-06；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-01-29T00:06:03+09:00；原站更新时间：2026-09-12T00:41:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 個体値列の進行度いじりながら初期seed検索できる奴

[原文](<https://sugarchud1152.hatenablog.com/entry/2025/05/28/202033>)

- 首次发现：2026-12-05；来源博客：sugarchud1152.hatenablog.com。
- 发现依据：blog-feed · https://sugarchud1152.hatenablog.com/feed; blog-archive · https://sugarchud1152.hatenablog.com/archive?page=1; blog-archive · https://sugarchud1152.hatenablog.com/archive?page=2; blog-archive · https://sugarchud1152.hatenablog.com/archive?page=3。
- 原文发表元数据：2025-05-28T20:20:33+09:00；原站更新时间：2025-05-28T20:20:33+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### スマートジャージタイマー

[原文](<https://njsenpai.hatenablog.com/entry/2025/06/20/001945>)

- 首次发现：2026-12-05；来源博客：njsenpai.hatenablog.com。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_RNG。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケモンBW 野生乱数メモ

[原文](<https://elephantau.hatenablog.com/entry/2026/01/20/003037>)

- 首次发现：2026-12-05；来源博客：elephantau.hatenablog.com。
- 发现依据：blog-feed · https://elephantau.hatenablog.com/feed; blog-archive · https://elephantau.hatenablog.com/archive?page=1; blog-archive · https://elephantau.hatenablog.com/archive?page=2; blog-archive · https://elephantau.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-01-20T00:30:37+09:00；原站更新时间：2026-09-24T22:38:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW2のID調整

[原文](<https://elephantau.hatenablog.com/entry/2026/01/11/182106>)

- 首次发现：2026-12-05；来源博客：elephantau.hatenablog.com。
- 发现依据：blog-feed · https://elephantau.hatenablog.com/feed; blog-archive · https://elephantau.hatenablog.com/archive?page=1; blog-archive · https://elephantau.hatenablog.com/archive?page=2; blog-archive · https://elephantau.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-01-11T18:21:06+09:00；原站更新时间：2026-01-11T18:21:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンクリスタル ID調整

[原文](<https://elephantau.hatenablog.com/entry/2025/07/21/121634>)

- 首次发现：2026-12-05；来源博客：elephantau.hatenablog.com。
- 发现依据：blog-feed · https://elephantau.hatenablog.com/feed; blog-archive · https://elephantau.hatenablog.com/archive?page=1; article-reference · https://elephantau.hatenablog.com/entry/2025/12/21/141113; blog-archive · https://elephantau.hatenablog.com/archive?page=2; blog-archive · https://elephantau.hatenablog.com/archive?page=3。
- 原文发表元数据：2025-07-21T12:16:34+09:00；原站更新时间：2025-12-21T11:06:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンコロシアム 乱数消費の検証 雷の伝説

[原文](<https://elephantau.hatenablog.com/entry/2024/10/24/020608>)

- 首次发现：2026-12-05；来源博客：elephantau.hatenablog.com。
- 发现依据：blog-feed · https://elephantau.hatenablog.com/feed; blog-archive · https://elephantau.hatenablog.com/archive?page=1。
- 原文发表元数据：2024-10-24T02:06:08+09:00；原站更新时间：2024-10-24T02:06:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンコロシアム 乱数消費の検証 結晶塔の帝王

[原文](<https://elephantau.hatenablog.com/entry/2024/09/16/143601>)

- 首次发现：2026-12-05；来源博客：elephantau.hatenablog.com。
- 发现依据：blog-feed · https://elephantau.hatenablog.com/feed; blog-archive · https://elephantau.hatenablog.com/archive?page=1。
- 原文发表元数据：2024-09-16T14:36:01+09:00；原站更新时间：2024-09-17T03:22:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンコロシアム乱数調整の準備編

[原文](<https://elephantau.hatenablog.com/entry/2024/09/15/135802>)

- 首次发现：2026-12-05；来源博客：elephantau.hatenablog.com。
- 发现依据：blog-feed · https://elephantau.hatenablog.com/feed; blog-archive · https://elephantau.hatenablog.com/archive?page=1。
- 原文发表元数据：2024-09-15T13:58:02+09:00；原站更新时间：2024-09-17T00:32:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン3世代自動化総論

[原文](<https://dokudenpa.hatenablog.jp/entry/Gen3_Automation>)

- 首次发现：2026-12-05；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_RNG。
- 原文发表元数据：2024-12-25T07:31:51+09:00；原站更新时间：2026-09-12T00:58:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### taiyaki3gen.hatenablog.com

[原文](<https://taiyaki3gen.hatenablog.com/entry/2019/10/11/001248>)

- 首次发现：2026-12-04；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### sugarchud1152.hatenablog.com

[原文](<https://sugarchud1152.hatenablog.com/entry/2025/05/11/130050>)

- 首次发现：2026-12-04；来源博客：sugarchud1152.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; blog-feed · https://sugarchud1152.hatenablog.com/feed; blog-archive · https://sugarchud1152.hatenablog.com/archive?page=1; blog-archive · https://sugarchud1152.hatenablog.com/archive?page=2; blog-archive · https://sugarchud1152.hatenablog.com/archive?page=3。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### こちらの記事

[原文](<https://sina-poke.hatenablog.com/entry/2024/05/19/121032?_gl=1%2A1y8fktn%2A_gcl_au%2AMjEyNzAxNzg5My4xNzE2MDQ0NzQ1>)

- 首次发现：2026-12-04；来源博客：sina-poke.hatenablog.com。
- 发现依据：article-reference · https://e52301147.hatenablog.com/entry/2024/05/19/120843。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### potaxyz.hatenablog.jp

[原文](<https://potaxyz.hatenablog.jp/entry/2022/07/09/180000>)

- 首次发现：2026-12-04；来源博客：potaxyz.hatenablog.jp。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ブログ用素材】めざめるパワー計算ツールのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20260420/00000000>)

- 首次发现：2026-12-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/20250921/00000000。
- 原文发表元数据：2026-04-20T00:00:00+09:00；原站更新时间：2026-04-20T05:42:29+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 配布ポケモン検索フォーム

[原文](<https://milk4724.hatenablog.com/entry/20251010/00000000>)

- 首次发现：2026-12-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2025-10-10T00:00:00+09:00；原站更新时间：2026-10-29T17:41:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### めざめるパワー計算ツール(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20250921/00000000>)

- 首次发现：2026-12-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/20250921/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260420/00000000。
- 原文发表元数据：2025-09-21T00:00:00+09:00；原站更新时间：2026-11-11T17:43:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 改造ポケモン判定チェッカー

[原文](<https://milk4724.hatenablog.com/entry/202501010/00000000>)

- 首次发现：2026-12-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2025-10-10T00:00:00+09:00；原站更新时间：2026-05-23T18:19:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【期間限定】～受付終了済 色違いのムゲンダイナ シリアルコード 複数入手方法

[原文](<https://milk4724.hatenablog.com/entry/20221104/00000000>)

- 首次发现：2026-12-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2022-11-04T00:00:00+09:00；原站更新时间：2022-11-04T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 海外言語とニックネーム変更仕様

[原文](<https://milk4724.hatenablog.com/entry/20220201/00000000>)

- 首次发现：2026-12-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/20220201/00000000。
- 原文发表元数据：2022-02-01T00:00:00+09:00；原站更新时间：2025-12-08T14:45:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 海外版第三世代でめちゃくちゃなニックネームのポケモンを作ろう

[原文](<https://miga0547.hatenablog.com/entry/2024/02/14/233000>)

- 首次发现：2026-12-04；来源博客：miga0547.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2024-02-14T23:30:00+09:00；原站更新时间：2025-01-30T22:21:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【HGSS】ポケウォーカー乱数 マイクテスト消費法

[原文](<https://kikuchitakenoko.hatenablog.com/entry/2025/12/15/000000>)

- 首次发现：2026-12-04；来源博客：kikuchitakenoko.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://kikuchitakenoko.hatenablog.com/entry/2025/12/15/000000。
- 原文发表元数据：2025-12-15T00:00:00+09:00；原站更新时间：2025-12-25T22:57:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 「乱数調整」タグについて

[原文](<https://housuu2002.hatenadiary.org/entry/20090730/1248977700>)

- 首次发现：2026-12-04；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 疑似乱数調整解説動画

[原文](<https://housuu2002.hatenadiary.org/entry/20090726/1248597051>)

- 首次发现：2026-12-04；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 乱数調整

[原文](<https://housuu2002.hatenadiary.org/entry/20090609/1244551755>)

- 首次发现：2026-12-04；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケモン VC第二世代のID調整について

[原文](<https://elephantau.hatenablog.com/entry/2025/12/21/141113>)

- 首次发现：2026-12-04；来源博客：elephantau.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; blog-feed · https://elephantau.hatenablog.com/feed; blog-archive · https://elephantau.hatenablog.com/archive?page=1; blog-archive · https://elephantau.hatenablog.com/archive?page=2; blog-archive · https://elephantau.hatenablog.com/archive?page=3。
- 原文发表元数据：2025-12-21T14:11:13+09:00；原站更新时间：2025-12-21T14:24:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 絵画SEEDを知る

[原文](<https://elephantau.hatenablog.com/entry/2024/09/22/154953>)

- 首次发现：2026-12-04；来源博客：elephantau.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2024-09-22T15:49:53+09:00；原站更新时间：2024-09-22T17:36:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 瞬きを利用したPID孵化ズレ調整

[原文](<https://e52301147.hatenablog.com/entry/2026/06/17/233223>)

- 首次发现：2026-12-04；来源博客：e52301147.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2026-06-17T23:32:23+09:00；原站更新时间：2026-06-22T16:22:19+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### VC青でサンダーの状況再現をする

[原文](<https://e52301147.hatenablog.com/entry/2023/08/21/135535>)

- 首次发现：2026-12-04；来源博客：e52301147.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://e52301147.hatenablog.com/entry/2023/08/21/135535。
- 原文发表元数据：2023-08-21T13:55:35+09:00；原站更新时间：2024-02-12T15:51:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン3世代乱数総論

[原文](<https://dokudenpa.hatenablog.jp/entry/Gen3_RNG>)

- 首次发现：2026-12-04；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_RNG。
- 原文发表元数据：2025-12-25T18:34:51+09:00；原站更新时间：2026-09-27T04:06:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 調べたランダムイベントの処理まとめ（需要皆無）

[原文](<https://miga0547.hatenablog.com/entry/2024/03/12/000000>)

- 首次发现：2026-12-02；来源博客：miga0547.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20241105/00000000。
- 原文发表元数据：2024-03-12T00:00:00+09:00；原站更新时间：2025-01-06T18:12:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ｅｍ乱数 意地っ張りシンクロ有り野生乱数

[原文](<https://buster-poke.hatenablog.com/entry/20130521/1369122075>)

- 首次发现：2026-12-01；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=13。
- 原文发表元数据：2013-05-21T16:41:15+09:00；原站更新时间：2013-05-21T07:41:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＦＲＬＧ乱数 野生色ゴース

[原文](<https://buster-poke.hatenablog.com/entry/20130511/1368163822>)

- 首次发现：2026-12-01；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=13。
- 原文发表元数据：2013-05-11T14:30:22+09:00；原站更新时间：2013-05-11T05:30:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 新方式ポケウォーカー乱数調整に対応完了

[原文](<https://bowline-lab.hatenadiary.org/entry/20100226/1267113843>)

- 首次发现：2026-11-30；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=2。
- 原文发表元数据：2010-02-26T01:04:03+09:00；原站更新时间：2010-02-25T16:04:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケウォーカーでコース選択時に設定される初期seedまわりの修正

[原文](<https://bowline-lab.hatenadiary.org/entry/20100225/1267027390>)

- 首次发现：2026-11-30；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=2。
- 原文发表元数据：2010-02-25T01:03:10+09:00；原站更新时间：2010-02-24T16:03:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### DP初期seed用フレーム

[原文](<https://bowline-lab.hatenadiary.org/entry/20100206/1265384247>)

- 首次发现：2026-11-30；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### HGSS日付変更乱数消費

[原文](<https://bowline-lab.hatenadiary.org/entry/20100203/1265125796>)

- 首次发现：2026-11-30；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=2。
- 原文发表元数据：2010-02-03T00:49:56+09:00；原站更新时间：2010-02-02T15:49:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数調整用ツールの使い方について

[原文](<https://bowline-lab.hatenadiary.org/entry/20091108/1257683893>)

- 首次发现：2026-11-30；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-archive · https://bowline-lab.hatenadiary.org/archive?page=2。
- 原文发表元数据：2009-11-08T21:38:13+09:00；原站更新时间：2009-11-08T12:38:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】スマホのみで固定シンボルの乱数調整を行う方法

[原文](<https://milk4724.hatenablog.com/entry/20261129/00000000>)

- 首次发现：2026-11-29；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261129/00000000。
- 原文发表元数据：2026-11-29T00:00:00+09:00；原站更新时间：2026-11-29T14:03:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 「はじめから」にしたときの初期Seed決定のタイミング

[原文](<https://housuu2002.hatenadiary.org/entry/20091107/1257593214>)

- 首次发现：2026-11-28；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=3。
- 原文发表元数据：2009-11-07T20:26:54+09:00；原站更新时间：2009-11-07T11:26:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### お休み日+裏ID調査など

[原文](<https://housuu2002.hatenadiary.org/entry/20091103/1257258371>)

- 首次发现：2026-11-28；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=3。
- 原文发表元数据：2009-11-03T23:26:11+09:00；原站更新时间：2009-11-03T14:26:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 疑似乱数調整解説動画(HG/SS編)

[原文](<https://housuu2002.hatenadiary.org/entry/20090927/1254079822>)

- 首次发现：2026-11-28；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=3。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ダブルスロットによる初期Seed変動調査

[原文](<https://housuu2002.hatenadiary.org/entry/20090731/1249059681>)

- 首次发现：2026-11-28；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=3。
- 原文发表元数据：2009-07-31T02:01:21+09:00；原站更新时间：2009-07-30T17:01:21+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt 4か所同時に光る草むらを出すポケトレ乱数

[原文](<https://milk4724.hatenablog.com/entry/20240401/00000001>)

- 首次发现：2026-11-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20130617/1371310876。
- 原文发表元数据：2024-04-01T00:00:00+09:00；原站更新时间：2024-04-01T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 自販機乱数のお話

[原文](<https://blastoise-x.hatenablog.com/entry/2013/01/28/113411>)

- 首次发现：2026-11-26；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20130202/1359437354。
- 原文发表元数据：2013-01-28T11:34:11+09:00；原站更新时间：2013-01-28T02:34:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 色違い三つ節ノココッチを5世代で乱数調整する方法

[原文](<https://hikineet777.hatenablog.com/entry/2023/03/19/202547>)

- 首次发现：2026-11-25；来源博客：hikineet777.hatenablog.com。
- 发现依据：blog-feed · https://hikineet777.hatenablog.com/feed; blog-archive · https://hikineet777.hatenablog.com/archive?page=1; blog-archive · https://hikineet777.hatenablog.com/archive?page=2。
- 原文发表元数据：2023-03-19T20:25:47+09:00；原站更新时间：2023-03-19T11:25:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 7世代のID調整のやり方

[原文](<https://hikineet777.hatenablog.com/entry/2022/07/23/210952>)

- 首次发现：2026-11-25；来源博客：hikineet777.hatenablog.com。
- 发现依据：blog-feed · https://hikineet777.hatenablog.com/feed; blog-archive · https://hikineet777.hatenablog.com/archive?page=1; blog-archive · https://hikineet777.hatenablog.com/archive?page=2。
- 原文发表元数据：2022-07-23T21:09:52+09:00；原站更新时间：2022-07-23T12:09:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW徘徊ボルトロス色違い乱数調整を100%成功させる方法

[原文](<https://hikineet777.hatenablog.com/entry/2022/01/24/025446>)

- 首次发现：2026-11-25；来源博客：hikineet777.hatenablog.com。
- 发现依据：blog-feed · https://hikineet777.hatenablog.com/feed; blog-archive · https://hikineet777.hatenablog.com/archive?page=1; blog-archive · https://hikineet777.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2022-01-24T02:54:46+09:00；原站更新时间：2022-01-23T17:54:46+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### PWツール 孵化乱数消費の設定方法の変更

[原文](<https://bowline-lab.hatenadiary.org/entry/20100411/1270916262>)

- 首次发现：2026-11-25；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：blog-feed · https://bowline-lab.hatenadiary.org/feed; blog-archive · https://bowline-lab.hatenadiary.org/archive?page=1。
- 原文发表元数据：2010-04-11T01:17:42+09:00；原站更新时间：2010-04-10T16:17:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンPt】プラチナ やぶれたせかい ギラティナの乱数調整(スマホ対応)※ID0-153用

[原文](<https://milk4724.hatenablog.com/entry/20261124/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20261124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20261129/00000000。
- 原文发表元数据：2026-11-24T00:00:00+09:00；原站更新时间：2026-11-24T09:40:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンPt】プラチナ御三家乱数(ID0-153用・スマホ対応)

[原文](<https://milk4724.hatenablog.com/entry/20261119/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261119/00000000。
- 原文发表元数据：2026-11-19T00:00:00+09:00；原站更新时间：2026-11-18T21:59:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP】ポケトレ連鎖乱数 臆病5Vトゲピー♀(天の恵み)

[原文](<https://milk4724.hatenablog.com/entry/20260918/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260918/00000000。
- 原文发表元数据：2026-09-18T00:00:00+09:00；原站更新时间：2026-09-25T21:42:23+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1・BW2】ものひろい乱数(ペラップなし可)

[原文](<https://milk4724.hatenablog.com/entry/20260605/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260605/00000000。
- 原文发表元数据：2026-06-05T23:57:56+09:00；原站更新时间：2026-07-06T00:20:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW2】彗星の欠片泥棒乱数(ペラップなし)

[原文](<https://milk4724.hatenablog.com/entry/20260602/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260602/00000000。
- 原文发表元数据：2026-06-02T00:00:00+09:00；原站更新时间：2026-06-07T10:39:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】 すいせいのかけら併用物拾い乱数

[原文](<https://milk4724.hatenablog.com/entry/20260530/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260530/00000000。
- 原文发表元数据：2026-05-30T00:00:00+09:00；原站更新时间：2026-09-19T10:02:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt/HGSS】フレームと時間の計算機

[原文](<https://milk4724.hatenablog.com/entry/20251206/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2025-12-06T00:00:00+09:00；原站更新时间：2026-07-18T10:07:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン DPt 森の洋館 幽霊幼女連続招霊乱数

[原文](<https://milk4724.hatenablog.com/entry/20241105/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20241105/00000000。
- 原文发表元数据：2024-11-05T00:00:00+09:00；原站更新时间：2026-02-25T14:53:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1/BW2共通 水泡乱数 ママンボウ (5genSearch使用版)

[原文](<https://milk4724.hatenablog.com/entry/20240218/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-02-18T00:00:00+09:00；原站更新时间：2026-06-07T23:24:17+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1/BW2共通 砂煙乱数(5genSearch使用版)

[原文](<https://milk4724.hatenablog.com/entry/20240217/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-02-17T00:00:00+09:00；原站更新时间：2025-07-26T10:15:46+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ほしのかけらの効率的な回収方法

[原文](<https://milk4724.hatenablog.com/entry/20240208/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240207/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240208/00000000。
- 原文发表元数据：2024-02-08T00:00:00+09:00；原站更新时间：2024-02-08T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンプラチナ】Pt ほしのかけらの効率的な回収方法

[原文](<https://milk4724.hatenablog.com/entry/20240207/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240207/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240208/00000000。
- 原文发表元数据：2024-02-07T00:00:00+09:00；原站更新时间：2026-01-27T22:37:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt 2か所同時に光る草むらを出すポケトレ乱数

[原文](<https://milk4724.hatenablog.com/entry/20240205/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240401/00000001。
- 原文发表元数据：2024-02-05T00:00:00+09:00；原站更新时间：2026-09-23T00:12:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモンDPt メロボ乱数 おくびょう5V ゲンガー

[原文](<https://milk4724.hatenablog.com/entry/20240120/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240120/00000000。
- 原文发表元数据：2024-01-20T00:00:00+09:00；原站更新时间：2025-11-28T20:53:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】【3DS用】DPt メロボ釣り乱数 ようき5V ギャラドス②

[原文](<https://milk4724.hatenablog.com/entry/20240119/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240119/00000000。
- 原文发表元数据：2024-01-19T00:00:00+09:00；原站更新时间：2025-12-21T21:42:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン DPt メロボ乱数 おくびょうめざパ炎 イーブイ♀

[原文](<https://milk4724.hatenablog.com/entry/20240115/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240115/00000000。
- 原文发表元数据：2024-01-15T00:00:00+09:00；原站更新时间：2025-11-28T21:01:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt メロボ乱数 ようき5V ムックル

[原文](<https://milk4724.hatenablog.com/entry/20240114/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240114/00000000。
- 原文发表元数据：2024-01-14T00:00:00+09:00；原站更新时间：2024-01-14T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】ダイパ・プラチナ メロボ釣り乱数 ようき5V ギャラドス

[原文](<https://milk4724.hatenablog.com/entry/20240112/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240112/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240119/00000000。
- 原文发表元数据：2024-01-12T00:00:00+09:00；原站更新时间：2026-01-29T10:40:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンプラチナ】 Ptメロボ乱数 ようき5V フカマル

[原文](<https://milk4724.hatenablog.com/entry/20240111/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240111/00000000。
- 原文发表元数据：2024-01-11T00:00:00+09:00；原站更新时间：2026-10-06T00:27:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】 配達員乱数 (応用編)

[原文](<https://milk4724.hatenablog.com/entry/20240110/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240105/00000000。
- 原文发表元数据：2024-01-10T00:00:00+09:00；原站更新时间：2024-01-10T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン BW1 配達員乱数 (3DS用)

[原文](<https://milk4724.hatenablog.com/entry/20240105/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240110/00000000。
- 原文发表元数据：2024-01-05T00:00:00+09:00；原站更新时间：2026-01-26T19:18:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】Pt メロボ釣り乱数 ようき Lv100コイキング

[原文](<https://milk4724.hatenablog.com/entry/202400204/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/202400204/00000000。
- 原文发表元数据：2024-02-04T20:17:19+09:00；原站更新时间：2024-02-04T20:17:19+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【お知らせ】一部記事の公開中止について

[原文](<https://milk4724.hatenablog.com/entry/20231224/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-24T00:00:00+09:00；原站更新时间：2026-09-06T14:59:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt メロボ乱数 臆病めざパ氷ラクライ

[原文](<https://milk4724.hatenablog.com/entry/20231223/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231223/00000000。
- 原文发表元数据：2023-12-23T00:00:00+09:00；原站更新时间：2023-12-23T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンPt】PT ハートのウロコの効率的な回収方法

[原文](<https://milk4724.hatenablog.com/entry/20231220/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231220/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240207/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240208/00000000。
- 原文发表元数据：2023-12-20T00:00:00+09:00；原站更新时间：2026-01-27T22:22:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】ひかえめ6V ヒードラン 0x52140289

[原文](<https://milk4724.hatenablog.com/entry/20231217/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231217/00000000。
- 原文发表元数据：2023-12-17T00:00:00+09:00；原站更新时间：2026-11-09T09:38:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】ダイパ プラチナ ヒンバスの釣り位置の特定方法(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20231210/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20120519/1337359121; article-reference · https://milk4724.hatenablog.com/entry/20231210/00000000。
- 原文发表元数据：2023-12-10T00:00:00+09:00；原站更新时间：2026-05-03T16:42:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンPT】 臆病5V シェイミ (3DS対応版)

[原文](<https://milk4724.hatenablog.com/entry/20231101/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231101/00000000。
- 原文发表元数据：2023-11-01T00:00:00+09:00；原站更新时间：2026-11-09T09:34:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】バトルサブウェイ乱数 実践編

[原文](<https://milk4724.hatenablog.com/entry/20230707/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20230707/00000000。
- 原文发表元数据：2023-07-07T00:00:00+09:00；原站更新时间：2023-07-07T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW・BW2 季節研究所温度乱数

[原文](<https://milk4724.hatenablog.com/entry/20230625/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20230625/00000000。
- 原文发表元数据：2023-06-25T00:00:00+09:00；原站更新时间：2023-06-25T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 海外BW2 韓国W2 Timer0安定法調査

[原文](<https://milk4724.hatenablog.com/entry/20220922/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第5世代乱数】BW 2匹同時色乱数

[原文](<https://milk4724.hatenablog.com/entry/2021/08/29/043912>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2021-08-29T00:00:00+09:00；原站更新时间：2026-05-05T17:00:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DP ポケトレ連鎖乱数 陽気6Vメタモン【ネタ乱数】

[原文](<https://milk4724.hatenablog.com/entry/20151003/00000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2015-10-03T00:00:00+09:00；原站更新时间：2015-10-03T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### HGSS むしとり大会最高得点乱数

[原文](<https://milk4724.hatenablog.com/entry/20140823/1408723152>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2014-08-23T00:59:12+09:00；原站更新时间：2014-08-23T00:59:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### エンカウント調査

[原文](<https://milk4724.hatenablog.com/entry/20131010/1381338928>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンプラチナ】光る草むらを同時に2つ出現させるポケトレ乱数

[原文](<https://milk4724.hatenablog.com/entry/20130617/1371310876>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2013-06-17T00:41:16+09:00；原站更新时间：2026-05-22T21:44:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】サイズ乱数 最大サイズのコイキング を釣る方法

[原文](<https://milk4724.hatenablog.com/entry/20130406/1365218805>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20130404/1365039650。
- 原文发表元数据：2013-04-06T12:26:45+09:00；原站更新时间：2013-04-06T12:26:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】サイズ乱数 最大サイズのコイキング・テッポウオ

[原文](<https://milk4724.hatenablog.com/entry/20130404/1365039650>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2013-04-04T00:00:00+09:00；原站更新时间：2013-04-04T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケチェックに関して

[原文](<https://milk4724.hatenablog.com/entry/20130313/1363172783>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2013-03-13T20:06:23+09:00；原站更新时间：2026-05-23T19:01:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW自販機乱数 7連続当たりを引くまで帰れま10

[原文](<https://milk4724.hatenablog.com/entry/20130202/1359437354>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2013-02-02T14:29:14+09:00；原站更新时间：2013-02-02T14:29:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第４世代乱数】【検証】DPtで釣れるヒンバスのテーブルの仮説

[原文](<https://milk4724.hatenablog.com/entry/20121111/1350611761>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2012-11-11T10:56:01+09:00；原站更新时间：2026-05-01T18:06:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP】おくびょう 6Vメタモン

[原文](<https://milk4724.hatenablog.com/entry/20121014/1350148513>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20121014/1350148513。
- 原文发表元数据：2012-10-14T00:00:00+09:00；原站更新时间：2026-09-21T21:56:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### メロメロボディ性格値一覧表

[原文](<https://milk4724.hatenablog.com/entry/20120528/0000000>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンDPt】ダイパ・プラチナ メロメロボディ乱数併用日替わり 釣り乱数 色違いヒンバス

[原文](<https://milk4724.hatenablog.com/entry/20120519/1337359121>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231210/00000000。
- 原文发表元数据：2012-05-19T00:00:00+09:00；原站更新时间：2026-09-21T22:07:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】 ダイパ・プラチナ ギラティナ いじっぱり5v 0xc20b0af4

[原文](<https://milk4724.hatenablog.com/entry/20120503/1336053880>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20120503/1336053880。
- 原文发表元数据：2012-05-03T23:04:40+09:00；原站更新时间：2026-11-09T09:40:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP】 炭鉱博物館乱数 ひかえめ6V オムナイト 0x52140289

[原文](<https://milk4724.hatenablog.com/entry/20120218/1329041303>)

- 首次发现：2026-11-24；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20120218/1329041303。
- 原文发表元数据：2012-02-18T19:08:23+09:00；原站更新时间：2026-05-01T18:08:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 7世代野生乱数のやり方(おすすめ乱数調整位置の画像あり)

[原文](<https://hikineet777.hatenablog.com/entry/2023/07/08/184344>)

- 首次发现：2026-11-24；来源博客：hikineet777.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; blog-feed · https://hikineet777.hatenablog.com/feed; blog-archive · https://hikineet777.hatenablog.com/archive?page=1; blog-archive · https://hikineet777.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2023-07-08T18:43:44+09:00；原站更新时间：2023-08-09T19:47:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケウォーカーの乱数調整

[原文](<https://error-astray.hatenablog.com/entry/20091214>)

- 首次发现：2026-11-24；来源博客：error-astray.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://bowline-lab.hatenadiary.org/entry/2020/09/06/162015。
- 原文发表元数据：2009-12-14T00:00:00+09:00；原站更新时间：2009-12-13T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケウォーカー乱数調整の関連情報まとめ

[原文](<https://bowline-lab.hatenadiary.org/entry/2020/09/06/162015>)

- 首次发现：2026-11-24；来源博客：bowline-lab.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-feed · https://bowline-lab.hatenadiary.org/feed; blog-archive · https://bowline-lab.hatenadiary.org/archive?page=1; article-reference · https://bowline-lab.hatenadiary.org/entry/2020/09/06/162015; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://kikuchitakenoko.hatenablog.com/entry/2025/12/15/000000。
- 原文发表元数据：2020-09-06T16:20:15+09:00；原站更新时间：2020-09-06T07:20:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 御三家乱数①(5genSearch使用版)

[原文](<https://milk4724.hatenablog.com/entry/20250726/00000000>)

- 首次发现：2026-11-23；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260930/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250726/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2025-07-26T00:00:00+09:00；原站更新时间：2025-07-26T17:50:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数調整用ツールについての雑感

[原文](<https://housuu2002.hatenadiary.org/entry/20100321/1269193361>)

- 首次发现：2026-11-23；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=2。
- 原文发表元数据：2010-03-21T02:42:41+09:00；原站更新时间：2010-03-20T17:42:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 初期Seedの上位2桁と徘徊位置の関係 その２

[原文](<https://housuu2002.hatenadiary.org/entry/20100102/1262426440>)

- 首次发现：2026-11-23；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 月別、可能な初期Seed上位2桁

[原文](<https://housuu2002.hatenadiary.org/entry/20100101/1262356495>)

- 首次发现：2026-11-23；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=2。
- 原文发表元数据：2010-01-01T23:34:55+09:00；原站更新时间：2010-01-01T14:34:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 初期Seedの上位2桁と徘徊位置の関係

[原文](<https://housuu2002.hatenadiary.org/entry/20091214/1260818565>)

- 首次发现：2026-11-23；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-archive · https://housuu2002.hatenadiary.org/archive?page=2。
- 原文发表元数据：2009-12-14T04:22:45+09:00；原站更新时间：2009-12-13T19:22:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】タイプ:ヌル 乱数の手引書

[原文](<https://milk4724.hatenablog.com/entry/20240220/00000000>)

- 首次发现：2026-11-22；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240220/00000000。
- 原文发表元数据：2024-02-20T00:00:00+09:00；原站更新时间：2026-08-14T13:04:49+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 性格値の話

[原文](<https://blastoise-x.hatenablog.com/entry/2014/03/18/%E6%80%A7%E6%A0%BC%E5%80%A4%E3%81%AE%E8%A9%B1>)

- 首次发现：2026-11-22；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250726/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220326/00000000。
- 原文发表元数据：2014-03-18T01:41:13+09:00；原站更新时间：2014-03-17T16:41:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### pokezei.hatenadiary.org

[原文](<https://pokezei.hatenadiary.org/entry/20120316/1331902653>)

- 首次发现：2026-11-21；来源博客：pokezei.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; blog-feed · https://pokezei.hatenadiary.org/feed; blog-archive · https://pokezei.hatenadiary.org/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20231223/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンBW1】 御三家乱数(スマホ対応・5genSearch-web使用版)

[原文](<https://milk4724.hatenablog.com/entry/20260406/00000000>)

- 首次发现：2026-11-21；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231213/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260406/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2026-04-06T00:00:00+09:00；原站更新时间：2026-05-06T13:20:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】マイクテストを利用した御三家乱数

[原文](<https://milk4724.hatenablog.com/entry/20260403/00000000>)

- 首次发现：2026-11-21；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231213/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231211/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260403/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260406/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2026-04-03T00:00:00+09:00；原站更新时间：2026-06-05T06:51:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW2 御三家乱数(5genSearch)

[原文](<https://milk4724.hatenablog.com/entry/20250719/00000000>)

- 首次发现：2026-11-21；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231213/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第5世代乱数】ポケモンBW1 御三家乱数(SSS4使用版)

[原文](<https://milk4724.hatenablog.com/entry/20231212/00000000>)

- 首次发现：2026-11-21；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231213/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2023-12-12T00:00:00+09:00；原站更新时间：2026-04-05T11:31:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1 御三家乱数(5genSearch使用版)

[原文](<https://milk4724.hatenablog.com/entry/20231211/00000000>)

- 首次发现：2026-11-21；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231213/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231211/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260403/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2023-12-11T00:00:00+09:00；原站更新时间：2026-04-05T11:31:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】ウツギ御三家乱数(3DS用・スマホ対応)

[原文](<https://milk4724.hatenablog.com/entry/20260320/00000000>)

- 首次发现：2026-11-20；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260401/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260320/00000000。
- 原文发表元数据：2026-03-20T00:00:00+09:00；原站更新时间：2026-05-08T19:31:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1/BW2】 アララギ御三家乱数の補助資料(生成処理の解説)

[原文](<https://milk4724.hatenablog.com/entry/20231213/00000000>)

- 首次发现：2026-11-20；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231211/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250726/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2023-12-13T00:00:00+09:00；原站更新时间：2026-07-18T17:18:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### https://milk4724.hatenablog.com/entry/20260202/00000000

[原文](<https://milk4724.hatenablog.com/entry/20260502/00000000>)

- 首次发现：2026-11-19；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260202/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### https://milk4724.hatenablog.com/entry/20260207/00000000

[原文](<https://milk4724.hatenablog.com/entry/20250507/00000000>)

- 首次发现：2026-11-19；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260207/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンHGSS】焼けた塔用 徘徊位置計算ツール(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20261101/00000000>)

- 首次发现：2026-11-18；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260130/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261101/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-11-01T00:00:00+09:00；原站更新时间：2026-10-31T06:45:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】徘徊位置計算ツールのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20260129/00000000>)

- 首次发现：2026-11-18；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260130/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260131/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-01-29T00:00:00+09:00；原站更新时间：2026-09-02T18:11:46+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW2】隠し穴乱数の手引書

[原文](<https://milk4724.hatenablog.com/entry/20260122/00000000>)

- 首次发现：2026-11-18；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260122/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2026-01-22T00:00:00+09:00；原站更新时间：2026-08-11T20:58:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW乱数調整

[原文](<https://housuu2002.hatenadiary.org/entry/20100929/1285766517>)

- 首次发现：2026-11-18；来源博客：housuu2002.hatenadiary.org。
- 发现依据：blog-feed · https://housuu2002.hatenadiary.org/feed; blog-archive · https://housuu2002.hatenadiary.org/archive?page=1。
- 原文发表元数据：2010-09-29T22:21:57+09:00；原站更新时间：2010-09-29T13:21:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW BW2 配達員乱数の個体生成調査

[原文](<https://milk4724.hatenablog.com/entry/20220801/0000000000>)

- 首次发现：2026-11-17；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220801/0000000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240110/00000000。
- 原文发表元数据：2022-08-01T00:00:00+09:00；原站更新时间：2025-08-07T16:08:21+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### DDDDloop1.18

[原文](<https://housuu2002.hatenadiary.org/entry/20111203/1322909576>)

- 首次发现：2026-11-17；来源博客：housuu2002.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000。
- 原文发表元数据：2011-12-03T19:52:56+09:00；原站更新时间：2011-12-03T10:52:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【4世代HGSS乱数調整】-菱形色違い-気まぐれA0S04V→ID調整00000&固定･徘徊･野生乱数

[原文](<https://bicha-178.hatenadiary.jp/entry/2021/12/01/175725>)

- 首次发现：2026-11-17；来源博客：bicha-178.hatenadiary.jp。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20251231/00000000; blog-feed · https://bicha-178.hatenadiary.jp/feed; blog-archive · https://bicha-178.hatenadiary.jp/archive?page=1; blog-archive · https://bicha-178.hatenadiary.jp/archive?page=2; blog-archive · https://bicha-178.hatenadiary.jp/archive?page=3。
- 原文发表元数据：2021-12-01T17:57:25+09:00；原站更新时间：2021-12-01T08:57:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### plusletool.hatenadiary.org

[原文](<https://plusletool.hatenadiary.org/entry/20130412/p1>)

- 首次发现：2026-11-16；来源博客：plusletool.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンDPt】 コイントス乱数計算ツールのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20250916/00000000>)

- 首次发现：2026-11-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20250915/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240128/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2025-09-16T00:00:00+09:00；原站更新时间：2026-04-10T07:31:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモンDPt コイントス乱数

[原文](<https://milk4724.hatenablog.com/entry/20240128/00000000>)

- 首次发现：2026-11-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-01-28T00:00:00+09:00；原站更新时间：2026-01-27T18:25:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1・BW2】BW ID乱数のやり方(プラスルツール使用版)

[原文](<https://milk4724.hatenablog.com/entry/20220918/00000000>)

- 首次发现：2026-11-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250726/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2022-09-18T00:00:00+09:00；原站更新时间：2026-07-05T21:01:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt/HGSS】マナフィ用の性格値 再計算ツールのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20260304/00000000>)

- 首次发现：2026-11-15；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20260303/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-02-28T22:47:31+09:00；原站更新时间：2026-02-28T23:14:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### https://milk4724.hatenablog.com/entry/20250503

[原文](<https://milk4724.hatenablog.com/entry/20250503>)

- 首次发现：2026-11-14；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20250503/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】ポケモン DPt 戻りの洞窟の仕様を調査

[原文](<https://milk4724.hatenablog.com/entry/20241124/00000000>)

- 首次发现：2026-11-14；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20241128/00000000; article-reference · https://milk4724.hatenablog.com/entry/20241124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-11-24T00:00:00+09:00；原站更新时间：2024-11-24T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン HGSS】 ID0-153用 初心者向け シント遺跡乱数

[原文](<https://milk4724.hatenablog.com/entry/20240424/00000000>)

- 首次发现：2026-11-14；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260930/00000000。
- 原文发表元数据：2024-04-24T00:00:00+09:00；原站更新时间：2026-04-18T13:01:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンホーム】空白文字の仕様について

[原文](<https://milk4724.hatenablog.com/entry/20240415/00000000>)

- 首次发现：2026-11-14；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2024-04-15T00:00:00+09:00；原站更新时间：2026-08-14T09:59:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt/HGSS】性格値再計算マナフィの色乱数

[原文](<https://milk4724.hatenablog.com/entry/2021/08/23/155254>)

- 首次发现：2026-11-14；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20260303/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2021-08-23T00:00:00+09:00；原站更新时间：2026-03-02T21:43:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代/第5世代】配信ポケモン詳細情報やNN変更条件一覧

[原文](<https://milk4724.hatenablog.com/entry/20130315/1363172783>)

- 首次发现：2026-11-14；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2013-03-15T20:06:23+09:00；原站更新时间：2026-04-20T05:48:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】メロメロボディ乱数 臆病めざパ氷ヒードラン

[原文](<https://milk4724.hatenablog.com/entry/20120414/1334252876>)

- 首次发现：2026-11-14；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20120414/1334252876; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2012-04-14T02:47:56+09:00；原站更新时间：2026-09-20T20:20:59+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 隠し穴乱数調整補助プラグイン

[原文](<https://plusletool.hatenadiary.org/entry/20100918/KakushianaHojo>)

- 首次发现：2026-11-13；来源博客：plusletool.hatenadiary.org。
- 发现依据：blog-archive · https://plusletool.hatenadiary.org/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンHGSS】徘徊ポケモンの位置決定処理について

[原文](<https://milk4724.hatenablog.com/entry/20260131/00000000>)

- 首次发现：2026-11-13；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240430/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260130/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260131/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260129/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260930/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2026-01-31T00:00:00+09:00；原站更新时间：2026-09-02T18:16:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BWの孵化の初期SEED検索のときに注意していること

[原文](<https://naberian.hatenablog.com/entry/2026/08/10/123139>)

- 首次发现：2026-11-12；来源博客：naberian.hatenablog.com。
- 发现依据：blog-feed · https://naberian.hatenablog.com/feed; blog-archive · https://naberian.hatenablog.com/archive?page=1; blog-archive · https://naberian.hatenablog.com/archive?page=2; blog-archive · https://naberian.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-08-10T12:31:39+09:00；原站更新时间：2026-09-07T22:11:37+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### milk4724.hatenablog.com

[原文](<https://milk4724.hatenablog.com/entry/20130904/1378260865>)

- 首次发现：2026-11-12；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240426/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケモンSV 道具プリンター 有用アイテムの時間まとめ (それぞれの4秒猶予チャンスタイム付き)

[原文](<https://naberian.hatenablog.com/entry/2025/03/12/100249>)

- 首次发现：2026-11-11；来源博客：naberian.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### milk4724.hatenadiary.org

[原文](<https://milk4724.hatenadiary.org/entry/20260101/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンSV】道具プリンター乱数でコンペボール入手用｜ズレ調整＆タイマー＆質問テンプレ完備

[原文](<https://milk4724.hatenablog.com/entry/20260207/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000。
- 原文发表元数据：2026-02-07T00:00:00+09:00；原站更新时间：2026-01-14T07:24:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター乱数でウルトラボール(ウルボ)入手用(5連用)｜ズレ調整＆タイマー＆質問テンプレ完備

[原文](<https://milk4724.hatenablog.com/entry/20260205/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260205/00000000。
- 原文发表元数据：2026-02-05T00:00:00+09:00；原站更新时间：2026-03-11T20:49:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター乱数でサファリボール入手用｜ズレ調整＆タイマー＆質問テンプレ完備

[原文](<https://milk4724.hatenablog.com/entry/20260203/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000。
- 原文发表元数据：2026-02-03T00:00:00+09:00；原站更新时间：2026-01-14T07:23:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター乱数でマスターボール入手用(10連用)｜ズレ調整＆タイマー＆質問テンプレ完備

[原文](<https://milk4724.hatenablog.com/entry/20260202/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000。
- 原文发表元数据：2026-02-02T00:00:00+09:00；原站更新时间：2026-01-15T18:56:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター乱数でレベル上げ(けいけんアメ)｜ズレ調整＆タイマー＆質問テンプレ完備

[原文](<https://milk4724.hatenablog.com/entry/20250503/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260203/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000。
- 原文发表元数据：2025-05-03T00:00:00+09:00；原站更新时间：2026-01-14T08:34:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター乱数で金策(特性パッチ) ｜ズレ調整＆タイマー＆質問テンプレ完備

[原文](<https://milk4724.hatenablog.com/entry/20250502/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250502/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000。
- 原文发表元数据：2025-05-02T00:00:00+09:00；原站更新时间：2026-01-05T09:21:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター 乱数 (テラピース用の時間設定まとめ)

[原文](<https://milk4724.hatenablog.com/entry/20240412/00000000>)

- 首次发现：2026-11-11；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240411/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240412/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000。
- 原文发表元数据：2024-04-12T00:00:00+09:00；原站更新时间：2026-06-19T09:30:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】どうぐ(道具)プリンター乱数調整自動化（改良版）

[原文](<https://junari.hatenablog.com/entry/2024/04/15/235243>)

- 首次发现：2026-11-11；来源博客：junari.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; blog-feed · https://junari.hatenablog.com/feed; blog-archive · https://junari.hatenablog.com/archive?page=1。
- 原文发表元数据：2024-04-15T23:52:43+09:00；原站更新时间：2024-09-09T00:04:58+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＦＲＬＧの徘徊位置で初期seedが分かるとかどうとか

[原文](<https://buster-poke.hatenablog.com/entry/20130829/1377765424>)

- 首次发现：2026-11-11；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=9。
- 原文发表元数据：2013-08-29T17:37:04+09:00；原站更新时间：2013-08-29T08:37:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数講座開催しました

[原文](<https://blastoise-x.hatenablog.com/entry/2014/08/27/%E4%B9%B1%E6%95%B0%E8%AC%9B%E5%BA%A7%E9%96%8B%E5%82%AC%E3%81%AE%E3%81%8A%E7%9F%A5%E3%82%89%E3%81%9B>)

- 首次发现：2026-11-10；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20230202/00000000; article-reference · https://milk4724.hatenablog.com/entry/20241013/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260520/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20230202/00000000。
- 原文发表元数据：2014-08-27T17:54:57+09:00；原站更新时间：2014-08-27T08:54:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1 彗星の欠片泥棒物拾い乱数調整

[原文](<https://milk4724.hatenadiary.org/entry/20120825/1345888765>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=8; blog-archive · https://milk4724.hatenadiary.org/archive?page=7; article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000。
- 原文发表元数据：2012-08-25T18:59:25+09:00；原站更新时间：2012-08-25T09:59:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 初BW2乱数調整検証 ブラック2 ラティオス (SSS4なし版)

[原文](<https://milk4724.hatenadiary.org/entry/20120624/1340511787>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=8。
- 原文发表元数据：2012-06-24T13:23:07+09:00；原站更新时间：2012-06-24T04:23:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### HGSS 徘徊ポケモンなしの場合の徘徊乱数 〜ラティ兄妹〜

[原文](<https://milk4724.hatenadiary.org/entry/20111226/1324626868>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=8; article-reference · https://milk4724.hatenadiary.org/entry/20231201/00000000。
- 原文发表元数据：2011-12-26T16:54:28+09:00；原站更新时间：2011-12-26T07:54:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### プラチナ野生乱数 臆病5Vゴース 0x010b042f

[原文](<https://milk4724.hatenadiary.org/entry/20111220/1324317500>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=8。
- 原文发表元数据：2011-12-20T02:58:20+09:00；原站更新时间：2023-11-27T19:51:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS 固定乱数 図太い スイクン 0x810b042f

[原文](<https://milk4724.hatenadiary.org/entry/20111117/00000000>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=8; article-reference · https://milk4724.hatenadiary.org/entry/20111117/00000000。
- 原文发表元数据：2011-11-17T00:00:00+09:00；原站更新时间：2024-06-15T15:41:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### プラチナ 6Vメタモン〜乱数調整が初めての方〜 0x52140289

[原文](<https://milk4724.hatenadiary.org/entry/20111116/1321067888>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=8。
- 原文发表元数据：2011-11-16T12:18:08+09:00；原站更新时间：2026-03-18T08:43:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS 】リスト出力用の乱数調整ツール(web版・スマホ対応)

[原文](<https://milk4724.hatenablog.com/entry/20261108/00000000>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20111117/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260401/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260520/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20261108/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20120503/1336053880; article-reference · https://milk4724.hatenablog.com/entry/20231101/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231217/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261129/00000000。
- 原文发表元数据：2026-11-08T00:00:00+09:00；原站更新时间：2026-11-24T00:49:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt/HGSS】マナフィ用の性格値再計算ツール

[原文](<https://milk4724.hatenablog.com/entry/20260303/00000000>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20260304/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-03-03T00:00:00+09:00；原站更新时间：2026-02-28T23:38:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】【初心者向け🔰】スマホでも出来る改造ポケモンの見分け方(第4世代編)

[原文](<https://milk4724.hatenablog.com/entry/20240918/00000000>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2024-09-18T00:00:00+09:00；原站更新时间：2026-08-14T09:07:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 エンカウント乱数

[原文](<https://milk4724.hatenablog.com/entry/20230202/00000000>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/20230202/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2023-02-02T00:00:00+09:00；原站更新时间：2026-01-26T19:19:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】【金策】彗星の欠片泥棒乱数(ペラップなし)

[原文](<https://milk4724.hatenablog.com/entry/20210827/1630075570>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/20210827/1630075570; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2021-08-27T00:00:00+09:00；原站更新时间：2026-02-22T10:43:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt/HGSS】色違いマナフィの乱数調整 (蒼卵乱数)

[原文](<https://milk4724.hatenablog.com/entry/20130829/00000000>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=9; article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2013-08-29T00:00:00+09:00；原站更新时间：2026-05-08T19:17:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケトレ連鎖併用テーブル固定乱数 ひかえめ炎 LV6 キルリア♀

[原文](<https://milk4724.hatenablog.com/entry/20121114/1350611761>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=9; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2012-11-14T10:56:01+09:00；原站更新时间：2012-11-14T10:56:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】 固定乱数 図太い スイクン 0x810b042f (スマホ対応)

[原文](<https://milk4724.hatenablog.com/entry/20111117/00000000>)

- 首次发现：2026-11-09；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/20111117/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2011-11-17T00:00:00+09:00；原站更新时间：2026-11-09T09:36:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 徘徊済みボルトロスのすゝめ

[原文](<https://blastoise-x.hatenablog.com/entry/2013/02/25/004333>)

- 首次发现：2026-11-09；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240215/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240215/00000000。
- 原文发表元数据：2013-02-25T00:43:33+09:00；原站更新时间：2013-02-24T15:43:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### saka-30294.hatenablog.com

[原文](<https://saka-30294.hatenablog.com/entry/20170506/1494067996>)

- 首次发现：2026-11-08；来源博客：saka-30294.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240201/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 初期seedから日時を求める無謀な挑戦

[原文](<https://plusletool.hatenadiary.org/entry/20130427/p1>)

- 首次发现：2026-11-08；来源博客：plusletool.hatenadiary.org。
- 发现依据：blog-feed · https://plusletool.hatenadiary.org/feed; blog-archive · https://plusletool.hatenadiary.org/archive?page=1。
- 原文发表元数据：2013-04-27T00:00:01+09:00；原站更新时间：2013-04-26T15:00:01+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンHGSS】徘徊位置計算ツール(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20260130/00000000>)

- 首次发现：2026-11-08；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240202/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240430/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260130/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260131/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260129/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260930/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261101/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-01-30T00:00:00+09:00；原站更新时间：2026-10-31T06:35:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】ダイパ・プラチナ しあわせタマゴの効率的な回収方法

[原文](<https://milk4724.hatenablog.com/entry/20231221/00000000>)

- 首次发现：2026-11-08；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231221/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231220/00000000。
- 原文发表元数据：2023-12-21T00:00:00+09:00；原站更新时间：2026-09-21T22:02:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】ウツギ御三家乱数 色チコリータ

[原文](<https://milk4724.hatenablog.com/entry/20231214/00000000>)

- 首次发现：2026-11-08；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260317/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-14T00:00:00+09:00；原站更新时间：2026-02-28T13:00:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### PlusleSeedCalculator.Library.ICalculator インターフェース - Plus Le Tool

[原文](<https://plusletool.hatenadiary.org/entry/20121014/ICalculator>)

- 首次发现：2026-11-07；来源博客：plusletool.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240125/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240125/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### プラスル

[原文](<https://plusletool.hatenadiary.org/entry/20100918/PlusleSeedCalculator>)

- 首次发现：2026-11-07；来源博客：plusletool.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240125/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンBW1/BW2乱数】プラスルツールの導入方法

[原文](<https://milk4724.hatenablog.com/entry/20250620/00000000>)

- 首次发现：2026-11-07；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20211112/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260605/00000000。
- 原文发表元数据：2025-07-05T18:44:55+09:00；原站更新时间：2026-04-20T17:54:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 物拾い乱数

[原文](<https://milk4724.hatenablog.com/entry/20120825/1345888765>)

- 首次发现：2026-11-07；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240125/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### アララギチラーミィの色乱数

[原文](<https://blastoise-x.hatenablog.com/entry/2013/02/05/221904>)

- 首次发现：2026-11-07；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20211112/00000000。
- 原文发表元数据：2013-02-05T22:19:04+09:00；原站更新时间：2013-02-05T13:19:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】ポケモン BW / BW2 キー入力の調査

[原文](<https://milk4724.hatenablog.com/entry/20231215/00000000>)

- 首次发现：2026-11-06；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260302/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2023-12-15T00:00:00+09:00；原站更新时间：2025-12-08T14:33:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】ポケモン BW1・BW2 アララギチラーミィ アララギチラチーノ 色乱数

[原文](<https://milk4724.hatenablog.com/entry/20211112/00000000>)

- 首次发现：2026-11-06；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20240104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211112/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240125/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2021-11-12T00:00:00+09:00；原站更新时间：2026-03-19T22:53:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】色違い マナフィ 乱数調整 (蒼卵乱数)

[原文](<https://milk4724.hatenadiary.org/entry/20130829/1377713396>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=7; article-reference · https://milk4724.hatenadiary.org/entry/20130829/1377713396; article-reference · https://milk4724.hatenadiary.org/entry/20231229/00000000。
- 原文发表元数据：2013-08-29T00:00:00+09:00；原站更新时间：2024-01-19T20:27:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 1連鎖目で同時に２つの光る揺れ草を出す乱数調整

[原文](<https://milk4724.hatenadiary.org/entry/20130617/1371310876>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=7。
- 原文发表元数据：2013-06-17T00:41:16+09:00；原站更新时间：2013-06-16T15:41:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケトレ連鎖併用テーブル固定乱数 ひかえめ炎 LV6 キルリア♀

[原文](<https://milk4724.hatenadiary.org/entry/20121114/1350611761>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=7; article-reference · https://milk4724.hatenadiary.org/entry/2019/09/09/00000000。
- 原文发表元数据：2012-11-14T10:56:01+09:00；原站更新时间：2023-11-24T16:32:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】みつふしノココッチに進化する色違いノコッチを乱獲する方法

[原文](<https://milk4724.hatenablog.com/entry/20231219/00000000>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231218/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231219/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-19T00:00:00+09:00；原站更新时间：2026-10-31T20:36:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP】 ID0-153用 シンオウ御三家乱数※スマホ対応版

[原文](<https://milk4724.hatenablog.com/entry/20220822/00000000>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220821/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220822/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261119/00000000。
- 原文发表元数据：2022-08-22T00:00:00+09:00；原站更新时间：2026-07-13T07:00:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】ダイパ・プラチナ ID乱数調整 ID00000 SID00153 0x5B121F99 メロボID

[原文](<https://milk4724.hatenablog.com/entry/20220821/00000000>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/20220822/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2022-08-21T00:00:00+09:00；原站更新时间：2026-01-05T05:13:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSM/USUM】乱数調整環境整備まとめ

[原文](<https://milk4724.hatenablog.com/entry/20220602/00000000>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2022-06-02T00:00:00+09:00；原站更新时间：2026-08-14T13:08:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW】 徘徊済み徘徊ポケモンの乱数調整(SSS4使用版)

[原文](<https://milk4724.hatenablog.com/entry/20220531/00000000>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/20220531/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240216/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2022-05-31T00:00:00+09:00；原站更新时间：2026-04-10T17:39:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ID0-10 初期seedまとめ

[原文](<https://milk4724.hatenablog.com/entry/20220521/00000000>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/20220521/00000000。
- 原文发表元数据：2022-05-21T00:00:00+09:00；原站更新时间：2026-04-20T17:56:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 特定方法

[原文](<https://milk4724.hatenablog.com/entry/20211107/1636220447>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220531/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第5世代乱数】BW2 Timer0 安定法 色違い Lv1ギャラドス

[原文](<https://milk4724.hatenablog.com/entry/2021/10/11/035019>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2021-10-11T00:00:00+09:00；原站更新时间：2021-10-11T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### https://milk4724.hatenablog.com/entry/20130920/1379613201

[原文](<https://milk4724.hatenablog.com/entry/20130920/1379613201>)

- 首次发现：2026-11-04；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/10/11/035019。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RS孵化乱数 進捗

[原文](<https://wasou3721.hatenablog.com/entry/2015/05/03/211702>)

- 首次发现：2026-11-03；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=7。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RS孵化乱数メモ

[原文](<https://wasou3721.hatenablog.com/entry/2015/04/20/215415>)

- 首次发现：2026-11-03；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=7。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### iPhoneアプリ・PPRNGを利用したID調整

[原文](<https://wasou3721.hatenablog.com/entry/2015/03/20/212453>)

- 首次发现：2026-11-03；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=7。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第3世代乱数】RSE乱数調整用リスト出力ツール(簡易版・スマホ対応・web版)

[原文](<https://milk4724.hatenablog.com/entry/20261201/00000000>)

- 首次发现：2026-11-03；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20261201/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-12-01T00:00:00+09:00；原站更新时间：2026-11-03T10:08:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

### http://d.hatena.ne.jp/buster_poke/20131224

[原文](<https://d.hatena.ne.jp/buster_poke/20131224>)

- 首次发现：2026-11-03；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20140106/1389005637; article-reference · https://buster-poke.hatenablog.com/entry/20020201/1368100107。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### http://d.hatena.ne.jp/buster_poke/20130810

[原文](<https://d.hatena.ne.jp/buster_poke/20130810>)

- 首次发现：2026-11-03；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20131224/1387809226。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＦＲＬＧ乱数 ドイツ産 色ダイボ徘徊スイクン

[原文](<https://buster-poke.hatenablog.com/entry/20140106/1389005637>)

- 首次发现：2026-11-03；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=7。
- 原文发表元数据：2014-01-06T19:53:57+09:00；原站更新时间：2014-01-06T10:53:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 ドイツ産 色マスボ徘徊ラティアス

[原文](<https://buster-poke.hatenablog.com/entry/20131224/1387809226>)

- 首次发现：2026-11-03；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=7。
- 原文发表元数据：2013-12-24T23:33:46+09:00；原站更新时间：2013-12-24T14:33:46+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 初心者が対戦用個体調達のための乱数調整するときの心構え

[原文](<https://bo-man.hatenablog.com/entry/2020/08/21/014212>)

- 首次发现：2026-11-03；来源博客：bo-man.hatenablog.com。
- 发现依据：blog-archive · https://bo-man.hatenablog.com/archive?page=5。
- 原文发表元数据：2020-08-21T01:42:12+09:00；原站更新时间：2020-08-20T16:42:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### method4の妹です(これからRS/FRLG野生乱数をやる奴らへ)

[原文](<https://bo-man.hatenablog.com/entry/2020/08/19/174722>)

- 首次发现：2026-11-03；来源博客：bo-man.hatenablog.com。
- 发现依据：blog-archive · https://bo-man.hatenablog.com/archive?page=5。
- 原文发表元数据：2020-08-19T17:47:22+09:00；原站更新时间：2020-08-19T08:47:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS 陽気 5V ドーブル(マイペース)

[原文](<https://milk4724.hatenablog.com/entry/20240203/00000000>)

- 首次发现：2026-11-02；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/10/16/124010; article-reference · https://milk4724.hatenablog.com/entry/20240202/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-02-03T00:00:00+09:00；原站更新时间：2024-02-03T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】陽気 5V ドーブル(テクニシャン)の野生乱数

[原文](<https://milk4724.hatenablog.com/entry/20240202/00000000>)

- 首次发现：2026-11-02；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/10/16/124010; article-reference · https://milk4724.hatenablog.com/entry/20240203/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-02-02T00:00:00+09:00；原站更新时间：2026-10-25T09:59:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】seedparamsearchを利用したパラメータ特定方法 (3DS用)

[原文](<https://milk4724.hatenablog.com/entry/20240104/00000000>)

- 首次发现：2026-11-02；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20211108/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240106/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240105/00000000。
- 原文发表元数据：2024-01-04T00:00:00+09:00；原站更新时间：2026-07-05T17:52:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### PID孵化乱数検証

[原文](<https://milk4724.hatenablog.com/entry/20220501/1651390812>)

- 首次发现：2026-11-02；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220505/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンBW1】seedparamsearchを利用したパラメータ特定方法 (初代DS DSlite用)

[原文](<https://milk4724.hatenablog.com/entry/20211107/00000000>)

- 首次发现：2026-11-02；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20211108/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240106/00000000; article-reference · https://milk4724.hatenablog.com/entry/20210827/1630075570; article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260602/00000000。
- 原文发表元数据：2021-11-07T00:00:00+09:00；原站更新时间：2026-07-05T17:51:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS 】シンクロ要員を簡単に集める方法

[原文](<https://milk4724.hatenablog.com/entry/20111206/00000000>)

- 首次发现：2026-11-02；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/10/16/124010; article-reference · https://milk4724.hatenablog.com/entry/20111206/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231216/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220602/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240101/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240118/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240203/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/20111117/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240405/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240406/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240407/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240408/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240416/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240417/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240418/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240419/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240420/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240421/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240422/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240423/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240426/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2011-12-06T00:00:00+09:00；原站更新时间：2011-12-06T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】ウツギ博士電話応答パターン確認ツール(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20260325/00000000>)

- 首次发现：2026-11-01；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20111226/1324626868; article-reference · https://milk4724.hatenablog.com/entry/20240202/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260325/00000000。
- 原文发表元数据：2026-03-25T00:00:00+09:00；原站更新时间：2026-04-17T20:05:29+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン】各世代の捕獲要員の紹介

[原文](<https://milk4724.hatenablog.com/entry/2021/10/16/124010>)

- 首次发现：2026-11-01；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20211025/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/10/16/124010; article-reference · https://milk4724.hatenablog.com/entry/20220514/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2021-10-16T00:00:00+09:00；原站更新时间：2026-02-27T17:56:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ohirugohan.hatenablog.com

[原文](<https://ohirugohan.hatenablog.com/entry/2018/11/15/002400>)

- 首次发现：2026-10-31；来源博客：ohirugohan.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231206/000000; blog-feed · https://ohirugohan.hatenablog.com/feed; blog-archive · https://ohirugohan.hatenablog.com/archive?page=1; blog-archive · https://ohirugohan.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260325/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【FE聖魔、烈火】乱数調整時の消費の覚書き

[原文](<https://notwogetstwo.hatenablog.com/entry/2021/03/06/224534>)

- 首次发现：2026-10-31；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 原标题待核实（正文引用线索）

[原文](<https://namofure.hatenablog.com/entry/2025/12/02/233704>)

- 首次发现：2026-10-31；来源博客：namofure.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/08/21/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251231/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第7世代乱数】USUM 固定乱数 デンジュモク

[原文](<https://milk4724.hatenadiary.org/entry/20220514/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20220514/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2022-05-14T00:00:00+09:00；原站更新时间：2025-08-10T22:40:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第6世代乱数】【第7世代乱数】3DSRNGtool の 使い方 (エラー対処方法)

[原文](<https://milk4724.hatenadiary.org/entry/20220510/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20211025/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220510/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220514/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2022-05-10T00:00:00+09:00；原站更新时间：2023-11-16T15:51:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】PID孵化乱数実践

[原文](<https://milk4724.hatenadiary.org/entry/20220505/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/13/022746; article-reference · https://milk4724.hatenadiary.org/entry/20220505/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2022-05-05T00:00:00+09:00；原站更新时间：2022-05-01T08:55:51+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】USUM(ウルトラサンムーン) 固定乱数 ポニ島 色違いタイプ:ヌル

[原文](<https://milk4724.hatenadiary.org/entry/20220501/000000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/20220501/000000000; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2022-05-01T00:00:00+09:00；原站更新时间：2026-01-03T16:47:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】PID孵化乱数検証

[原文](<https://milk4724.hatenadiary.org/entry/20220501/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/20220501/00000000。
- 原文发表元数据：2022-05-01T00:00:00+09:00；原站更新时间：2022-05-01T07:40:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】ポケモン USUM ベベノムの乱数調整の手引書

[原文](<https://milk4724.hatenadiary.org/entry/20220422/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2022-04-22T00:00:00+09:00；原站更新时间：2025-08-21T00:49:51+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】SM USUM 孵化乱数SM TSV孵化③

[原文](<https://milk4724.hatenadiary.org/entry/2021/10/23/160853>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/13/022746; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/23/160853; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2021-10-23T00:00:00+09:00；原站更新时间：2023-08-13T10:39:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】SM USUM 孵化乱数SM TSV孵化②

[原文](<https://milk4724.hatenadiary.org/entry/2021/10/14/131539>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/13/022746; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/23/160853; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケモンSM USUM(サンムーン・ウルトラサンムーン) 孵化乱数 TSV孵化①

[原文](<https://milk4724.hatenadiary.org/entry/2021/10/13/022746>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/13/022746; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/23/160853; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000。
- 原文发表元数据：2021-10-13T00:00:00+09:00；原站更新时间：2026-03-18T08:42:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 Timer0 安定法 色違い Lv1ギャラドス

[原文](<https://milk4724.hatenadiary.org/entry/2021/10/11/035019>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/20220909/00000000。
- 原文发表元数据：2021-10-11T00:00:00+09:00；原站更新时间：2024-09-03T21:03:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW Timer0の値の片寄り及び安定化可能であるかについて

[原文](<https://milk4724.hatenadiary.org/entry/2021/09/18/172506>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6。
- 原文发表元数据：2021-09-18T00:00:00+09:00；原站更新时间：2024-05-29T23:36:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1 応用孵化乱数(SSS4使用版)

[原文](<https://milk4724.hatenadiary.org/entry/2021/09/07/214034>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第7世代乱数】サンムーン ウルトラサンムーン (SM USUM) ID調整

[原文](<https://milk4724.hatenadiary.org/entry/2021/08/21/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231229/00000000。
- 原文发表元数据：2021-08-21T00:00:00+09:00；原站更新时间：2026-01-03T16:42:53+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】テーブル固定ポケトレ併用メロボ乱数 せっかち6Vエレブー

[原文](<https://milk4724.hatenadiary.org/entry/2019/09/09/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=6。
- 原文发表元数据：2019-09-09T00:00:00+09:00；原站更新时间：2019-09-09T00:24:38+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】みつふし色違いノココッチの乱数調整

[原文](<https://milk4724.hatenablog.com/entry/20231218/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20231219/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240711/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-18T00:00:00+09:00；原站更新时间：2026-08-14T13:03:49+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS 固定乱数 いじっぱり ホウオウ 0xc0e02c2

[原文](<https://milk4724.hatenablog.com/entry/20231216/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20231216/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-16T00:00:00+09:00；原站更新时间：2023-12-16T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】ようき5Vエンテイの徘徊乱数 (0x9809068e)※スマホ対応版

[原文](<https://milk4724.hatenablog.com/entry/20231209/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20231209/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-09T00:00:00+09:00；原站更新时间：2026-04-19T22:43:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS徘徊乱数 いじっぱり エンテイ 0xd30a0c5c

[原文](<https://milk4724.hatenablog.com/entry/20231208/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20231208/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-08T00:00:00+09:00；原站更新时间：2023-12-08T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】 徘徊乱数 臆病 めざパ氷 ライコウ

[原文](<https://milk4724.hatenablog.com/entry/20231207/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20231207/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-07T00:00:00+09:00；原站更新时间：2026-09-21T23:58:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】 ポケモン 乱数調整初心者向けの PHS 導入方法

[原文](<https://milk4724.hatenablog.com/entry/20231206/000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260320/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-06T00:00:00+09:00；原站更新时间：2026-10-25T15:19:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数調整】3DSRNGTool 導入方法

[原文](<https://milk4724.hatenablog.com/entry/20231204/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20211025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220510/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2023-12-04T00:00:00+09:00；原站更新时间：2026-04-26T18:50:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】徘徊乱数 臆病めざパ炎 ラティオス ラティアス 0x561501fa ※スマホ対応版

[原文](<https://milk4724.hatenablog.com/entry/20231202/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20231202/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-02T00:00:00+09:00；原站更新时间：2026-04-18T15:38:59+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】臆病5Vラティオス・ラティアスの徘徊乱数(0x010b042f)※スマホ対応版

[原文](<https://milk4724.hatenablog.com/entry/20231201/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20231201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20111226/1324626868; article-reference · https://milk4724.hatenablog.com/entry/20240430/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260401/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260930/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-01T00:00:00+09:00；原站更新时间：2026-03-26T09:07:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 某タレントが貰った改造個体っぽいサンダーを乱数調整で再現する方法

[原文](<https://milk4724.hatenablog.com/entry/20231119/1700401400>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2023-11-19T00:00:00+09:00；原站更新时间：2025-12-04T20:49:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンUSUM(ウルトラサンムーン)】色違いさとピカ乱数の備忘録

[原文](<https://milk4724.hatenablog.com/entry/20220603/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2022-06-03T00:00:00+09:00；原站更新时间：2026-08-14T13:05:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】USUM(ウルトラサンムーン) 固定乱数 デンジュモク

[原文](<https://milk4724.hatenablog.com/entry/20220514/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220514/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/20240220/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2022-05-14T00:00:00+09:00；原站更新时间：2026-08-14T13:05:38+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンサンムーン/ウルトラサンムーン】3DSRNGtool のFAQ (エラー対処方法)

[原文](<https://milk4724.hatenablog.com/entry/20220510/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220510/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2022-05-10T00:00:00+09:00；原站更新时间：2026-05-17T15:33:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】PID孵化乱数実践

[原文](<https://milk4724.hatenablog.com/entry/20220505/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/10/13/022746; article-reference · https://milk4724.hatenablog.com/entry/20220505/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2022-05-05T00:00:00+09:00；原站更新时间：2022-05-05T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】USUM(ウルトラサンムーン) 固定乱数 ポニ島 色違いタイプ:ヌル

[原文](<https://milk4724.hatenablog.com/entry/20220501/000000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220501/000000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/20240220/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2022-05-01T00:00:00+09:00；原站更新时间：2026-08-14T11:49:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンサンムーン/ウルトラサンムーン】SM・USUM TSV TRV 特定方法

[原文](<https://milk4724.hatenablog.com/entry/20211113/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/08/21/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220422/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240220/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2021-11-13T00:00:00+09:00；原站更新时间：2026-08-24T12:31:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンサンムーン/ウルトラサンムーン】SM・USUM 固定シンボルの乱数調整方法

[原文](<https://milk4724.hatenablog.com/entry/20211025/00000000>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/2021/08/21/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220422/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220514/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251101/00000000。
- 原文发表元数据：2021-10-25T00:00:00+09:00；原站更新时间：2026-08-14T13:03:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】SM USUM 孵化乱数SM TSV孵化③

[原文](<https://milk4724.hatenablog.com/entry/2021/10/23/160853>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/10/13/022746; article-reference · https://milk4724.hatenablog.com/entry/2021/10/14/131539; article-reference · https://milk4724.hatenablog.com/entry/2021/10/23/160853; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2021-10-23T00:00:00+09:00；原站更新时间：2021-10-23T00:00:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】SM USUM 孵化乱数SM TSV孵化②

[原文](<https://milk4724.hatenablog.com/entry/2021/10/14/131539>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/10/13/022746; article-reference · https://milk4724.hatenablog.com/entry/2021/10/14/131539; article-reference · https://milk4724.hatenablog.com/entry/2021/10/23/160853; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000。
- 原文发表元数据：2021-10-14T00:00:00+09:00；原站更新时间：2021-10-14T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】SM USUM 孵化乱数SM TSV孵化①

[原文](<https://milk4724.hatenablog.com/entry/2021/10/13/022746>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/10/13/022746; article-reference · https://milk4724.hatenablog.com/entry/2021/10/14/131539; article-reference · https://milk4724.hatenablog.com/entry/2021/10/23/160853; article-reference · https://milk4724.hatenablog.com/entry/20220326/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2021-10-13T00:00:00+09:00；原站更新时间：2026-08-14T13:06:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】徘徊ポケモンなしでの徘徊乱数調整方法

[原文](<https://milk4724.hatenablog.com/entry/20111226/1324626868>)

- 首次发现：2026-10-31；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231202/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231209/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=9; article-reference · https://milk4724.hatenablog.com/entry/20240429/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240430/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2011-12-26T16:54:28+09:00；原站更新时间：2026-04-24T14:57:30+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【Switch版FRLG】初期SEEDリスト

[原文](<https://tsukkakari.hatenadiary.org/entry/2026/09/23/003516>)

- 首次发现：2026-10-30；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=2; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=3; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=4。
- 原文发表元数据：2026-09-23T00:35:16+09:00；原站更新时间：2026-09-24T22:25:09+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【Switch版FRLG】裏IDをぶち当てたい

[原文](<https://tsukkakari.hatenadiary.org/entry/2026/03/15/021934>)

- 首次发现：2026-10-30；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=2; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=3; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=4。
- 原文发表元数据：2026-03-15T02:19:34+09:00；原站更新时间：2026-03-15T17:00:51+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【３世代】スペインROMでID調整したり色々する【ESP FR20、LG20、Em】

[原文](<https://tsukkakari.hatenadiary.org/entry/2024/11/04/173853>)

- 首次发现：2026-10-30；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1。
- 原文发表元数据：2024-11-04T17:38:53+09:00；原站更新时间：2024-11-05T00:32:40+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### FRの初期SEEDを許さない

[原文](<https://tsukkakari.hatenadiary.org/entry/20140707/1404728799>)

- 首次发现：2026-10-30；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1。
- 原文发表元数据：2014-07-07T19:26:39+09:00；原站更新时间：2014-07-07T10:26:39+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### FRの初期SEEDを許さない

[原文](<https://tsukkakari.hatenadiary.org/entry/20140707/1355399948>)

- 首次发现：2026-10-30；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1。
- 原文发表元数据：2014-07-07T20:59:08+09:00；原站更新时间：2014-07-07T11:59:08+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### FRの初期SEEDのあれ

[原文](<https://tsukkakari.hatenadiary.org/entry/20130828/1377701762>)

- 首次发现：2026-10-30；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1。
- 原文发表元数据：2013-08-28T23:56:02+09:00；原站更新时间：2013-08-28T14:56:02+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### Timer0とかその他いろんなこと

[原文](<https://tsukkakari.hatenadiary.org/entry/20130505/1367752813>)

- 首次发现：2026-10-30；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1。
- 原文发表元数据：2013-05-05T20:20:13+09:00；原站更新时间：2013-05-05T11:20:13+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### milk4724.hatenadiary.org

[原文](<https://milk4724.hatenadiary.org/entry/20240409/00000000>)

- 首次发现：2026-10-30；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; article-reference · https://junari.hatenablog.com/entry/2024/04/15/235243; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240411/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240412/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】HGSS みつふしノココッチに進化する色違いノコッチを乱獲する方法

[原文](<https://milk4724.hatenadiary.org/entry/20231219/00000000>)

- 首次发现：2026-10-30；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231218/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231219/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000。
- 原文发表元数据：2023-12-19T00:00:00+09:00；原站更新时间：2024-04-02T02:25:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】SM USUM 固定乱数

[原文](<https://milk4724.hatenadiary.org/entry/20211025/00000000>)

- 首次发现：2026-10-30；来源博客：milk4724.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; blog-archive · https://milk4724.hatenadiary.org/archive?page=6; article-reference · https://milk4724.hatenadiary.org/entry/20220422/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220514/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231204/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000。
- 原文发表元数据：2021-10-25T00:00:00+09:00；原站更新时间：2025-08-02T16:35:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】5genSearch用の補足資料

[原文](<https://milk4724.hatenablog.com/entry/20231231/00000000>)

- 首次发现：2026-10-30；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231230/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2023-12-31T00:00:00+09:00；原站更新时间：2023-12-31T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1/BW2】5genSearch 導入方法

[原文](<https://milk4724.hatenablog.com/entry/20231205/00000000>)

- 首次发现：2026-10-30；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231230/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231231/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240710/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231211/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250726/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240217/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240218/00000000。
- 原文发表元数据：2023-12-05T00:00:00+09:00；原站更新时间：2026-01-12T07:41:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンサンムーン/ウルトラサンムーン】SM/USUM ID乱数調整

[原文](<https://milk4724.hatenablog.com/entry/2021/08/21/00000000>)

- 首次发现：2026-10-30；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231229/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/21/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231204/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220602/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=9; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2021-08-21T00:00:00+09:00；原站更新时间：2026-08-14T13:03:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### milk4724.hatenablog.com

[原文](<https://milk4724.hatenablog.com/entry/20130829/1377713396>)

- 首次发现：2026-10-30；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231229/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＸＤ乱数 ｎ固定法(仮) 検証

[原文](<https://buster-poke.hatenablog.com/entry/20140314/1394809671>)

- 首次发现：2026-10-30；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=6。
- 原文发表元数据：2014-03-14T00:07:51+09:00；原站更新时间：2014-03-13T15:07:51+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### RS 色孵化乱数 陽気5v

[原文](<https://wasou3721.hatenablog.com/entry/2015/09/21/213836>)

- 首次发现：2026-10-29；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RS孵化乱数 意地っ張り色6v

[原文](<https://wasou3721.hatenablog.com/entry/2015/09/20/075948>)

- 首次发现：2026-10-29；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RS孵化乱数詰んだというのは嘘です

[原文](<https://wasou3721.hatenablog.com/entry/2015/06/06/121037>)

- 首次发现：2026-10-29；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RS孵化乱数 詰みました

[原文](<https://wasou3721.hatenablog.com/entry/2015/06/06/004558>)

- 首次发现：2026-10-29；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 今まで挑戦した乱数調整

[原文](<https://wasou3721.hatenablog.com/entry/2015/06/01/193324>)

- 首次发现：2026-10-29；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RS乱数 ID調整せいこー

[原文](<https://wasou3721.hatenablog.com/entry/2015/05/23/153042>)

- 首次发现：2026-10-29；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RS孵化乱数 進捗その2

[原文](<https://wasou3721.hatenablog.com/entry/2015/05/17/212301>)

- 首次发现：2026-10-29；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=6。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### tsukkakari.hatenadiary.org

[原文](<https://tsukkakari.hatenadiary.org/entry/2024/12/16/173758>)

- 首次发现：2026-10-29；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231008/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260530/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260605/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### tsukkakari.hatenadiary.org

[原文](<https://tsukkakari.hatenadiary.org/entry/2024/12/16/173741>)

- 首次发现：2026-10-29；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231008/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260605/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### tsukkakari.hatenadiary.org

[原文](<https://tsukkakari.hatenadiary.org/entry/2024/11/23/171719>)

- 首次发现：2026-10-29；来源博客：tsukkakari.hatenadiary.org。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220909/00000000; blog-feed · https://tsukkakari.hatenadiary.org/feed; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=1; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=2; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=3; blog-archive · https://tsukkakari.hatenadiary.org/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモン乱数勢向け】サクラエディタの導入方法と活用事例

[原文](<https://milk4724.hatenablog.com/entry/20260210/00000000>)

- 首次发现：2026-10-29；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220909/00000000; article-reference · https://milk4724.hatenablog.com/entry/20210827/1630075570; article-reference · https://milk4724.hatenablog.com/entry/20260210/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260530/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260602/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260605/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-01-10T00:00:00+09:00；原站更新时间：2026-02-08T01:34:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン PT(プラチナ) ポケトレ併用メロボ乱数 陽気ドーブル

[原文](<https://milk4724.hatenablog.com/entry/20231222/00000000>)

- 首次发现：2026-10-29；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231225/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231222/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/10/16/124010; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2023-12-22T00:00:00+09:00；原站更新时间：2025-12-02T11:08:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1 水泡乱数ヒトデマン

[原文](<https://milk4724.hatenablog.com/entry/20130705/1372954004>)

- 首次发现：2026-10-29；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20231008/00000000。
- 原文发表元数据：2013-07-05T01:06:44+09:00；原站更新时间：2026-01-26T19:21:17+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ペラップの鳴き声からseedを特定するツールを作った - oupoの日記

[原文](<https://oupo.hatenadiary.com/entry/20171208/1512658868>)

- 首次发现：2026-10-27；来源博客：oupo.hatenadiary.com。
- 发现依据：article-reference · https://oupo.hatenadiary.com/entry/2020/09/04/145245。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモソ】ポケモンBWは色、5~6V乱獲に向いたソフトである(※要乱数調整)

[原文](<https://notwogetstwo.hatenablog.com/entry/2021/10/13/070000>)

- 首次发现：2026-10-27；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=5。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### namofure.hatenablog.com

[原文](<https://namofure.hatenablog.com/entry/2025/05/29/214716>)

- 首次发现：2026-10-27；来源博客：namofure.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20250619/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】HGSS徘徊乱数 ようき エンテイ 0x9809068e

[原文](<https://milk4724.hatenadiary.org/entry/20231209/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20231209/00000000。
- 原文发表元数据：2023-12-09T00:00:00+09:00；原站更新时间：2024-01-20T11:01:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS徘徊乱数 いじっぱり エンテイ 0xd30a0c5c

[原文](<https://milk4724.hatenadiary.org/entry/20231208/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20231208/00000000。
- 原文发表元数据：2023-12-08T00:00:00+09:00；原站更新时间：2024-01-20T11:02:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】 HGSS 徘徊乱数 臆病 めざパ氷 ライコウ 0xa21504f7

[原文](<https://milk4724.hatenadiary.org/entry/20231207/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20231207/00000000。
- 原文发表元数据：2023-12-07T00:00:00+09:00；原站更新时间：2025-03-10T20:41:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数調整】3DSRNGTool 導入方法(エラー対策)

[原文](<https://milk4724.hatenadiary.org/entry/20231204/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5。
- 原文发表元数据：2023-12-04T00:00:00+09:00；原站更新时间：2025-07-27T11:24:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS徘徊乱数 臆病めざパ炎 ラティオス ラティアス 0x561501fa

[原文](<https://milk4724.hatenadiary.org/entry/20231202/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20231202/00000000。
- 原文发表元数据：2023-12-02T00:00:00+09:00；原站更新时间：2024-04-06T22:22:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS徘徊乱数 臆病5vラティオス ラティアス 0x010b042f

[原文](<https://milk4724.hatenadiary.org/entry/20231201/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20231201/00000000。
- 原文发表元数据：2023-12-01T00:00:00+09:00；原站更新时间：2024-01-20T11:16:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 某タレントが貰った改造個体っぽいサンダーを乱数調整で再現する方法

[原文](<https://milk4724.hatenadiary.org/entry/20231119/1700401400>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5。
- 原文发表元数据：2023-11-19T00:00:00+09:00；原站更新时间：2026-11-08T10:16:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 固定乱数調整の補助資料

[原文](<https://milk4724.hatenadiary.org/entry/20231008/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20231008/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240107/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240108/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000。
- 原文发表元数据：2023-10-08T00:00:00+09:00；原站更新时间：2023-10-08T22:32:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】海外BW2 韓国W2 Timer0安定法調査

[原文](<https://milk4724.hatenadiary.org/entry/20220922/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5。
- 原文发表元数据：2022-09-22T00:00:00+09:00；原站更新时间：2022-09-21T11:59:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 Timer0安定法併用ライブキャスター乱数

[原文](<https://milk4724.hatenadiary.org/entry/20220909/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20220909/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240108/00000000。
- 原文发表元数据：2022-09-09T00:00:00+09:00；原站更新时间：2026-01-03T16:45:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第7世代乱数】乱数調整環境整備まとめ

[原文](<https://milk4724.hatenadiary.org/entry/20220602/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5。
- 原文发表元数据：2022-06-02T00:00:00+09:00；原站更新时间：2023-11-08T09:54:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW 徘徊済み徘徊ポケモンの乱数調整(SSS4使用版)

[原文](<https://milk4724.hatenadiary.org/entry/20220531/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220531/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240215/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240216/00000000。
- 原文发表元数据：2022-05-31T00:00:00+09:00；原站更新时间：2025-08-17T12:41:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ID0-10 初期seedまとめ

[原文](<https://milk4724.hatenadiary.org/entry/20220521/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=5; article-reference · https://milk4724.hatenadiary.org/entry/20220521/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240502/00000000。
- 原文发表元数据：2022-05-21T00:00:00+09:00；原站更新时间：2024-05-25T11:15:37+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数調整】ポケモンDPt/HGSS PHSの使い方・各項目の詳細説明

[原文](<https://milk4724.hatenablog.com/entry/202601025/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; article-reference · https://milk4724.hatenablog.com/entry/20231206/000000; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2026-10-25T00:00:00+09:00；原站更新时间：2026-11-01T16:48:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモンDPt・HGSS メロメロボディ乱数用 色違い性格値フィルタリスト

[原文](<https://milk4724.hatenablog.com/entry/20251130/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501122/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251227/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2025-11-30T00:00:00+09:00；原站更新时间：2026-02-24T16:06:51+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンダイパ・プラチナ】DPt コイントス乱数計算ツール

[原文](<https://milk4724.hatenablog.com/entry/20250915/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20121013/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240126/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240128/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250916/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251231/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261129/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2025-09-15T00:00:00+09:00；原站更新时间：2026-09-16T17:25:32+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン DPt/HGSS】 時間設定に関する解説

[原文](<https://milk4724.hatenablog.com/entry/20250616/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250616/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260320/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260520/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251206/00000000。
- 原文发表元数据：2025-06-16T00:00:00+09:00；原站更新时间：2025-12-25T11:47:59+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt HGSS】初心者向けのメロメロボディの仕様について

[原文](<https://milk4724.hatenablog.com/entry/202501122/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501122/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251130/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/20251101/00000000。
- 原文发表元数据：2025-11-22T00:00:00+09:00；原站更新时间：2026-10-05T00:55:37+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS 固定乱数 いじっぱり 5V グラードン 0xd30a0c5c

[原文](<https://milk4724.hatenablog.com/entry/20240118/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20240118/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-01-18T00:00:00+09:00；原站更新时间：2024-01-18T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンPt】徘徊乱数 おくびょう めざパ氷 ファイヤー・フリーザー・サンダー

[原文](<https://milk4724.hatenablog.com/entry/20240117/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20240117/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-01-17T00:00:00+09:00；原站更新时间：2026-09-21T23:28:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt 】徘徊乱数 ひかえめ めざパ炎 クレセリア

[原文](<https://milk4724.hatenablog.com/entry/20240116/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20240116/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-01-16T00:00:00+09:00；原站更新时间：2026-09-21T22:33:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 臆病5V 0x010B042F

[原文](<https://milk4724.hatenablog.com/entry/20240113/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-01-13T00:00:00+09:00；原站更新时间：2026-10-21T21:41:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン BW2 ライブキャスターを使用した固定乱数(5genSearch使用版)

[原文](<https://milk4724.hatenablog.com/entry/20240108/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20220909/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231008/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231205/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240108/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2024-01-08T00:00:00+09:00；原站更新时间：2026-07-12T08:07:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】ポケモン BW2 固定乱数(SSS4使用・3DS用)

[原文](<https://milk4724.hatenablog.com/entry/20240107/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20231008/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-01-07T00:00:00+09:00；原站更新时间：2026-03-02T17:16:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP(ダイパ)】ひかえめ 6Vメタモンの乱数調整 (3DS用)

[原文](<https://milk4724.hatenablog.com/entry/20240103/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20240102/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240103/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20121014/1350148513; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2024-01-03T00:00:00+09:00；原站更新时间：2026-09-22T22:39:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP】ひかえめ 6Vメタモン

[原文](<https://milk4724.hatenablog.com/entry/20240102/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20121013/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240102/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240103/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-01-02T00:00:00+09:00；原站更新时间：2026-09-21T21:57:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS 野生乱数 個体値オール0メタモン

[原文](<https://milk4724.hatenablog.com/entry/20240101/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20240101/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2024-01-01T00:00:00+09:00；原站更新时间：2024-01-01T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】6Vメタモンの乱数調整(5genSearch使用①)

[原文](<https://milk4724.hatenablog.com/entry/20231230/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20231205/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220602/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231231/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240710/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240711/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2023-12-30T00:00:00+09:00；原站更新时间：2026-09-01T20:02:51+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【乱数調整】色違いマナフィに中国語名をつける

[原文](<https://milk4724.hatenablog.com/entry/20231229/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2023-12-29T00:00:00+09:00；原站更新时间：2025-10-15T21:52:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP】ダイパ 野生乱数 ひかえめめざパ炎 ポリゴン

[原文](<https://milk4724.hatenablog.com/entry/20231228/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20231228/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2023-12-28T00:00:00+09:00；原站更新时间：2026-09-21T22:01:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン 日ズレ(日付ズレ)の説明と乱数調整で対策する話

[原文](<https://milk4724.hatenablog.com/entry/20231227/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2023-12-27T00:00:00+09:00；原站更新时间：2025-09-17T21:36:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】 DPT 固定シンボル乱数 ひかえめ炎ロトム

[原文](<https://milk4724.hatenablog.com/entry/20231226/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20231226/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2023-12-26T00:00:00+09:00；原站更新时间：2026-09-20T20:17:19+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】PT テーブル固定ポケトレ併用メロボ連鎖乱数 陽気ドーブル

[原文](<https://milk4724.hatenablog.com/entry/20231225/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=6; article-reference · https://milk4724.hatenablog.com/entry/20231225/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231222/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7。
- 原文发表元数据：2023-12-25T00:00:00+09:00；原站更新时间：2026-09-23T14:27:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン 4genSearch の導入方法

[原文](<https://milk4724.hatenablog.com/entry/20231203/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240424/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250616/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261119/00000000。
- 原文发表元数据：2023-12-03T00:00:00+09:00；原站更新时间：2026-09-25T18:44:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 色違いとIDの関連について

[原文](<https://milk4724.hatenablog.com/entry/20220326/00000000>)

- 首次发现：2026-10-27；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231202/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220326/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501122/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250913/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2022-03-26T00:00:00+09:00；原站更新时间：2026-05-03T11:50:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数調整汎用ツール

[原文](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/xxsakixx.com/archives/53673681.html%E2%80%9D>)

- 首次发现：2026-10-27；来源博客：miga0547.hatenablog.com。
- 发现依据：article-reference · https://miga0547.hatenablog.com/entry/2023/12/14/060843。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ChatotTool

[原文](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/www.dropbox.com/sh/tndvd3sweuj19qv/AABKs_D9l7d7yv9iPGOm_DENa?dl=0%E2%80%9D>)

- 首次发现：2026-10-27；来源博客：miga0547.hatenablog.com。
- 发现依据：article-reference · https://miga0547.hatenablog.com/entry/2023/12/14/060843。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 4genSearch

[原文](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/www.dropbox.com/sh/1rm0e3h2y191b6u/AACTUA1OKosHK_O1NeZ3VHsva?dl=0%E2%80%9D>)

- 首次发现：2026-10-27；来源博客：miga0547.hatenablog.com。
- 发现依据：article-reference · https://miga0547.hatenablog.com/entry/2023/12/14/060843。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ハンター

[原文](<https://miga0547.hatenablog.com/entry/2023/12/14/%E2%80%9Dhttps:/hunter0245.hatenablog.com/archive%E2%80%9D>)

- 首次发现：2026-10-27；来源博客：miga0547.hatenablog.com。
- 发现依据：article-reference · https://miga0547.hatenablog.com/entry/2023/12/14/060843。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### DDJC

[原文](<https://mahodoriproject.hatenablog.com/entry/___________________________________>)

- 首次发现：2026-10-27；来源博客：mahodoriproject.hatenablog.com。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/Jirachi; article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_RNG。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### RNG_Game攻略ツールを作ろう

[原文](<https://mahodoriproject.hatenablog.com/entry/15>)

- 首次发现：2026-10-27；来源博客：mahodoriproject.hatenablog.com。
- 发现依据：blog-feed · https://mahodoriproject.hatenablog.com/feed; blog-archive · https://mahodoriproject.hatenablog.com/archive?page=1。
- 原文发表元数据：2020-12-07T00:04:01+09:00；原站更新时间：2020-12-06T15:04:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### XDサイドン/ファイヤー乱数調整のメモ

[原文](<https://mahodoriproject.hatenablog.com/entry/-NobodyDoesItAnyway>)

- 首次发现：2026-10-27；来源博客：mahodoriproject.hatenablog.com。
- 发现依据：blog-feed · https://mahodoriproject.hatenablog.com/feed; blog-archive · https://mahodoriproject.hatenablog.com/archive?page=1。
- 原文发表元数据：2020-10-15T11:10:10+09:00；原站更新时间：2020-10-15T02:10:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Cギア使わないタマゴの乱数調整

[原文](<https://eunopia.hatenadiary.org/entry/20101010>)

- 首次发现：2026-10-27；来源博客：eunopia.hatenadiary.org。
- 发现依据：blog-feed · https://eunopia.hatenadiary.org/feed; blog-archive · https://eunopia.hatenadiary.org/archive?page=1。
- 原文发表元数据：2010-10-10T00:00:00+09:00；原站更新时间：2010-10-09T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＨＧＳＳ

[原文](<https://eunopia.hatenadiary.org/entry/20090912>)

- 首次发现：2026-10-27；来源博客：eunopia.hatenadiary.org。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/05/04/120000。
- 原文发表元数据：2009-09-12T00:00:00+09:00；原站更新时间：2009-09-11T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ■

[原文](<https://eunopia.hatenadiary.org/entry/20090430>)

- 首次发现：2026-10-27；来源博客：eunopia.hatenadiary.org。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/05/04/120000; article-reference · https://eunopia.hatenadiary.org/entry/20090430。
- 原文发表元数据：2009-04-30T00:00:00+09:00；原站更新时间：2009-04-29T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### すげー

[原文](<https://eunopia.hatenadiary.org/entry/20081127>)

- 首次发现：2026-10-27；来源博客：eunopia.hatenadiary.org。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/05/04/120000。
- 原文发表元数据：2008-11-27T00:00:00+09:00；原站更新时间：2008-11-26T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ループの原因を調べたい

[原文](<https://eunopia.hatenadiary.org/entry/20081125>)

- 首次发现：2026-10-27；来源博客：eunopia.hatenadiary.org。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/05/04/120000。
- 原文发表元数据：2008-11-25T00:00:00+09:00；原站更新时间：2008-11-24T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### プラチナの乱数調整

[原文](<https://error-astray.hatenablog.com/entry/20090305>)

- 首次发现：2026-10-27；来源博客：error-astray.hatenablog.com。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/05/04/120000。
- 原文发表元数据：2009-03-05T00:00:00+09:00；原站更新时间：2009-03-04T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### エメループの使用と仕様に関して

[原文](<https://error-astray.hatenablog.com/entry/20081217/p1>)

- 首次发现：2026-10-27；来源博客：error-astray.hatenablog.com。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/05/04/120000。
- 原文发表元数据：2008-12-17T00:00:01+09:00；原站更新时间：2008-12-16T15:00:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ジラーチディスク

[原文](<https://error-astray.hatenablog.com/entry/20081116>)

- 首次发现：2026-10-27；来源博客：error-astray.hatenablog.com。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/08/19/235319。
- 原文发表元数据：2008-11-16T00:00:00+09:00；原站更新时间：2008-11-15T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### レンタルサーバー代わりに使える

[原文](<https://d.hatena.ne.jp/spring_mao/20111218/1324173403>)

- 首次发现：2026-10-27；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://d.hatena.ne.jp/oupo/20121118/1353241521; article-reference · https://oupo.hatenadiary.com/entry/20121118/1353241521。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 以前書いたもの

[原文](<https://d.hatena.ne.jp/metagross-armor/20090506>)

- 首次发现：2026-10-27；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://metagross-armor.hatenablog.com/entry/20090916/p1。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 詳しくはアーマーさんの所を参照

[原文](<https://d.hatena.ne.jp/metagross-armor/20090102>)

- 首次发现：2026-10-27；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/20090305。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 鮎雑句07年7月13日の記事

[原文](<https://d.hatena.ne.jp/ayuzak/20070713>)

- 首次发现：2026-10-27；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://ayuzak.hatenadiary.org/entry/20090110/1231577041。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ＲＳ乱数 メソッド４野生乱数検証

[原文](<https://buster-poke.hatenablog.com/entry/20140721/1405952530>)

- 首次发现：2026-10-27；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=5。
- 原文发表元数据：2014-07-21T23:22:10+09:00；原站更新时间：2014-07-21T14:22:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＲＳ乱数 メソッド４乱数 ドイツ産 色ダイボレジアイス（生意気最遅５Ｖ）

[原文](<https://buster-poke.hatenablog.com/entry/20140711/1405093575>)

- 首次发现：2026-10-27；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=5。
- 原文发表元数据：2014-07-11T00:46:15+09:00；原站更新时间：2014-07-10T15:46:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ｅｍ乱数 ドイツ産 徘徊ラティオス（臆病２Ｖ３Ｔ）

[原文](<https://buster-poke.hatenablog.com/entry/20140630/1404139139>)

- 首次发现：2026-10-27；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=5。
- 原文发表元数据：2014-06-30T23:38:59+09:00；原站更新时间：2014-06-30T14:38:59+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### タマゴの個体値の決まり方

[原文](<https://ayuzak.hatenadiary.org/entry/20090110/1231577041>)

- 首次发现：2026-10-27；来源博客：ayuzak.hatenadiary.org。
- 发现依据：article-reference · https://error-astray.hatenablog.com/entry/2026/05/04/120000。
- 原文发表元数据：2009-01-10T17:44:01+09:00；原站更新时间：2009-01-10T08:44:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### パールＲＴＡにおける乱数調整の検証

[原文](<https://buster-poke.hatenablog.com/entry/20141022/1413987703>)

- 首次发现：2026-10-25；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=4。
- 原文发表元数据：2014-10-22T23:21:43+09:00；原站更新时间：2014-10-22T14:21:43+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン BW2 ライブキャスターを使用した固定乱数(5genSearch使用版)

[原文](<https://milk4724.hatenadiary.org/entry/20240108/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231205/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240108/00000000。
- 原文发表元数据：2024-01-08T00:00:00+09:00；原站更新时间：2025-06-26T07:44:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 固定乱数【3DS用】

[原文](<https://milk4724.hatenadiary.org/entry/20240107/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20240107/00000000。
- 原文发表元数据：2024-01-07T00:00:00+09:00；原站更新时间：2024-10-08T15:16:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS 野生乱数 個体値オール0メタモン

[原文](<https://milk4724.hatenadiary.org/entry/20240101/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20240101/00000000。
- 原文发表元数据：2024-01-01T00:00:00+09:00；原站更新时间：2024-01-25T02:35:20+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW1 6Vメタモン 乱数調整(5genSearch使用①)

[原文](<https://milk4724.hatenadiary.org/entry/20231230/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231205/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231231/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000。
- 原文发表元数据：2023-12-30T00:00:00+09:00；原站更新时间：2026-01-03T16:41:51+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【乱数調整】色違いマナフィに中国語名をつける

[原文](<https://milk4724.hatenadiary.org/entry/20231229/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4。
- 原文发表元数据：2023-12-29T00:00:00+09:00；原站更新时间：2024-01-03T23:41:47+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DP 野生乱数 ひかえめめざパ炎 ポリゴン

[原文](<https://milk4724.hatenadiary.org/entry/20231228/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20231228/00000000。
- 原文发表元数据：2023-12-28T00:00:00+09:00；原站更新时间：2024-10-06T15:15:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン 日ズレ(日付ズレ)の説明と乱数調整で対策する話

[原文](<https://milk4724.hatenadiary.org/entry/20231227/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000。
- 原文发表元数据：2023-12-27T00:00:00+09:00；原站更新时间：2025-08-25T22:38:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】 DPT 固定シンボル乱数 ひかえめ炎ロトム

[原文](<https://milk4724.hatenadiary.org/entry/20231226/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20231226/00000000。
- 原文发表元数据：2023-12-26T00:00:00+09:00；原站更新时间：2024-01-19T20:34:43+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】PT テーブル固定ポケトレ併用メロボ連鎖乱数 陽気ドーブル

[原文](<https://milk4724.hatenadiary.org/entry/20231225/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20231225/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231222/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240201/00000000。
- 原文发表元数据：2023-12-25T00:00:00+09:00；原站更新时间：2026-01-03T16:45:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】みつふし色違いノココッチの乱数調整

[原文](<https://milk4724.hatenadiary.org/entry/20231218/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20231219/00000000。
- 原文发表元数据：2023-12-18T00:00:00+09:00；原站更新时间：2024-04-02T02:32:53+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS 固定乱数 いじっぱり ホウオウ 0xc0e02c2

[原文](<https://milk4724.hatenadiary.org/entry/20231216/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=4; article-reference · https://milk4724.hatenadiary.org/entry/20231216/00000000。
- 原文发表元数据：2023-12-16T00:00:00+09:00；原站更新时间：2024-01-21T15:38:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】穏やか めざパ電 スイクンの乱数調整※スマホ対応 (ID00000-00153用)

[原文](<https://milk4724.hatenablog.com/entry/20240407/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20240407/00000000。
- 原文发表元数据：2024-04-07T00:00:00+09:00；原站更新时间：2026-05-23T23:52:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数 図太い めざパ電 スイクン

[原文](<https://milk4724.hatenablog.com/entry/20240406/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20240406/00000000。
- 原文发表元数据：2024-04-06T00:00:00+09:00；原站更新时间：2026-11-06T10:49:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数 臆病めざパ電 スイクン

[原文](<https://milk4724.hatenablog.com/entry/20240405/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20240405/00000000。
- 原文发表元数据：2024-04-05T00:00:00+09:00；原站更新时间：2024-04-05T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1/BW2】 初心者向け 乱数調整についての解説(準備編)

[原文](<https://milk4724.hatenablog.com/entry/20240301/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20231008/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-03-01T00:00:00+09:00；原站更新时间：2026-08-14T13:09:17+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW】徘徊済み徘徊ポケモンの乱数調整(5genSearch使用版)

[原文](<https://milk4724.hatenablog.com/entry/20240216/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20231205/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220531/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240216/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260910/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-02-16T00:00:00+09:00；原站更新时间：2026-09-05T12:37:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW】徘徊乱数の手引書

[原文](<https://milk4724.hatenablog.com/entry/20240215/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/2021/10/16/124010; article-reference · https://milk4724.hatenablog.com/entry/20220531/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240216/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260910/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2024-02-15T00:00:00+09:00；原站更新时间：2026-09-06T13:22:09+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】初心者向け🔰 乱数調整環境整備まとめ

[原文](<https://milk4724.hatenablog.com/entry/20240201/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20240201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-02-01T00:00:00+09:00；原站更新时间：2025-08-26T12:37:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】ダイパ・プラチナ 徘徊乱数 ずぶとい めざパ炎 クレセリア

[原文](<https://milk4724.hatenablog.com/entry/20240127/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20240127/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-01-27T00:00:00+09:00；原站更新时间：2026-09-21T22:33:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】徘徊乱数 ずぶとい5V クレセリア

[原文](<https://milk4724.hatenablog.com/entry/20240126/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20240430/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-01-26T00:00:00+09:00；原站更新时间：2026-09-25T22:20:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 いじっぱり5V ギラティナ

[原文](<https://milk4724.hatenablog.com/entry/20240124/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-01-24T00:00:00+09:00；原站更新时间：2024-01-24T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 おくびょう6V 0xd2140289

[原文](<https://milk4724.hatenablog.com/entry/20240123/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-01-23T00:00:00+09:00；原站更新时间：2024-01-23T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 ひかえめ6V 0x52140289

[原文](<https://milk4724.hatenablog.com/entry/20240122/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-01-22T00:00:00+09:00；原站更新时间：2025-11-08T13:07:46+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンPt】プラチナ カントー3鳥 徘徊乱数 ひかえめ めざパ氷 ファイヤー・サンダー

[原文](<https://milk4724.hatenablog.com/entry/20240121/00000000>)

- 首次发现：2026-10-24；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20240121/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-01-21T00:00:00+09:00；原站更新时间：2026-09-21T23:34:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW 孵化乱数 遺伝箇所

[原文](<https://honasho5.hatenadiary.org/entry/20101003>)

- 首次发现：2026-10-23；来源博客：honasho5.hatenadiary.org。
- 发现依据：blog-archive · https://honasho5.hatenadiary.org/archive?page=4。
- 原文发表元数据：2010-10-03T00:00:00+09:00；原站更新时间：2010-10-02T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW 孵化 卵 乱数調整 2

[原文](<https://honasho5.hatenadiary.org/entry/20101002>)

- 首次发现：2026-10-23；来源博客：honasho5.hatenadiary.org。
- 发现依据：blog-archive · https://honasho5.hatenadiary.org/archive?page=4。
- 原文发表元数据：2010-10-02T00:00:00+09:00；原站更新时间：2010-10-01T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 色違い乱数調整（固定伝説）

[原文](<https://fuchiaz.hatenadiary.org/entry/20110119/1295404494>)

- 首次发现：2026-10-23；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-archive · https://fuchiaz.hatenadiary.org/archive?page=4。
- 原文发表元数据：2011-01-19T11:34:54+09:00；原站更新时间：2011-01-19T02:34:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### taiyaki3gen.hatenablog.com

[原文](<https://taiyaki3gen.hatenablog.com/entry/2018/10/04/232008>)

- 首次发现：2026-10-22；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：article-reference · https://hope3gen.hatenablog.com/entry/2024/09/09/235900。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数列固定法について

[原文](<https://rusted-coil-test.hatenablog.com/entry/20131108/1383909939>)

- 首次发现：2026-10-22；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ものひろい乱数調整のやり方

[原文](<https://oupo.hatenadiary.com/entry/20100505/1273058622>)

- 首次发现：2026-10-21；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-archive · https://oupo.hatenadiary.com/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### くじ番号から裏IDを検索するツールを作りました

[原文](<https://oupo.hatenadiary.com/entry/20100307/1267921288>)

- 首次发现：2026-10-21；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-archive · https://oupo.hatenadiary.com/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### バトルファクトリー乱数調整ツール

[原文](<https://oupo.hatenadiary.com/entry/20100225/1267107072>)

- 首次发现：2026-10-21；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-archive · https://oupo.hatenadiary.com/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 犬2匹+ラティのとき初期seed上2桁が一つずれてもラティの位置が変わらないことがよくあるのはなぜかという問題

[原文](<https://oupo.hatenadiary.com/entry/20100102/1262394815>)

- 首次发现：2026-10-21；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-archive · https://oupo.hatenadiary.com/archive?page=4。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### Sapphire Speedrun の乱数調整に関して

[原文](<https://buster-poke.hatenablog.com/entry/20150304/1425487493>)

- 首次发现：2026-10-21；来源博客：buster-poke.hatenablog.com。
- 发现依据：blog-archive · https://buster-poke.hatenablog.com/archive?page=3。
- 原文发表元数据：2015-03-04T01:44:53+09:00；原站更新时间：2015-03-03T16:44:53+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### sina-poke.hatenablog.com

[原文](<https://sina-poke.hatenablog.com/entry/2020/12/10/174626>)

- 首次发现：2026-10-20；来源博客：sina-poke.hatenablog.com。
- 发现依据：article-reference · https://hijikichi.hatenablog.com/entry/2021/01/02/200000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### sina-poke.hatenablog.com

[原文](<https://sina-poke.hatenablog.com/entry/2020/02/23/134107>)

- 首次发现：2026-10-20；来源博客：sina-poke.hatenablog.com。
- 发现依据：article-reference · https://hijikichi.hatenablog.com/entry/2021/01/02/200000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### sina-poke.hatenablog.com

[原文](<https://sina-poke.hatenablog.com/entry/2019/06/07/165542>)

- 首次发现：2026-10-20；来源博客：sina-poke.hatenablog.com。
- 发现依据：article-reference · https://hijikichi.hatenablog.com/entry/2021/01/02/200000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモソ】これからの第7世代孵化乱数について - 効率化とか

[原文](<https://notwogetstwo.hatenablog.com/entry/2023/11/14/080000>)

- 首次发现：2026-10-20；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=3。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモソ】シント遺跡乱数とID調整の覚書

[原文](<https://notwogetstwo.hatenablog.com/entry/2023/11/04/180000>)

- 首次发现：2026-10-20；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：blog-archive · https://notwogetstwo.hatenablog.com/archive?page=3。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### BW 徘徊済み徘徊ポケモンの乱数調整(5genSearch使用版)

[原文](<https://milk4724.hatenadiary.org/entry/20240216/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20220531/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231205/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240215/00000000。
- 原文发表元数据：2024-02-16T00:00:00+09:00；原站更新时间：2025-08-16T19:11:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン BW 徘徊ポケモンの乱数調整の手引書

[原文](<https://milk4724.hatenadiary.org/entry/20240215/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20220531/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240215/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240216/00000000。
- 原文发表元数据：2024-02-15T00:00:00+09:00；原站更新时间：2025-06-09T10:36:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】BW2 乱数調整初心者向け🔰 隠し穴乱数 ペラップ入手方法

[原文](<https://milk4724.hatenadiary.org/entry/20240212/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000。
- 原文发表元数据：2024-02-12T00:00:00+09:00；原站更新时间：2024-04-09T21:44:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt 徘徊乱数 ずぶとい めざパ炎 クレセリア

[原文](<https://milk4724.hatenadiary.org/entry/20240127/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20240127/00000000。
- 原文发表元数据：2024-01-27T00:00:00+09:00；原站更新时间：2024-03-17T22:12:19+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンDPt 徘徊乱数 ずぶとい5V クレセリア

[原文](<https://milk4724.hatenadiary.org/entry/20240126/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20240126/00000000。
- 原文发表元数据：2024-01-26T00:00:00+09:00；原站更新时间：2025-06-15T12:15:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 いじっぱり5V ギラティナ

[原文](<https://milk4724.hatenadiary.org/entry/20240124/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3。
- 原文发表元数据：2024-01-24T00:00:00+09:00；原站更新时间：2024-02-26T17:57:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 おくびょう6V 0xd2140289

[原文](<https://milk4724.hatenadiary.org/entry/20240123/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3。
- 原文发表元数据：2024-01-23T00:00:00+09:00；原站更新时间：2024-02-26T14:46:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 ひかえめ6V 0x52140289

[原文](<https://milk4724.hatenadiary.org/entry/20240122/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3。
- 原文发表元数据：2024-01-22T00:00:00+09:00；原站更新时间：2024-02-26T14:47:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】Pt カントー3鳥 徘徊乱数 ひかえめ めざパ氷 ファイヤー・サンダー

[原文](<https://milk4724.hatenadiary.org/entry/20240121/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20240121/00000000。
- 原文发表元数据：2024-01-21T00:00:00+09:00；原站更新时间：2024-01-23T11:00:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS 固定乱数 いじっぱり 5V グラードン 0xd30a0c5c

[原文](<https://milk4724.hatenadiary.org/entry/20240118/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20240118/00000000。
- 原文发表元数据：2024-01-18T00:00:00+09:00；原站更新时间：2024-08-13T11:13:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】Pt カントー3鳥 徘徊乱数 おくびょう めざパ氷 サンダー

[原文](<https://milk4724.hatenadiary.org/entry/20240117/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20240117/00000000。
- 原文发表元数据：2024-01-17T00:00:00+09:00；原站更新时间：2024-01-23T10:32:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt 徘徊乱数 ひかえめ めざパ炎 クレセリア

[原文](<https://milk4724.hatenadiary.org/entry/20240116/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3; article-reference · https://milk4724.hatenadiary.org/entry/20240116/00000000。
- 原文发表元数据：2024-01-16T00:00:00+09:00；原站更新时间：2024-03-17T20:40:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS シントいせき(シント遺跡) 乱数調整 臆病5V 0x010B042F

[原文](<https://milk4724.hatenadiary.org/entry/20240113/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=3。
- 原文发表元数据：2024-01-13T00:00:00+09:00；原站更新时间：2024-08-03T14:30:38+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt 甘い香りのする木 から ゴンベ を出す乱数調整(仕様解説編)

[原文](<https://milk4724.hatenablog.com/entry/20241013/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20241012/00000000; article-reference · https://milk4724.hatenablog.com/entry/20241013/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-10-13T00:00:00+09:00；原站更新时间：2025-12-26T21:20:59+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt 甘い香りのする木 から ゴンベ を出す乱数調整(実践編)

[原文](<https://milk4724.hatenablog.com/entry/20241012/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20241012/00000000; article-reference · https://milk4724.hatenablog.com/entry/20241013/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-10-12T00:00:00+09:00；原站更新时间：2025-12-26T21:20:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW 徘徊乱数 5genSearchで個体値決定処理の検証

[原文](<https://milk4724.hatenablog.com/entry/20240525/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240215/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-05-25T00:00:00+09:00；原站更新时间：2025-11-19T17:04:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt】プラチナ ID乱数調整 ID00000 SID31224(スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20240504/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4。
- 原文发表元数据：2024-05-04T00:00:00+09:00；原站更新时间：2026-04-18T12:47:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt/HGSS】 初心者向けの徘徊乱数調整の手引書

[原文](<https://milk4724.hatenablog.com/entry/20240430/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20260401/00000000。
- 原文发表元数据：2024-04-30T00:00:00+09:00；原站更新时间：2026-04-27T20:51:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】いじっぱり5Vエンテイの徘徊乱数 (0x24170326)※スマホ対応版

[原文](<https://milk4724.hatenablog.com/entry/20240429/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240429/00000000。
- 原文发表元数据：2024-04-29T00:00:00+09:00；原站更新时间：2026-07-11T20:41:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS 徘徊乱数 ID0-153用 臆病氷 ライコウ

[原文](<https://milk4724.hatenablog.com/entry/20240428/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240428/00000000。
- 原文发表元数据：2024-04-28T00:00:00+09:00；原站更新时间：2024-04-28T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 クチバシティ 徘徊乱数 臆病めざパ地 ラティオス・ラティアス

[原文](<https://milk4724.hatenablog.com/entry/20240427/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240427/00000000。
- 原文发表元数据：2024-04-27T00:00:00+09:00；原站更新时间：2024-04-27T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 陽気レックウザ

[原文](<https://milk4724.hatenablog.com/entry/20240426/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240426/00000000。
- 原文发表元数据：2024-04-26T00:00:00+09:00；原站更新时间：2024-04-26T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 シントいせき(シント遺跡) 乱数調整 臆病パルキア

[原文](<https://milk4724.hatenablog.com/entry/20240425/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4。
- 原文发表元数据：2024-04-25T00:00:00+09:00；原站更新时间：2025-11-08T13:07:21+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 臆病氷ファイヤー

[原文](<https://milk4724.hatenablog.com/entry/20240423/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240423/00000000。
- 原文发表元数据：2024-04-23T00:00:00+09:00；原站更新时间：2024-04-23T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 陽気ホウオウ

[原文](<https://milk4724.hatenablog.com/entry/20240422/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240422/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-22T00:00:00+09:00；原站更新时间：2024-04-22T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 いじっぱりグラードン

[原文](<https://milk4724.hatenablog.com/entry/20240421/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240421/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-21T00:00:00+09:00；原站更新时间：2026-03-18T08:29:32+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 穏やか炎フリーザー

[原文](<https://milk4724.hatenablog.com/entry/20240420/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240420/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-20T00:00:00+09:00；原站更新时间：2024-04-20T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 ひかえめ氷サンダー

[原文](<https://milk4724.hatenablog.com/entry/20240419/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240419/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-19T00:00:00+09:00；原站更新时间：2024-04-19T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 穏やか氷サンダー

[原文](<https://milk4724.hatenablog.com/entry/20240418/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240418/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-18T00:00:00+09:00；原站更新时间：2024-04-18T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 おくびょう ミュウツー

[原文](<https://milk4724.hatenablog.com/entry/20240417/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240417/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-17T00:00:00+09:00；原站更新时间：2026-02-24T13:57:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数ようき ミュウツー

[原文](<https://milk4724.hatenablog.com/entry/20240416/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240416/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-16T00:00:00+09:00；原站更新时间：2024-04-16T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数 ひかえめ めざパ電 スイクン

[原文](<https://milk4724.hatenablog.com/entry/20240408/00000000>)

- 首次发现：2026-10-20；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240408/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-08T00:00:00+09:00；原站更新时间：2024-04-08T00:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンXD】XDタマザラシで起きたプチ革命について

[原文](<https://hope3gen.hatenablog.com/entry/2023/11/28/160428>)

- 首次发现：2026-10-20；来源博客：hope3gen.hatenablog.com。
- 发现依据：article-reference · https://hope3gen.hatenablog.com/entry/2023/12/04/093843。
- 原文发表元数据：2023-11-28T16:04:28+09:00；原站更新时间：2023-12-19T08:29:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンコロシアム色違い回収の旅【連続戦闘乱数・不定消費】

[原文](<https://hijikichi.hatenablog.com/entry/2021/03/20/200000>)

- 首次发现：2026-10-20；来源博客：hijikichi.hatenablog.com。
- 发现依据：article-reference · https://hijikichi.hatenablog.com/entry/2021/01/02/200000。
- 原文发表元数据：2021-03-20T20:00:00+09:00；原站更新时间：2021-03-20T11:00:19+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンエメラルド】孵化乱数におけるメソッドズレの破壊について【乱数調整】

[原文](<https://bo-man.hatenablog.com/entry/2023/09/09/094744>)

- 首次发现：2026-10-20；来源博客：bo-man.hatenablog.com。
- 发现依据：article-reference · https://hope3gen.hatenablog.com/entry/2023/11/15/014749; blog-feed · https://bo-man.hatenablog.com/feed; blog-archive · https://bo-man.hatenablog.com/archive?page=1; article-reference · https://bo-man.hatenablog.com/entry/2023/09/09/094744。
- 原文发表元数据：2023-09-09T09:47:44+09:00；原站更新时间：2023-12-21T19:13:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### HGSS 色孵化乱数 れいせい 特性1

[原文](<https://wasou3721.hatenablog.com/entry/2018/03/30/004044>)

- 首次发现：2026-10-18；来源博客：wasou3721.hatenablog.com。
- 发现依据：blog-archive · https://wasou3721.hatenablog.com/archive?page=3。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### http://d.hatena.ne.jp/buster_poke/20140518

[原文](<https://d.hatena.ne.jp/buster_poke/20140518>)

- 首次发现：2026-10-18；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20161217/1481635116。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### http://d.hatena.ne.jp/buster_poke/20140219

[原文](<https://d.hatena.ne.jp/buster_poke/20140219>)

- 首次发现：2026-10-18；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20161217/1481635116。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### http://d.hatena.ne.jp/buster_poke/20130905

[原文](<https://d.hatena.ne.jp/buster_poke/20130905>)

- 首次发现：2026-10-18；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://buster-poke.hatenablog.com/entry/20161217/1481635116。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ライモンドーム乱数 効率化実践

[原文](<https://d.hatena.ne.jp/FuchiAz/20110727/1311776289>)

- 首次发现：2026-10-18；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110527/1306552986; article-reference · https://d.hatena.ne.jp/FuchiAz/20110723/1311357607。
- 原文发表元数据：2011-07-27T23:18:09+09:00；原站更新时间：2011-07-27T14:18:09+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ライモンドーム 効率を考える

[原文](<https://d.hatena.ne.jp/FuchiAz/20110723/1311357607>)

- 首次发现：2026-10-18；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110527/1306552986。
- 原文发表元数据：2011-07-23T03:00:07+09:00；原站更新时间：2011-07-22T18:00:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### MacでSM孵化乱数ツールを動かす（１２月４日追記）

[原文](<https://nyokki2319.hatenablog.com/entry/2017/01/03/233029>)

- 首次发现：2026-10-17；来源博客：nyokki2319.hatenablog.com。
- 发现依据：blog-feed · https://nyokki2319.hatenablog.com/feed; blog-archive · https://nyokki2319.hatenablog.com/archive?page=1。
- 原文发表元数据：2017-01-03T23:30:29+09:00；原站更新时间：2017-01-03T14:30:29+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモン乱数調整】 LCG計算ツール

[原文](<https://milk4724.hatenablog.com/entry/20250923/00000000>)

- 首次发现：2026-10-17；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=3; article-reference · https://milk4724.hatenablog.com/entry/20250923/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2025-09-23T00:00:00+09:00；原站更新时间：2025-10-04T17:54:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS】ID乱数調整用 周辺ID計算ツール(スマホ対応)

[原文](<https://milk4724.hatenablog.com/entry/20250913/00000000>)

- 首次发现：2026-10-17；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=3; article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220821/00000000; article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231214/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250901/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250913/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251231/00000000; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261108/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261119/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20261219/00000000。
- 原文发表元数据：2025-09-13T00:00:00+09:00；原站更新时间：2026-11-11T17:41:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ブログ用素材】ポケモン DPt/HGSS ID乱数調整用 周辺ID計算ツールのソースコード

[原文](<https://milk4724.hatenablog.com/entry/20250901/00000000>)

- 首次发现：2026-10-17；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=3; article-reference · https://milk4724.hatenablog.com/entry/20250913/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; blog-archive · https://milk4724.hatenablog.com/archive?page=4。
- 原文发表元数据：2025-09-01T00:00:00+09:00；原站更新时间：2026-04-18T12:08:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン DPt 】ポケモン DPt 霊界の布を乱数調整で回収する

[原文](<https://milk4724.hatenablog.com/entry/20241128/00000000>)

- 首次发现：2026-10-17；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=3; article-reference · https://milk4724.hatenablog.com/entry/20241128/00000000; article-reference · https://milk4724.hatenablog.com/entry/20241124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=4。
- 原文发表元数据：2024-11-28T00:00:00+09:00；原站更新时间：2026-01-27T22:24:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【狂気】イカれた事を目論んだら、何故かプレシャス色違いヒドイデの乱数調整をしていた話【ポケモンUSUM】

[原文](<https://you396.hatenadiary.jp/entry/2021/09/19/180340>)

- 首次发现：2026-10-16；来源博客：you396.hatenadiary.jp。
- 发现依据：blog-feed · https://you396.hatenadiary.jp/feed; blog-archive · https://you396.hatenadiary.jp/archive?page=1。
- 原文发表元数据：2021-09-19T18:03:40+09:00；原站更新时间：2021-09-19T09:03:40+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【解説記事】初心者向け7世代乱数調整の解説を書き直してみた。【ポケモンUSUM】 - 机の上のおもちゃ箱

[原文](<https://you396.hatenadiary.jp/entry/2021/07/07/224930>)

- 首次发现：2026-10-16；来源博客：you396.hatenadiary.jp。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%20%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; bookmark-search · https://b.hatena.ne.jp/q/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%20%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; blog-feed · https://you396.hatenadiary.jp/feed; blog-archive · https://you396.hatenadiary.jp/archive?page=1; bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【解説記事】7世代(SM,USUM)の菱形孵化乱数について

[原文](<https://you396.hatenadiary.jp/entry/2020/07/05/171425>)

- 首次发现：2026-10-16；来源博客：you396.hatenadiary.jp。
- 发现依据：blog-feed · https://you396.hatenadiary.jp/feed; blog-archive · https://you396.hatenadiary.jp/archive?page=1。
- 原文发表元数据：2020-07-05T17:14:25+09:00；原站更新时间：2020-07-05T08:14:25+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数消費計算ツール：乱数消費ポン

[原文](<https://takedpok.hatenablog.com/entry/2017/11/22/010827>)

- 首次发现：2026-10-16；来源博客：takedpok.hatenablog.com。
- 发现依据：blog-feed · https://takedpok.hatenablog.com/feed; blog-archive · https://takedpok.hatenablog.com/archive?page=1; blog-archive · https://takedpok.hatenablog.com/archive?page=2。
- 原文发表元数据：2017-11-22T01:08:27+09:00；原站更新时间：2017-11-21T16:08:27+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【トップ記事】第3世代乱数調整(エメループ)まとめ

[原文](<https://taiyaki3gen.hatenablog.com/entry/2500/12/31/000000>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：blog-feed · https://taiyaki3gen.hatenablog.com/feed; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=1; bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=2; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=3; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=4。
- 原文发表元数据：2500-12-31T00:00:00+09:00；原站更新时间：2019-04-26T05:36:59+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

- **原站使用未来置顶日期，真实发表日期待核实。**

### taiyaki3gen.hatenablog.com

[原文](<https://taiyaki3gen.hatenablog.com/entry/2020/10/27/000556>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：article-reference · https://e52301147.hatenablog.com/entry/2024/02/09/223006; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケナビ確認法 ～孵化乱数性格値編～(改訂版)

[原文](<https://taiyaki3gen.hatenablog.com/entry/2019/10/15/165013>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：blog-feed · https://taiyaki3gen.hatenablog.com/feed; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=1; article-reference · https://taiyaki3gen.hatenablog.com/entry/2020/05/30/162400。
- 原文发表元数据：2019-10-15T16:50:13+09:00；原站更新时间：2019-10-15T07:50:13+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### おすすめの孵化乱数での個体調達方法

[原文](<https://taiyaki3gen.hatenablog.com/entry/2019/04/23/233137>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：blog-feed · https://taiyaki3gen.hatenablog.com/feed; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=1。
- 原文发表元数据：2019-04-23T23:31:37+09:00；原站更新时间：2019-04-23T14:31:37+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケナビ確認法 ～孵化乱数個体値編～

[原文](<https://taiyaki3gen.hatenablog.com/entry/2018/10/03/095825>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：blog-feed · https://taiyaki3gen.hatenablog.com/feed; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=1。
- 原文发表元数据：2018-10-03T09:58:25+09:00；原站更新时间：2018-10-03T00:58:25+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケナビ確認法 ～孵化乱数性格値編～

[原文](<https://taiyaki3gen.hatenablog.com/entry/2018/10/03/003215>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：blog-feed · https://taiyaki3gen.hatenablog.com/feed; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=1。
- 原文发表元数据：2018-10-03T00:32:15+09:00；原站更新时间：2018-10-02T15:32:15+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 臆病めざ炎70理想ラティオス乱数調整(TIDSEED使用)

[原文](<https://taiyaki3gen.hatenablog.com/entry/2018/07/11/010026>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：blog-feed · https://taiyaki3gen.hatenablog.com/feed; blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=1。
- 原文发表元数据：2018-07-11T01:00:26+09:00；原站更新时间：2018-07-10T16:00:26+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 投稿テストを兼ねた乱数調整記事

[原文](<https://taiyaki3gen.hatenablog.com/entry/2017/02/16/000057>)

- 首次发现：2026-10-16；来源博客：taiyaki3gen.hatenablog.com。
- 发现依据：blog-archive · https://taiyaki3gen.hatenablog.com/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### かけら氏の記事

[原文](<https://sina-poke.hatenablog.com/entry/2023/12/08/000000>)

- 首次发现：2026-10-16；来源博客：sina-poke.hatenablog.com。
- 发现依据：article-reference · https://e52301147.hatenablog.com/entry/2023/12/08/000000; article-reference · https://e52301147.hatenablog.com/entry/2024/05/26/141530。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数調整ツール SMSeedSearch ver1.01

[原文](<https://rusted-coil-test.hatenablog.com/entry/20170106/1483718234>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-feed · https://rusted-coil-test.hatenablog.com/feed; blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=1。
- 原文发表元数据：2017-01-06T00:57:14+09:00；原站更新时间：2017-01-05T15:57:14+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数調整ツール SMSeedSearch ver1.00＆使い方

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161221/1482328793>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-feed · https://rusted-coil-test.hatenablog.com/feed; blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=1。
- 原文发表元数据：2016-12-21T22:59:53+09:00；原站更新时间：2016-12-21T13:59:53+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数調整ツール SMSeedSearch ver0.00c

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161219/1482158597>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-feed · https://rusted-coil-test.hatenablog.com/feed; blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=1。
- 原文发表元数据：2016-12-19T23:43:17+09:00；原站更新时间：2016-12-19T14:43:17+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数調整ツール SMSeedSearch ver0.00b

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161218/1482034107>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-feed · https://rusted-coil-test.hatenablog.com/feed; blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=1。
- 原文发表元数据：2016-12-18T13:08:27+09:00；原站更新时间：2016-12-18T04:08:27+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数調整ツール SMSeedSearch ver0.00a

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161217/1481958719>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 個体値測定せずに孵化乱数列を特定する方法

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161217/1481898121>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-feed · https://rusted-coil-test.hatenablog.com/feed; blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=1。
- 原文发表元数据：2016-12-17T23:22:01+09:00；原站更新时间：2016-12-17T14:22:01+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 孵化乱数列パズル 解答と解説

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161216/1481847682>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ニ○リのパズル 孵化乱数列特定

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161215/1481769349>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### サンムーン 孵化乱数調整についての現状 - rusted-coil old blog

[原文](<https://rusted-coil-test.hatenablog.com/entry/20161215/1481768494>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E5%AD%B5%E5%8C%96%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; blog-archive · https://rusted-coil-test.hatenablog.com/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### HGSS 配布零度スイクン乱数調整 - rusted-coil old blog

[原文](<https://rusted-coil-test.hatenablog.com/entry/20100619/1276926442>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/HGSS%20%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### HGSS固定ループ乱数調整ツール HGSSroop ver1.00 - rusted-coil old blog

[原文](<https://rusted-coil-test.hatenablog.com/entry/20090920/1253464822>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/HGSS%20%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### HGSS ライコウ乱数調整 - rusted-coil old blog

[原文](<https://rusted-coil-test.hatenablog.com/entry/20090917/1253185955>)

- 首次发现：2026-10-16；来源博客：rusted-coil-test.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/HGSS%20%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【任意コード】最果ての孤島、誕生の島、へその岩、南の孤島で菱形色固定乱数＋ブロマイドリボン取得【Em】

[原文](<https://purely11.hatenablog.com/entry/2026/02/14/000000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1; blog-archive · https://purely11.hatenablog.com/archive?page=2; blog-archive · https://purely11.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-02-14T00:00:00+09:00；原站更新时间：2026-03-26T11:31:06+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【3世代乱数】菱形色孵化乱数をしてブロマイドリボンを付けてみた話【Em】

[原文](<https://purely11.hatenablog.com/entry/2026/02/05/000000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1; blog-archive · https://purely11.hatenablog.com/archive?page=2; blog-archive · https://purely11.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-02-05T00:00:00+09:00；原站更新时间：2026-08-17T05:16:05+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【3世代乱数】菱形色野生乱数をしてブロマイドリボンを付けてみた話【Em】

[原文](<https://purely11.hatenablog.com/entry/2026/01/25/010000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1; blog-archive · https://purely11.hatenablog.com/archive?page=2; blog-archive · https://purely11.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-01-25T01:00:00+09:00；原站更新时间：2026-05-22T17:14:47+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【3世代リボン】サファイア1本とDSlite1台のみでブロマイドリボンを獲得する【RSE】 - 剣盾から始める過去作乱数

[原文](<https://purely11.hatenablog.com/entry/2026/01/05/000000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：article-reference · https://purely11.hatenablog.com/entry/2026/03/22/190000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【3世代乱数】サファイア1本とDSlite1台で菱形色固定乱数＋マボロシ島【RS】

[原文](<https://purely11.hatenablog.com/entry/2026/01/04/060000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2026-01-04T06:00:00+09:00；原站更新时间：2026-02-09T12:22:12+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 固定乱数】久々すぎてドわすれしてしまった時の手順【UB編】

[原文](<https://purely11.hatenablog.com/entry/2025/12/07/010000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-12-07T01:00:00+09:00；原站更新时间：2026-03-15T14:25:33+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 固定乱数】久々すぎてドわすれしてしまった時の手順【伝説編】

[原文](<https://purely11.hatenablog.com/entry/2025/11/04/230000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-11-04T23:00:00+09:00；原站更新时间：2026-03-15T14:23:04+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【4世代乱数】メロボID22224で菱形色ヒメグマ、グライガー他 野生乱数【HGSS】

[原文](<https://purely11.hatenablog.com/entry/2025/10/09/010000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-10-09T01:00:00+09:00；原站更新时间：2026-05-22T17:19:39+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【4世代乱数】メロボID22224で楽にA0菱形色 固定シンボル乱数【HGSS】

[原文](<https://purely11.hatenablog.com/entry/2025/09/08/000000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-09-08T00:00:00+09:00；原站更新时间：2026-06-08T13:03:24+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 野生乱数】菱形色違い ゲッコウガ、ワカシャモ、マフォクシー、ジャローダ【島スキャン】

[原文](<https://purely11.hatenablog.com/entry/2022/01/19/230000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://hikineet777.hatenablog.com/entry/2023/07/08/184344。
- 原文发表元数据：2022-01-19T23:00:00+09:00；原站更新时间：2022-01-19T14:08:20+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 野生乱数】島スキャン マスボ入り 菱形S0 色ヌマクロー（ラグラージ）GETまで

[原文](<https://purely11.hatenablog.com/entry/2022/01/19/210000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2022-01-19T21:00:00+09:00；原站更新时间：2022-01-19T13:16:40+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 固定乱数】色違い 菱形 ベベノム 受け取り 成功

[原文](<https://purely11.hatenablog.com/entry/2021/07/22/150000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2021-07-22T15:00:00+09:00；原站更新时间：2025-11-28T13:23:17+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 固定乱数】ズレ、閉じF 一覧【自分用】

[原文](<https://purely11.hatenablog.com/entry/2021/03/07/150000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2021-03-07T15:00:00+09:00；原站更新时间：2025-12-07T14:42:59+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 固定乱数】自分がなんだこれ？と思ったやつ【疑問集】

[原文](<https://purely11.hatenablog.com/entry/2021/02/28/020000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2021-02-28T02:00:00+09:00；原站更新时间：2026-05-21T01:25:48+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 野生乱数】色違い 菱形 B15S0 ツンデツンデ ツモりました

[原文](<https://purely11.hatenablog.com/entry/2021/02/27/200000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2021-02-27T20:00:00+09:00；原站更新时间：2021-02-27T11:32:19+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USUM 固定乱数】色違い 菱形 デンジュモク ゲットまで

[原文](<https://purely11.hatenablog.com/entry/2021/02/26/190000>)

- 首次发现：2026-10-16；来源博客：purely11.hatenablog.com。
- 发现依据：blog-feed · https://purely11.hatenablog.com/feed; blog-archive · https://purely11.hatenablog.com/archive?page=1。
- 原文发表元数据：2021-02-26T19:00:00+09:00；原站更新时间：2025-11-28T13:18:14+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【粗品は天才】乱数調整のリバースシンデレラのここが凄い！【太鼓の達人】 - ぴりログ

[原文](<https://prie0908.hatenadiary.com/entry/re-cinderella>)

- 首次发现：2026-10-16；来源博客：prie0908.hatenadiary.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-feed · https://prie0908.hatenadiary.com/feed; blog-archive · https://prie0908.hatenadiary.com/archive?page=1。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 64bit LCGの検索

[原文](<https://oupo.hatenadiary.com/entry/20171219/1513609225>)

- 首次发现：2026-10-16；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-feed · https://oupo.hatenadiary.com/feed; blog-archive · https://oupo.hatenadiary.com/archive?page=1; blog-feed · https://d.hatena.ne.jp/oupo/rss。
- 原文发表元数据：2017-12-19T00:00:25+09:00；原站更新时间：2017-12-18T15:00:25+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### バトルファクトリー Lv50 1周目〜5周目 乱数調整

[原文](<https://oupo.hatenadiary.com/entry/20171211/1512918046>)

- 首次发现：2026-10-16；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-feed · https://oupo.hatenadiary.com/feed; blog-archive · https://oupo.hatenadiary.com/archive?page=1; blog-feed · https://d.hatena.ne.jp/oupo/rss。
- 原文发表元数据：2017-12-11T00:00:46+09:00；原站更新时间：2017-12-10T15:00:46+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 乱数調整で遊ぼう 別解

[原文](<https://oupo.hatenadiary.com/entry/20171209/1512767116>)

- 首次发现：2026-10-16；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-feed · https://oupo.hatenadiary.com/feed; blog-archive · https://oupo.hatenadiary.com/archive?page=1; blog-feed · https://d.hatena.ne.jp/oupo/rss; article-reference · https://mahodoriproject.hatenablog.com/entry/15。
- 原文发表元数据：2017-12-09T06:05:16+09:00；原站更新时间：2017-12-08T21:05:16+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 32bit LCGのseedを手計算で求めよう (半分ネタ)

[原文](<https://oupo.hatenadiary.com/entry/20161207/1481079250>)

- 首次发现：2026-10-16；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-feed · https://oupo.hatenadiary.com/feed; blog-archive · https://oupo.hatenadiary.com/archive?page=1; blog-feed · https://d.hatena.ne.jp/oupo/rss。
- 原文发表元数据：2016-12-07T11:54:10+09:00；原站更新时间：2016-12-07T02:54:10+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### バトルファクトリー 必勝(?)乱数調整

[原文](<https://oupo.hatenadiary.com/entry/20141105/1415189893>)

- 首次发现：2026-10-16；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-feed · https://oupo.hatenadiary.com/feed; blog-archive · https://oupo.hatenadiary.com/archive?page=1; blog-feed · https://d.hatena.ne.jp/oupo/rss。
- 原文发表元数据：2014-11-05T21:18:13+09:00；原站更新时间：2014-11-05T12:18:13+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### LCGにおけるseedの検索を離散幾何に帰着させる

[原文](<https://oupo.hatenadiary.com/entry/20140921/1411297637>)

- 首次发现：2026-10-16；来源博客：oupo.hatenadiary.com。
- 发现依据：blog-archive · https://oupo.hatenadiary.com/archive?page=2。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### nyokki2319.hatenablog.com

[原文](<https://nyokki2319.hatenablog.com/entry/2017/11/27/220538>)

- 首次发现：2026-10-16；来源博客：nyokki2319.hatenablog.com。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/TID-to-TSV。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【FE - GBA3作】乱数調整コツのちょっとした解説 - 頭の中は亜空間

[原文](<https://notwogetstwo.hatenablog.com/entry/2016/09/06/080000>)

- 首次发现：2026-10-16；来源博客：notwogetstwo.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://notwogetstwo.hatenablog.com/archive?page=16。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### nitrone7.hatenablog.com

[原文](<https://nitrone7.hatenablog.com/entry/2021/12/15/031521>)

- 首次发现：2026-10-16；来源博客：nitrone7.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260920/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### AIに新しい乱数調整ツールを作らせる④

[原文](<https://namofure.hatenablog.com/entry/2026/03/31/034227>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20260525/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260713/00000000; blog-archive · https://namofure.hatenablog.com/archive?page=2; blog-archive · https://namofure.hatenablog.com/archive?page=3; article-reference · https://milk4724.hatenablog.com/entry/20260510/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260406/00000000。
- 原文发表元数据：2026-03-31T03:42:27+09:00；原站更新时间：2026-03-31T03:54:26+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### AIに新しい乱数調整ツールを作らせる③

[原文](<https://namofure.hatenablog.com/entry/2026/01/06/032016>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1; blog-archive · https://namofure.hatenablog.com/archive?page=2; blog-archive · https://namofure.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-01-06T03:20:16+09:00；原站更新时间：2026-03-31T03:52:44+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### AIに新しい乱数調整ツールを作らせる②

[原文](<https://namofure.hatenablog.com/entry/2025/12/25/064216>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-12-25T06:42:16+09:00；原站更新时间：2026-01-05T03:08:48+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### AIに新しい乱数調整ツールを作らせる①

[原文](<https://namofure.hatenablog.com/entry/2025/12/23/035350>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20251231/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2025-12-23T03:53:50+09:00；原站更新时间：2026-01-11T23:52:20+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### Lua Scriptで64bit LCGを実装する

[原文](<https://namofure.hatenablog.com/entry/2025/12/16/034526>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-12-16T03:45:26+09:00；原站更新时间：2025-12-16T03:45:26+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【DQMJ2P】タイトル画面から初期SEEDを復元する

[原文](<https://namofure.hatenablog.com/entry/2025/11/17/142412>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-11-17T14:24:12+09:00；原站更新时间：2026-01-10T01:30:39+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンBW2】ルリちゃんにイタ電する乱数調整

[原文](<https://namofure.hatenablog.com/entry/2025/05/29/081607>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1。
- 原文发表元数据：2025-05-29T08:16:07+09:00；原站更新时间：2025-05-29T18:15:13+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンDPt】トバリゲームコーナー10連チャン乱数調整 - TASはTASけあい

[原文](<https://namofure.hatenablog.com/entry/2025/04/28/002509>)

- 首次发现：2026-10-16；来源博客：namofure.hatenablog.com。
- 发现依据：article-reference · https://namofure.hatenablog.com/entry/2024/12/23/175741; blog-feed · https://namofure.hatenablog.com/feed; blog-archive · https://namofure.hatenablog.com/archive?page=1。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【目次】ポケモン乱数調整 まとめページ

[原文](<https://milk4724.hatenadiary.org/entry/99991231/9999999999>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：9999-12-31T23:59:00+09:00；原站更新时间：2025-11-01T11:09:28+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】第9世代乱数調整のまとめページ

[原文](<https://milk4724.hatenadiary.org/entry/99990109/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：9999-01-09T00:00:00+09:00；原站更新时间：2025-06-26T07:29:35+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】第7世代乱数調整のまとめページ

[原文](<https://milk4724.hatenadiary.org/entry/99990107/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：9999-01-07T00:00:00+09:00；原站更新时间：2024-01-24T20:16:53+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】第5世代乱数調整のまとめページ

[原文](<https://milk4724.hatenadiary.org/entry/99990105/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss; article-reference · https://milk4724.hatenadiary.org/entry/20231205/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240301/00000000。
- 原文发表元数据：9999-01-05T00:00:00+09:00；原站更新时间：2024-08-16T20:40:03+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】ポケモン 第4世代 乱数調整 のまとめページ

[原文](<https://milk4724.hatenadiary.org/entry/99990104/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：9999-01-04T00:00:00+09:00；原站更新时间：2024-11-28T18:57:37+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【ポケモンSV】どうぐプリンター乱数調整ツール(Switch2・スマホ対応)保存用

[原文](<https://milk4724.hatenadiary.org/entry/20260618/1781790669>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2026-06-18T22:51:09+09:00；原站更新时间：2026-06-19T09:42:07+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンDPt・HGSS】第4世代初期seed検索ツール(スマホ対応版)のBU

[原文](<https://milk4724.hatenadiary.org/entry/20260509/1778318229>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2026-05-09T18:17:09+09:00；原站更新时间：2026-05-09T18:17:09+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### テスト【ポケモンBW1】徘徊乱数補助ツール

[原文](<https://milk4724.hatenadiary.org/entry/20260306/1772803045>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2026-03-06T22:17:25+09:00；原站更新时间：2026-03-12T19:08:19+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンHGSS】御三家&徘徊乱数調整ツール

[原文](<https://milk4724.hatenadiary.org/entry/20260219/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1。
- 原文发表元数据：2026-02-19T00:00:00+09:00；原站更新时间：2026-05-05T17:03:33+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### ポケモン ID乱数調整用 周辺ID計算ツール

[原文](<https://milk4724.hatenadiary.org/entry/20250913/1757738998>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2025-09-13T13:49:58+09:00；原站更新时间：2025-09-13T13:49:58+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】ポケモン DPt 霊界の布を乱数調整で回収する

[原文](<https://milk4724.hatenadiary.org/entry/20241128/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2024-11-28T00:00:00+09:00；原站更新时间：2024-11-28T19:08:36+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】DPt 甘い香りのする木 から ゴンベ を出す乱数調整(仕様解説編)

[原文](<https://milk4724.hatenadiary.org/entry/20241013/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2024-10-13T00:00:00+09:00；原站更新时间：2025-06-29T11:54:08+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第4世代乱数】DPt 甘い香りのする木 から ゴンベ を出す乱数調整(実践編)

[原文](<https://milk4724.hatenadiary.org/entry/20241012/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss。
- 原文发表元数据：2024-10-12T00:00:00+09:00；原站更新时间：2024-11-04T13:39:16+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【第5世代乱数】 BW1 孵化乱数(5genSearch使用版②)

[原文](<https://milk4724.hatenadiary.org/entry/20240711/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss; article-reference · https://milk4724.hatenadiary.org/entry/20231205/00000000。
- 原文发表元数据：2024-07-11T00:00:00+09:00；原站更新时间：2026-01-03T16:48:18+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【初心者向け🔰】 ポケモン BW1 孵化乱数(5genSearch使用版①)

[原文](<https://milk4724.hatenadiary.org/entry/20240710/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20231227/00000000; blog-feed · https://d.hatena.ne.jp/milk4724/rss; article-reference · https://milk4724.hatenadiary.org/entry/20231227/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20231205/00000000。
- 原文发表元数据：2024-07-10T00:00:00+09:00；原站更新时间：2026-01-03T16:44:46+09:00。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### BW 徘徊乱数 5genSearchで個体値決定処理の検証

[原文](<https://milk4724.hatenadiary.org/entry/20240525/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-feed · https://milk4724.hatenadiary.org/feed; blog-archive · https://milk4724.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/milk4724/rss; article-reference · https://milk4724.hatenadiary.org/entry/20240215/00000000。
- 原文发表元数据：2024-05-25T00:00:00+09:00；原站更新时间：2026-01-03T16:46:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ID乱数 初期seedまとめ

[原文](<https://milk4724.hatenadiary.org/entry/20240502/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; blog-feed · https://milk4724.hatenadiary.org/feed; article-reference · https://milk4724.hatenadiary.org/entry/20240502/00000000。
- 原文发表元数据：2024-05-02T00:00:00+09:00；原站更新时间：2024-06-15T09:35:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】初心者向け🔰 徘徊乱数の手引書

[原文](<https://milk4724.hatenadiary.org/entry/20240430/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; blog-feed · https://milk4724.hatenadiary.org/feed。
- 原文发表元数据：2024-04-30T00:00:00+09:00；原站更新时间：2024-09-07T11:44:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS 徘徊乱数 ID0-153用 いじっぱり エンテイ

[原文](<https://milk4724.hatenadiary.org/entry/20240429/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; blog-feed · https://milk4724.hatenadiary.org/feed; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240429/00000000。
- 原文发表元数据：2024-04-29T00:00:00+09:00；原站更新时间：2024-09-05T07:26:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS 徘徊乱数 ID0-153用 臆病氷 ライコウ

[原文](<https://milk4724.hatenadiary.org/entry/20240428/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240428/00000000。
- 原文发表元数据：2024-04-28T00:00:00+09:00；原站更新时间：2024-09-25T22:05:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 クチバシティ 徘徊乱数 臆病めざパ地 ラティオス・ラティアス

[原文](<https://milk4724.hatenadiary.org/entry/20240427/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240427/00000000。
- 原文发表元数据：2024-04-27T00:00:00+09:00；原站更新时间：2024-08-31T18:50:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 陽気レックウザ

[原文](<https://milk4724.hatenadiary.org/entry/20240426/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240426/00000000。
- 原文发表元数据：2024-04-26T00:00:00+09:00；原站更新时间：2024-08-26T23:53:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 シントいせき(シント遺跡) 乱数調整 臆病パルキア

[原文](<https://milk4724.hatenadiary.org/entry/20240425/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000。
- 原文发表元数据：2024-04-25T00:00:00+09:00；原站更新时间：2024-08-03T16:52:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 臆病氷ファイヤー

[原文](<https://milk4724.hatenadiary.org/entry/20240423/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240423/00000000。
- 原文发表元数据：2024-04-23T00:00:00+09:00；原站更新时间：2024-10-14T17:33:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 陽気ホウオウ

[原文](<https://milk4724.hatenadiary.org/entry/20240422/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240422/00000000。
- 原文发表元数据：2024-04-22T00:00:00+09:00；原站更新时间：2024-07-28T12:04:43+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 いじっぱりグラードン

[原文](<https://milk4724.hatenadiary.org/entry/20240421/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240421/00000000。
- 原文发表元数据：2024-04-21T00:00:00+09:00；原站更新时间：2024-07-27T20:48:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 穏やか炎フリーザー

[原文](<https://milk4724.hatenadiary.org/entry/20240420/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240420/00000000。
- 原文发表元数据：2024-04-20T00:00:00+09:00；原站更新时间：2024-07-25T18:46:58+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 ひかえめ氷サンダー

[原文](<https://milk4724.hatenadiary.org/entry/20240419/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240419/00000000。
- 原文发表元数据：2024-04-19T00:00:00+09:00；原站更新时间：2024-07-24T08:22:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 穏やか氷サンダー

[原文](<https://milk4724.hatenadiary.org/entry/20240418/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240418/00000000。
- 原文发表元数据：2024-04-18T00:00:00+09:00；原站更新时间：2024-07-17T08:26:28+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン HGSS ID0-153用 固定乱数 おくびょう ミュウツー

[原文](<https://milk4724.hatenadiary.org/entry/20240417/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240417/00000000。
- 原文发表元数据：2024-04-17T00:00:00+09:00；原站更新时间：2024-07-17T08:06:32+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数ようき ミュウツー

[原文](<https://milk4724.hatenadiary.org/entry/20240416/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240416/00000000。
- 原文发表元数据：2024-04-16T00:00:00+09:00；原站更新时间：2025-06-29T11:39:37+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン SV 道具プリンター 乱数調整ツールの導入・使い方

[原文](<https://milk4724.hatenadiary.org/entry/20240411/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240411/00000000。
- 原文发表元数据：2024-04-11T00:00:00+09:00；原站更新时间：2025-06-26T07:30:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数 ひかえめ めざパ電 スイクン

[原文](<https://milk4724.hatenadiary.org/entry/20240408/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240408/00000000。
- 原文发表元数据：2024-04-08T00:00:00+09:00；原站更新时间：2024-07-03T21:48:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数 穏やか めざパ電 スイクン

[原文](<https://milk4724.hatenadiary.org/entry/20240407/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240407/00000000。
- 原文发表元数据：2024-04-07T00:00:00+09:00；原站更新时间：2024-06-28T13:54:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数 図太い めざパ電 スイクン

[原文](<https://milk4724.hatenadiary.org/entry/20240406/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240406/00000000。
- 原文发表元数据：2024-04-06T00:00:00+09:00；原站更新时间：2024-06-18T16:49:12+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】HGSS ID0-153用 固定乱数 臆病めざパ電 スイクン

[原文](<https://milk4724.hatenadiary.org/entry/20240405/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240401/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20240405/00000000。
- 原文发表元数据：2024-04-05T00:00:00+09:00；原站更新时间：2024-06-18T08:27:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ID0-153 初期seedまとめ

[原文](<https://milk4724.hatenadiary.org/entry/20240401/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2; article-reference · https://milk4724.hatenadiary.org/entry/20240502/00000000。
- 原文发表元数据：2024-04-01T00:00:00+09:00；原站更新时间：2024-09-05T07:27:24+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】ポケモンBW BW2 初心者向け🔰 乱数調整環境整備まとめ

[原文](<https://milk4724.hatenadiary.org/entry/20240301/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：blog-archive · https://milk4724.hatenadiary.org/archive?page=2。
- 原文发表元数据：2024-03-01T00:00:00+09:00；原站更新时间：2024-11-04T14:58:19+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】初心者向け🔰 乱数調整環境整備まとめ

[原文](<https://milk4724.hatenadiary.org/entry/20240201/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://milk4724.hatenadiary.org/archive?page=3。
- 原文发表元数据：2024-02-01T00:00:00+09:00；原站更新时间：2025-08-07T12:10:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【速報】BW2乱数解析(随時更新) BW2ツール公開されました

[原文](<https://milk4724.hatenadiary.org/entry/20120624/1340470511>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/BW%20%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; blog-archive · https://milk4724.hatenadiary.org/archive?page=8。
- 原文发表元数据：2012-06-24T00:00:00+09:00；原站更新时间：2023-11-02T10:22:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【目次】ポケモン乱数調整 まとめページ

[原文](<https://milk4724.hatenablog.com/entry/99991231/9999999999>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1。
- 原文发表元数据：9999-12-31T23:59:00+09:00；原站更新时间：2026-11-03T01:16:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【ポケモン】乱数調整する際の参考サイト一覧

[原文](<https://milk4724.hatenablog.com/entry/99991230/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：9999-12-30T00:00:00+09:00；原站更新时间：2026-11-14T13:19:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】ポケモン 第9世代 乱数調整のまとめページ

[原文](<https://milk4724.hatenablog.com/entry/99990109/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：9999-01-09T00:00:00+09:00；原站更新时间：2026-06-19T09:23:20+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】ポケモン 第7世代(SM/USUM) 乱数調整のまとめページ

[原文](<https://milk4724.hatenablog.com/entry/99990107/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：9999-01-07T00:00:00+09:00；原站更新时间：2026-08-30T15:19:53+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】ポケモン 第5世代(BW/BW2) 乱数調整のまとめページ

[原文](<https://milk4724.hatenablog.com/entry/99990105/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20231205/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/20210827/1630075570; article-reference · https://milk4724.hatenablog.com/entry/20260122/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：9999-01-05T00:00:00+09:00；原站更新时间：2026-10-11T14:34:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【目次】ポケモン 第4世代(DPt / HGSS) 乱数調整のまとめページ

[原文](<https://milk4724.hatenablog.com/entry/99990104/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：9999-01-04T00:00:00+09:00；原站更新时间：2026-11-24T01:42:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实；原站使用未来日期，需查明真实发表时间。

- **原站使用未来置顶日期，真实发表日期待核实。**

### 【SEO対策】ポケモン 乱数調整の解説記事が検索で読まれる書き方

[原文](<https://milk4724.hatenablog.com/entry/20260930/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20260930/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-09-30T00:00:00+09:00；原站更新时间：2026-09-06T14:41:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンプラチナ】ポケトレ併用メロボ乱数 せっかち6Vタツベイ

[原文](<https://milk4724.hatenablog.com/entry/20260929/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260920/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260929/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2026-09-29T00:00:00+09:00；原站更新时间：2026-09-26T12:46:24+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】徘徊済み徘徊ポケモンの乱数調整(5genSearch-web使用版)

[原文](<https://milk4724.hatenablog.com/entry/20260910/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20240215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260910/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2026-09-10T00:00:00+09:00；原站更新时间：2026-09-07T22:31:29+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンバンク】サービス終了の影響と終了までにやっておくことまとめ

[原文](<https://milk4724.hatenablog.com/entry/20260814/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260816/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/21/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/10/13/022746; article-reference · https://milk4724.hatenablog.com/entry/20211025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220422/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220514/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220603/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220602/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231218/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260814/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240220/00000000。
- 原文发表元数据：2026-08-14T00:00:00+09:00；原站更新时间：2026-11-06T15:11:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS】 第4世代乱数調整用の質問テンプレート&FAQ

[原文](<https://milk4724.hatenablog.com/entry/20260623/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20260922/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231228/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231207/00000000; article-reference · https://milk4724.hatenablog.com/entry/202400206/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240102/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240103/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240117/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240121/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240127/00000000; article-reference · https://milk4724.hatenablog.com/entry/20111117/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240406/00000000; article-reference · https://milk4724.hatenablog.com/entry/20120414/1334252876; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261108/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20120503/1336053880; article-reference · https://milk4724.hatenablog.com/entry/20120519/1337359121; article-reference · https://milk4724.hatenablog.com/entry/20121014/1350148513; article-reference · https://milk4724.hatenablog.com/entry/20231101/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231217/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261119/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261129/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261221/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261224/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261225/00000000。
- 原文发表元数据：2026-06-23T00:00:00+09:00；原站更新时间：2026-10-25T15:20:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】徘徊乱数用の使用可能初期seedを判別するツール

[原文](<https://milk4724.hatenablog.com/entry/20260526/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20240215/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-05-26T00:00:00+09:00；原站更新时间：2026-05-24T13:39:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS】第4世代乱数調整用 初期seed検索ツール(Web版・スマホ対応版)

[原文](<https://milk4724.hatenablog.com/entry/20260520/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20260520/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261101/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261108/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20261129/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://milk4724.hatenablog.com/entry/20261212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261221/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261219/00000000。
- 原文发表元数据：2026-05-20T00:00:00+09:00；原站更新时间：2026-11-09T09:05:58+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】 ゼクロム・レシラムの固定乱数(初心者向け・スマホ対応・5genSearch-web使用版)

[原文](<https://milk4724.hatenablog.com/entry/20260510/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20260525/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260302/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260306/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260510/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=2。
- 原文发表元数据：2026-05-10T00:00:00+09:00；原站更新时间：2026-07-13T08:34:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン乱数調整用】星菱の色違い判定・ID関連ツール(スマホ版)

[原文](<https://milk4724.hatenablog.com/entry/20260503/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-feed · https://milk4724.hatenablog.com/feed; blog-archive · https://milk4724.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20231217/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-05-03T00:00:00+09:00；原站更新时间：2026-11-21T11:30:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt・HGSS】御三家&徘徊乱数調整ツール(βテスト版)

[原文](<https://milk4724.hatenablog.com/entry/20260401/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20111226/1324626868; article-reference · https://milk4724.hatenablog.com/entry/20231207/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220822/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240117/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240121/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240127/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231214/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240430/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260320/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2026-04-01T00:00:00+09:00；原站更新时间：2026-11-17T12:42:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンHGSS】ウツギ御三家乱数用の初期seed検索ツール

[原文](<https://milk4724.hatenablog.com/entry/20260317/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20231214/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260317/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260320/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2026-03-17T00:00:00+09:00；原站更新时间：2026-03-18T23:13:38+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1/BW2 乱数調整】5genSearch-webの導入(スマホ対応・3DS版)

[原文](<https://milk4724.hatenablog.com/entry/20260306/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20261012/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20260302/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260306/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260910/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2026-03-06T00:00:00+09:00；原站更新时间：2026-08-31T17:07:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】初心者向けの固定乱数 初代DS・DSlite用 SSS4使用版

[原文](<https://milk4724.hatenablog.com/entry/20260305/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2026-03-05T00:00:00+09:00；原站更新时间：2026-03-06T19:59:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1/BW2 乱数調整】5genSearch-webの導入(スマホ対応・初代DS・DSlite版)

[原文](<https://milk4724.hatenablog.com/entry/20260302/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260326/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260525/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260713/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260816/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261012/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20260302/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260306/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260510/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260406/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260910/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2026-03-02T00:00:00+09:00；原站更新时间：2026-08-31T17:08:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター乱数でマスターボール入手用(5連用)｜ズレ調整＆タイマー＆質問テンプレ完備

[原文](<https://milk4724.hatenablog.com/entry/20260201/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260202/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000。
- 原文发表元数据：2026-02-01T00:00:00+09:00；原站更新时间：2026-03-04T17:14:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW2】初心者向け 隠し穴で夢特性のメタモンを入手する乱数調整

[原文](<https://milk4724.hatenablog.com/entry/20260124/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260730/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260122/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-01-24T00:00:00+09:00；原站更新时间：2026-08-11T20:54:21+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン DPt 初心者向けのID乱数調整(初代DS・DSlite用)

[原文](<https://milk4724.hatenablog.com/entry/20260116/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20121013/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220822/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250913/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261119/00000000; article-reference · https://milk4724.hatenablog.com/entry/20261129/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=3; article-reference · https://milk4724.hatenablog.com/entry/20261221/00000000。
- 原文发表元数据：2026-01-16T00:00:00+09:00；原站更新时间：2026-09-22T00:11:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケモン DPt 初心者向けのID乱数調整(3DS用)

[原文](<https://milk4724.hatenablog.com/entry/20260111/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20220822/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250913/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251227/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=3。
- 原文发表元数据：2026-01-11T00:00:00+09:00；原站更新时间：2026-09-22T00:13:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンの乱数調整と生成AI(ChatGPT)の活用

[原文](<https://milk4724.hatenablog.com/entry/20251231/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20251231/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=3。
- 原文发表元数据：2025-12-31T00:00:00+09:00；原站更新时间：2025-12-26T21:18:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDPt/HGSS】ID乱数調整用の起動時間テンプレート(3DS用)

[原文](<https://milk4724.hatenablog.com/entry/20251227/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：blog-archive · https://milk4724.hatenablog.com/archive?page=2; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250913/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251227/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=3。
- 原文发表元数据：2025-12-27T00:00:00+09:00；原站更新时间：2026-01-11T19:38:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン 3値理解度チェックテスト

[原文](<https://milk4724.hatenablog.com/entry/20251111/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260703/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260922/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20251111/00000000; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260305/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999。
- 原文发表元数据：2025-11-11T00:00:00+09:00；原站更新时间：2025-11-14T16:15:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモン 初心者向け🔰の乱数調整についての解説(第4世代編)

[原文](<https://milk4724.hatenablog.com/entry/20250827/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260922/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=3; article-reference · https://milk4724.hatenablog.com/entry/20251215/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251226/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231201/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231202/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220326/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231209/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220822/00000000; article-reference · https://milk4724.hatenablog.com/entry/20130829/00000000; article-reference · https://milk4724.hatenablog.com/entry/20111117/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240429/00000000; article-reference · https://milk4724.hatenablog.com/entry/2021/08/23/155254; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251231/00000000; article-reference · https://milk4724.hatenablog.com/entry/202601025/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260111/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260116/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260320/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260623/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991231/9999999999; article-reference · https://kikuchitakenoko.hatenablog.com/entry/2025/12/15/000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=4。
- 原文发表元数据：2025-08-27T00:00:00+09:00；原站更新时间：2026-10-16T17:41:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】 ポケモン BW1 孵化乱数(5genSearch使用版②)

[原文](<https://milk4724.hatenablog.com/entry/20240711/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260816/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20231205/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240710/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-07-11T00:00:00+09:00；原站更新时间：2026-09-23T00:15:09+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【初心者向け🔰】 ポケモン BW1 孵化乱数(5genSearch使用版①)

[原文](<https://milk4724.hatenablog.com/entry/20240710/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260816/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20231205/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220326/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240711/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-07-10T00:00:00+09:00；原站更新时间：2026-09-23T00:09:21+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】 どうぐプリンター 乱数調整ツールの導入と使い方(PCアプリ版)

[原文](<https://milk4724.hatenablog.com/entry/20240411/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260620/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=4; article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240411/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5。
- 原文发表元数据：2024-04-11T00:00:00+09:00；原站更新时间：2026-06-25T09:54:46+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンSV】道具プリンター乱数の解説と各アイテムの時間一覧リスト(Switch2対応)

[原文](<https://milk4724.hatenablog.com/entry/20240409/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240409/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240411/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240412/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250502/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250503/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260202/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260203/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260207/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990109/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000; article-reference · https://milk4724.hatenablog.com/entry/20251101/00000000。
- 原文发表元数据：2024-04-09T00:00:00+09:00；原站更新时间：2026-11-01T11:55:38+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】ポケモン BW2 隠し穴 出現ポケモンリスト

[原文](<https://milk4724.hatenablog.com/entry/20240213/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260730/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260122/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-02-13T00:00:00+09:00；原站更新时间：2026-08-11T20:51:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW2】 隠し穴乱数 ペラップ入手方法(初心者向け)

[原文](<https://milk4724.hatenablog.com/entry/20240212/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260730/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260122/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-02-12T00:00:00+09:00；原站更新时间：2026-08-11T20:55:20+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1/BW2】SSS4⇌5genSearchの互換性と初期seedの概念について

[原文](<https://milk4724.hatenablog.com/entry/20240125/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260703/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=5; article-reference · https://milk4724.hatenablog.com/entry/20250619/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231231/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240125/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240525/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260605/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=6。
- 原文发表元数据：2024-01-25T00:00:00+09:00；原站更新时间：2026-02-25T17:03:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW2】seedparamsearchを利用したパラメータ特定方法 (3DS用)

[原文](<https://milk4724.hatenablog.com/entry/20240106/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260730/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211108/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240106/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2024-01-06T00:00:00+09:00；原站更新时间：2026-07-05T17:53:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】DPt ポケトレ乱数 いじっぱり5Ｖダンバル

[原文](<https://milk4724.hatenablog.com/entry/202400206/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260920/00000000; article-reference · https://milk4724.hatenablog.com/entry/202400206/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2024-02-06T00:00:00+09:00；原站更新时间：2026-09-21T22:13:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW2】 固定シンボル乱数調整の補助資料 伝説ポケモンの出現場所一覧と注意点まとめ

[原文](<https://milk4724.hatenablog.com/entry/20231008/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20261012/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=7; article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240108/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240301/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2023-10-08T00:00:00+09:00；原站更新时间：2026-07-12T08:06:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第5世代乱数】ポケモンBW1/BW2 オフセット+1の弊害

[原文](<https://milk4724.hatenablog.com/entry/20220930/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260730/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220930/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2022-09-30T00:00:00+09:00；原站更新时间：2026-01-27T14:13:58+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW1】ジャイアントホールで あまいかおり を使う方法

[原文](<https://milk4724.hatenablog.com/entry/20220928/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260713/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220930/00000000; article-reference · https://milk4724.hatenablog.com/entry/20231230/00000000; article-reference · https://milk4724.hatenablog.com/entry/20210827/1630075570; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260530/00000000。
- 原文发表元数据：2022-09-29T00:00:00+09:00；原站更新时间：2026-06-07T14:53:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンBW2】 Timer0安定法併用ライブキャスター乱数

[原文](<https://milk4724.hatenablog.com/entry/20220909/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260703/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250619/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220909/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220930/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/20240108/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2022-09-09T00:00:00+09:00；原站更新时间：2026-07-05T20:54:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### こちら

[原文](<https://milk4724.hatenablog.com/entry/20220505/1651395351>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220501/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### https://milk4724.hatenablog.com/entry/20220326/1648221467

[原文](<https://milk4724.hatenablog.com/entry/20220326/1648221467>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20220501/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220505/00000000。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【ポケモンBW2】seedparamsearchを利用したパラメータ特定方法 (初代DS DSlite用)

[原文](<https://milk4724.hatenablog.com/entry/20211108/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260730/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211108/00000000; article-reference · https://milk4724.hatenablog.com/entry/20211107/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240104/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240106/00000000; article-reference · https://milk4724.hatenablog.com/entry/20240212/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250620/00000000; article-reference · https://milk4724.hatenablog.com/entry/20220918/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260124/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000; article-reference · https://milk4724.hatenablog.com/entry/20260602/00000000。
- 原文发表元数据：2021-11-08T00:00:00+09:00；原站更新时间：2026-07-05T17:53:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【検証】ポケモンBW1海外版Timer0の値の片寄り及び安定化可能であるかについて

[原文](<https://milk4724.hatenablog.com/entry/2021/09/18/172506>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260703/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=8; article-reference · https://milk4724.hatenablog.com/entry/99990105/00000000。
- 原文发表元数据：2021-09-18T00:00:00+09:00；原站更新时间：2026-07-03T12:15:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】テーブル固定ポケトレ併用メロボ乱数 せっかち6Vエレブー

[原文](<https://milk4724.hatenablog.com/entry/2019/09/09/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260920/00000000; article-reference · https://milk4724.hatenablog.com/entry/2019/09/09/00000000; blog-archive · https://milk4724.hatenablog.com/archive?page=9; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2019-09-09T00:00:00+09:00；原站更新时间：2026-09-26T11:11:57+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【第4世代乱数】ポケトレ連鎖乱数 陽気5V色違いダンバル

[原文](<https://milk4724.hatenablog.com/entry/20130218/1350215139>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260920/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000。
- 原文发表元数据：2013-02-18T20:45:39+09:00；原站更新时间：2026-09-23T23:18:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンDP】ポケトレ連鎖乱数 いじっぱり6Vメタモン

[原文](<https://milk4724.hatenablog.com/entry/20121013/00000000>)

- 首次发现：2026-10-16；来源博客：milk4724.hatenablog.com。
- 发现依据：article-reference · https://milk4724.hatenablog.com/entry/20260920/00000000; article-reference · https://milk4724.hatenablog.com/entry/20121013/00000000; article-reference · https://milk4724.hatenablog.com/entry/20250827/00000000; article-reference · https://milk4724.hatenablog.com/entry/99990104/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2012-10-13T00:00:00+09:00；原站更新时间：2026-05-25T21:51:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 日本語版RS単体での任意コード実行

[原文](<https://miga0547.hatenablog.com/entry/2024/12/05/000000>)

- 首次发现：2026-10-16；来源博客：miga0547.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on。
- 原文发表元数据：2024-12-05T00:00:00+09:00；原站更新时间：2026-01-06T03:29:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SVの裏IDを特定する方法 & 過去作でニックネーム変更済みの個体をリネームしてみる

[原文](<https://miga0547.hatenablog.com/entry/2024/01/20/000000>)

- 首次发现：2026-10-16；来源博客：miga0547.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-feed · https://miga0547.hatenablog.com/feed; blog-archive · https://miga0547.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20240918/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000; article-reference · https://milk4724.hatenablog.com/entry/202501010/00000000。
- 原文发表元数据：2024-01-20T00:00:00+09:00；原站更新时间：2024-02-14T23:54:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【剣盾乱数調整】過去作の菱形色違い判定について(おまけ：TRVの求め方)

[原文](<https://larvesta10.hatenablog.com/entry/2020/03/03/005318>)

- 首次发现：2026-10-16；来源博客：larvesta10.hatenablog.com。
- 发现依据：blog-feed · https://larvesta10.hatenablog.com/feed; blog-archive · https://larvesta10.hatenablog.com/archive?page=1; article-reference · https://larvesta10.hatenablog.com/entry/2020/03/03/005318; article-reference · https://milk4724.hatenablog.com/entry/20220326/00000000。
- 原文发表元数据：2020-03-03T00:53:18+09:00；原站更新时间：2020-03-02T15:53:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【剣盾乱数調整】スマホ1つでやる剣盾レイド乱数調整

[原文](<https://larvesta10.hatenablog.com/entry/2020/02/01/184355>)

- 首次发现：2026-10-16；来源博客：larvesta10.hatenablog.com。
- 发现依据：blog-feed · https://larvesta10.hatenablog.com/feed; blog-archive · https://larvesta10.hatenablog.com/archive?page=1; bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on。
- 原文发表元数据：2020-02-01T18:43:55+09:00；原站更新时间：2020-02-01T09:43:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 八世代乱数調整やりたい

[原文](<https://larvesta10.hatenablog.com/entry/2019/12/07/190236>)

- 首次发现：2026-10-16；来源博客：larvesta10.hatenablog.com。
- 发现依据：blog-feed · https://larvesta10.hatenablog.com/feed; blog-archive · https://larvesta10.hatenablog.com/archive?page=1。
- 原文发表元数据：2019-12-07T19:02:36+09:00；原站更新时间：2019-12-07T10:02:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 進化した六世代乱数調整のやり方

[原文](<https://larvesta10.hatenablog.com/entry/2019/10/10/173339>)

- 首次发现：2026-10-16；来源博客：larvesta10.hatenablog.com。
- 发现依据：blog-feed · https://larvesta10.hatenablog.com/feed; blog-archive · https://larvesta10.hatenablog.com/archive?page=1; bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; article-reference · https://e52301147.hatenablog.com/entry/2024/02/09/223006; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2019-10-10T17:33:39+09:00；原站更新时间：2019-10-10T08:33:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【USUM乱数調整】サトピカの乱数調整

[原文](<https://larvesta10.hatenablog.com/entry/2019/10/04/140601>)

- 首次发现：2026-10-16；来源博客：larvesta10.hatenablog.com。
- 发现依据：blog-feed · https://larvesta10.hatenablog.com/feed; blog-archive · https://larvesta10.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/20220603/00000000; article-reference · https://milk4724.hatenadiary.org/entry/20220603/00000000。
- 原文发表元数据：2019-10-04T14:06:01+09:00；原站更新时间：2019-10-04T05:06:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SM固定乱数に関するあれこれ

[原文](<https://kuzuhiko.hatenadiary.org/entry/20170118/1484741255>)

- 首次发现：2026-10-16；来源博客：kuzuhiko.hatenadiary.org。
- 发现依据：blog-feed · https://kuzuhiko.hatenadiary.org/feed; blog-archive · https://kuzuhiko.hatenadiary.org/archive?page=1; blog-archive · https://kuzuhiko.hatenadiary.org/archive?page=2; blog-archive · https://kuzuhiko.hatenadiary.org/archive?page=3; blog-feed · https://d.hatena.ne.jp/kuzuhiko/rss。
- 原文发表元数据：2017-01-18T21:07:35+09:00；原站更新时间：2017-01-18T12:07:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SM孵化乱数

[原文](<https://kuzuhiko.hatenadiary.org/entry/20161221/1482319416>)

- 首次发现：2026-10-16；来源博客：kuzuhiko.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E5%AD%B5%E5%8C%96%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; blog-feed · https://kuzuhiko.hatenadiary.org/feed; blog-archive · https://kuzuhiko.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/kuzuhiko/rss。
- 原文发表元数据：2016-12-21T20:23:36+09:00；原站更新时间：2016-12-21T11:23:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SM孵化乱数に関するあれこれ【12/17追記あり】

[原文](<https://kuzuhiko.hatenadiary.org/entry/20161211/1481472854>)

- 首次发现：2026-10-16；来源博客：kuzuhiko.hatenadiary.org。
- 发现依据：blog-feed · https://kuzuhiko.hatenadiary.org/feed; blog-archive · https://kuzuhiko.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/kuzuhiko/rss。
- 原文发表元数据：2016-12-11T01:14:14+09:00；原站更新时间：2016-12-10T16:14:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### RS孵化乱数の自分なりのメモ

[原文](<https://kuzuhiko.hatenadiary.org/entry/20140401/1396355630>)

- 首次发现：2026-10-16；来源博客：kuzuhiko.hatenadiary.org。
- 发现依据：blog-feed · https://kuzuhiko.hatenadiary.org/feed; blog-archive · https://kuzuhiko.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/kuzuhiko/rss。
- 原文发表元数据：2014-04-01T21:33:50+09:00；原站更新时间：2014-04-01T12:33:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【エメラルド新規勢向け乱数調整講座 #3】令和から始める！対戦環境を整えるための乱数調整 マボロシじま編

[原文](<https://hope3gen.hatenablog.com/entry/2024/11/04/120000>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-feed · https://hope3gen.hatenablog.com/feed; blog-archive · https://hope3gen.hatenablog.com/archive?page=1; article-reference · https://hope3gen.hatenablog.com/entry/2024/11/04/120000。
- 原文发表元数据：2024-11-04T12:00:00+09:00；原站更新时间：2024-11-04T13:32:37+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【エメラルド新規勢向け乱数調整講座 #2.5】令和から始める！対戦環境を整えるための乱数調整 ルネシティのコイキング編

[原文](<https://hope3gen.hatenablog.com/entry/2024/09/09/235900>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-feed · https://hope3gen.hatenablog.com/feed; blog-archive · https://hope3gen.hatenablog.com/archive?page=1; article-reference · https://hope3gen.hatenablog.com/entry/2024/11/04/120000。
- 原文发表元数据：2024-09-09T23:59:00+09:00；原站更新时间：2024-09-09T23:59:01+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【エメラルド新規勢向け乱数調整講座 #1】令和から始める！対戦環境を整えるための乱数調整 メタモン編

[原文](<https://hope3gen.hatenablog.com/entry/2024/08/26/200000>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-feed · https://hope3gen.hatenablog.com/feed; blog-archive · https://hope3gen.hatenablog.com/archive?page=1; article-reference · https://hope3gen.hatenablog.com/entry/2024/09/09/235900; article-reference · https://hope3gen.hatenablog.com/entry/2024/11/04/120000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2024-08-26T20:00:00+09:00；原站更新时间：2024-08-27T10:13:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン3世代】大量発生によって出現するタネボーの乱数調整について

[原文](<https://hope3gen.hatenablog.com/entry/2024/06/04/195802>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-feed · https://hope3gen.hatenablog.com/feed; blog-archive · https://hope3gen.hatenablog.com/archive?page=1; article-reference · https://hope3gen.hatenablog.com/entry/2024/06/04/195802; article-reference · https://hope3gen.hatenablog.com/entry/2026/12/21/000000。
- 原文发表元数据：2024-06-04T19:58:02+09:00；原站更新时间：2024-06-04T19:58:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンXD】ポケモンのステータスを表示した際の乱数消費速度について

[原文](<https://hope3gen.hatenablog.com/entry/2024/02/16/230839>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-archive · https://hope3gen.hatenablog.com/archive?page=2; article-reference · https://hope3gen.hatenablog.com/entry/2024/02/16/230839。
- 原文发表元数据：2024-02-16T23:08:39+09:00；原站更新时间：2024-02-16T23:08:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンXD】トゲピーの乱数調整に成功した話。

[原文](<https://hope3gen.hatenablog.com/entry/2024/01/10/235741>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-archive · https://hope3gen.hatenablog.com/archive?page=2。
- 原文发表元数据：2024-01-10T23:57:41+09:00；原站更新时间：2024-01-11T09:49:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン】絵画Seed 解説

[原文](<https://hope3gen.hatenablog.com/entry/2023/12/28/125319?_gl=1%2Ae842fn%2A_gcl_au%2ANzI0OTYzMjUuMTc1Njk1MDAwMw..>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：article-reference · https://hope3gen.hatenablog.com/entry/2025/09/08/200414。
- 原文发表元数据：2023-12-28T12:53:19+09:00；原站更新时间：2023-12-28T12:57:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン】絵画Seed 解説

[原文](<https://hope3gen.hatenablog.com/entry/2023/12/28/125319>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：article-reference · https://hope3gen.hatenablog.com/entry/2024/09/02/203000。
- 原文发表元数据：2023-12-28T12:53:19+09:00；原站更新时间：2023-12-28T12:57:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン】XDバトル山ジョウト御三家の乱数調整について解説など

[原文](<https://hope3gen.hatenablog.com/entry/2023/12/13/000000>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-archive · https://hope3gen.hatenablog.com/archive?page=2; article-reference · https://hope3gen.hatenablog.com/entry/2023/12/13/000000。
- 原文发表元数据：2023-12-13T00:00:00+09:00；原站更新时间：2023-12-19T08:27:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン】3世代環境における対戦個体調達用の乱数調整の解説 ポケモンXD サイドン/ファイヤー編

[原文](<https://hope3gen.hatenablog.com/entry/2023/12/09/120733>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-archive · https://hope3gen.hatenablog.com/archive?page=2; article-reference · https://hope3gen.hatenablog.com/entry/2023/12/13/000000。
- 原文发表元数据：2023-12-09T12:07:33+09:00；原站更新时间：2023-12-19T08:27:53+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン】XDサンダーの乱数調整に関する補足資料

[原文](<https://hope3gen.hatenablog.com/entry/2023/12/07/234821>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：article-reference · https://hope3gen.hatenablog.com/entry/2023/12/07/234846; blog-archive · https://hope3gen.hatenablog.com/archive?page=2。
- 原文发表元数据：2023-12-07T23:48:21+09:00；原站更新时间：2023-12-19T08:29:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンXDコラム】乱数調整に関わりがちな独自仕様まとめ

[原文](<https://hope3gen.hatenablog.com/entry/2023/12/04/093843>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-archive · https://hope3gen.hatenablog.com/archive?page=2; article-reference · https://hope3gen.hatenablog.com/entry/2023/12/07/234846; article-reference · https://hope3gen.hatenablog.com/entry/2023/12/04/093843。
- 原文发表元数据：2023-12-04T09:38:43+09:00；原站更新时间：2023-12-19T08:29:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンXDコラム】ポケモンXDの乱数調整についてもっと深く知ってみよう

[原文](<https://hope3gen.hatenablog.com/entry/2023/11/27/175410>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-archive · https://hope3gen.hatenablog.com/archive?page=2。
- 原文发表元数据：2023-11-27T17:54:10+09:00；原站更新时间：2023-12-19T08:29:55+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモン】3世代環境における対戦個体調達用の乱数調整の解説 ポケモンコロシアム スイクン編

[原文](<https://hope3gen.hatenablog.com/entry/2023/11/15/014749>)

- 首次发现：2026-10-16；来源博客：hope3gen.hatenablog.com。
- 发现依据：blog-archive · https://hope3gen.hatenablog.com/archive?page=2。
- 原文发表元数据：2023-11-15T01:47:49+09:00；原站更新时间：2023-12-19T08:30:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW 孵化 卵 乱数調整

[原文](<https://honasho5.hatenadiary.org/entry/20101001>)

- 首次发现：2026-10-16；来源博客：honasho5.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/BW%20%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; blog-archive · https://honasho5.hatenadiary.org/archive?page=4。
- 原文发表元数据：2010-10-01T00:00:00+09:00；原站更新时间：2010-09-30T15:00:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンコロシアムで乱数調整をして色違いたくさん捕まえました

[原文](<https://hijikichi.hatenablog.com/entry/2021/01/02/200000>)

- 首次发现：2026-10-16；来源博客：hijikichi.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://hijikichi.hatenablog.com/archive?page=3; article-reference · https://hijikichi.hatenablog.com/entry/2021/03/20/200000。
- 原文发表元数据：2021-01-02T20:00:00+09:00；原站更新时间：2024-03-18T01:49:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Cギアオフ乱数調整【孵化】-20110105再編集

[原文](<https://fuchiaz.hatenadiary.org/entry/20120106/1325756744>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-feed · https://fuchiaz.hatenadiary.org/feed; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/FuchiAz/rss。
- 原文发表元数据：2012-01-06T18:45:44+09:00；原站更新时间：2012-01-06T09:45:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Cギアオフ乱数調整【固定シンボル】-20120105最編集

[原文](<https://fuchiaz.hatenadiary.org/entry/20120105/1325688187>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-feed · https://fuchiaz.hatenadiary.org/feed; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/FuchiAz/rss。
- 原文发表元数据：2012-01-05T23:43:07+09:00；原站更新时间：2012-01-05T14:43:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ｃギアオフ乱数調整【基礎：パラメータ特定】−20120104再編集

[原文](<https://fuchiaz.hatenadiary.org/entry/20120104/1325682850>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-feed · https://fuchiaz.hatenadiary.org/feed; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/FuchiAz/rss。
- 原文发表元数据：2012-01-04T22:14:10+09:00；原站更新时间：2012-01-04T13:14:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ズレあり】配達員乱数調整（ボルトロス・トルネロス etc）

[原文](<https://fuchiaz.hatenadiary.org/entry/20111220/1324318782>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-feed · https://fuchiaz.hatenadiary.org/feed; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=1; blog-feed · https://d.hatena.ne.jp/FuchiAz/rss。
- 原文发表元数据：2011-12-20T03:19:42+09:00；原站更新时间：2011-12-19T18:19:42+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 北米色孵化乱数のなんかあれ

[原文](<https://fuchiaz.hatenadiary.org/entry/20110605/1307283345>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-archive · https://fuchiaz.hatenadiary.org/archive?page=2。
- 原文发表元数据：2011-06-05T23:15:45+09:00；原站更新时间：2011-06-05T14:15:45+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### CギアOFF乱数調整（孵化）-結果の簡易表示について

[原文](<https://fuchiaz.hatenadiary.org/entry/20110601/1306938464>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-archive · https://fuchiaz.hatenadiary.org/archive?page=2。
- 原文发表元数据：2011-06-01T23:27:44+09:00；原站更新时间：2011-06-01T14:27:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ライモンドーム乱数調整 ほか

[原文](<https://fuchiaz.hatenadiary.org/entry/20110527/1306552986>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：blog-archive · https://fuchiaz.hatenadiary.org/archive?page=2。
- 原文发表元数据：2011-05-27T12:23:06+09:00；原站更新时间：2011-05-27T03:23:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 野生ポケモン乱数調整【6Vメタモン】

[原文](<https://fuchiaz.hatenadiary.org/entry/20110211/1297402700>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%20%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=3。
- 原文发表元数据：2011-02-11T14:38:20+09:00；原站更新时间：2011-02-11T05:38:20+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 徘徊ポケモン乱数調整【ボルトロス・トルネロス】

[原文](<https://fuchiaz.hatenadiary.org/entry/20110207/1297089980>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%20%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=3。
- 原文发表元数据：2011-02-07T23:46:20+09:00；原站更新时间：2011-02-07T14:46:20+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 色乱数調整【固定シンボル】

[原文](<https://fuchiaz.hatenadiary.org/entry/20110206/1297088032>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E8%89%B2%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=3。
- 原文发表元数据：2011-02-06T23:13:52+09:00；原站更新时间：2011-02-06T14:13:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ID乱数調整【BW：色乱数用】

[原文](<https://fuchiaz.hatenadiary.org/entry/20110204/1297085914>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/BW%20%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; bookmark-search · https://b.hatena.ne.jp/q/%E8%89%B2%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=3。
- 原文发表元数据：2011-02-04T22:38:34+09:00；原站更新时间：2011-02-04T13:38:34+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW乱数調整まとめ

[原文](<https://fuchiaz.hatenadiary.org/entry/20110109/1294611196>)

- 首次发现：2026-10-16；来源博客：fuchiaz.hatenadiary.org。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/BW%20%E4%B9%B1%E6%95%B0?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; blog-archive · https://fuchiaz.hatenadiary.org/archive?page=4。
- 原文发表元数据：2011-01-09T07:13:16+09:00；原站更新时间：2011-01-08T22:13:16+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【原神】サブアカウントを1週間遊んだ 新規プレイヤー、初心者に必ず役に立つアドバイス

[原文](<https://eruakudiary.hatenablog.com/entry/2021/12/05/210940>)

- 首次发现：2026-10-16；来源博客：eruakudiary.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on。
- 原文发表元数据：2021-12-05T21:09:40+09:00；原站更新时间：2021-12-05T12:09:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 図鑑登録を利用した野生乱数

[原文](<https://e52301147.hatenablog.com/entry/2024/03/02/171104>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-feed · https://e52301147.hatenablog.com/feed; blog-archive · https://e52301147.hatenablog.com/archive?page=1。
- 原文发表元数据：2024-03-02T17:11:04+09:00；原站更新时间：2024-06-13T18:26:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### o3DSでも出来るORAS ID調整

[原文](<https://e52301147.hatenablog.com/entry/2024/02/12/181917>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-feed · https://e52301147.hatenablog.com/feed; blog-archive · https://e52301147.hatenablog.com/archive?page=1。
- 原文发表元数据：2024-02-12T18:19:17+09:00；原站更新时间：2026-03-24T18:15:35+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BDSP捕獲乱数に挑戦してみた

[原文](<https://e52301147.hatenablog.com/entry/2024/01/11/153447>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-feed · https://e52301147.hatenablog.com/feed; blog-archive · https://e52301147.hatenablog.com/archive?page=1。
- 原文发表元数据：2024-01-11T15:34:47+09:00；原站更新时间：2024-03-02T10:54:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 7世代捕獲乱数 改

[原文](<https://e52301147.hatenablog.com/entry/2023/12/28/140015>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-feed · https://e52301147.hatenablog.com/feed; blog-archive · https://e52301147.hatenablog.com/archive?page=1。
- 原文发表元数据：2023-12-28T14:00:15+09:00；原站更新时间：2024-02-12T15:38:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 7世代捕獲乱数に挑戦してみた

[原文](<https://e52301147.hatenablog.com/entry/2023/12/18/000000>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-feed · https://e52301147.hatenablog.com/feed; blog-archive · https://e52301147.hatenablog.com/archive?page=1; article-reference · https://milk4724.hatenablog.com/entry/99990107/00000000; article-reference · https://milk4724.hatenablog.com/entry/99991230/00000000。
- 原文发表元数据：2023-12-18T00:00:00+09:00；原站更新时间：2024-09-06T09:53:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 6genBlinkSearchを使った図鑑ナビ乱数

[原文](<https://e52301147.hatenablog.com/entry/2022/12/13/110843>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：article-reference · https://e52301147.hatenablog.com/entry/2026/05/10/230342; article-reference · https://e52301147.hatenablog.com/entry/2022/12/13/110843。
- 原文发表元数据：2022-12-02T11:08:43+09:00；原站更新时间：2024-02-12T15:56:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### XY野生乱数でTinyMTを制御する

[原文](<https://e52301147.hatenablog.com/entry/2022/09/25/161544>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-archive · https://e52301147.hatenablog.com/archive?page=2。
- 原文发表元数据：2022-09-25T16:15:44+09:00；原站更新时间：2026-09-11T22:45:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 自然エンカウントで野生メソッド2を狙う

[原文](<https://e52301147.hatenablog.com/entry/2021/11/26/220054>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-archive · https://e52301147.hatenablog.com/archive?page=2。
- 原文发表元数据：2021-11-26T22:00:54+09:00；原站更新时间：2024-02-12T16:02:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 初期seedを一定数変化させる4つのキー入力

[原文](<https://e52301147.hatenablog.com/entry/2021/07/24/045517>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-archive · https://e52301147.hatenablog.com/archive?page=2。
- 原文发表元数据：2021-07-24T04:55:17+09:00；原站更新时间：2024-08-03T08:58:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### FRLG乱数(孵化乱数編)

[原文](<https://e52301147.hatenablog.com/entry/2021/04/29/015904>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-archive · https://e52301147.hatenablog.com/archive?page=2。
- 原文发表元数据：2021-04-29T01:59:04+09:00；原站更新时间：2024-02-12T16:08:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### FRLGの特殊な初期seed判別方法

[原文](<https://e52301147.hatenablog.com/entry/2021/02/20/010322>)

- 首次发现：2026-10-16；来源博客：e52301147.hatenablog.com。
- 发现依据：blog-archive · https://e52301147.hatenablog.com/archive?page=2。
- 原文发表元数据：2021-02-20T01:03:22+09:00；原站更新时间：2024-02-12T16:09:23+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンXD】ID調整自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/XDID>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-11-20T00:00:00+09:00；原站更新时间：2026-09-12T00:55:18+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンXD】オオスバメの乱数調整

[原文](<https://dokudenpa.hatenablog.jp/entry/SwellowSearchTool>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=2; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=3; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=4; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=5。
- 原文发表元数据：2025-12-05T23:52:15+09:00；原站更新时间：2026-09-12T00:58:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンコロシアム】スナッチ団アジトに出現するダークポケモンの乱数調整

[原文](<https://dokudenpa.hatenablog.jp/entry/SnagemHideout>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-archive · https://dokudenpa.hatenablog.jp/archive?page=2。
- 原文发表元数据：2024-05-05T00:00:00+09:00；原站更新时间：2026-09-12T00:45:08+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRS】孵化乱数 徹底解説 ＆ 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/RS_EGG_RNG>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-archive · https://dokudenpa.hatenablog.jp/archive?page=2。
- 原文发表元数据：2024-03-16T19:52:46+09:00；原站更新时间：2026-09-12T00:43:15+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRS】絵画あり固定乱数自動化（method4対応）

[原文](<https://dokudenpa.hatenablog.jp/entry/RSPaintRNG>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-08-05T00:00:00+09:00；原站更新时间：2026-09-12T00:51:52+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRS】ID調整自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/RSID>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%20ID%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=2。
- 原文发表元数据：2024-06-28T00:00:00+09:00；原站更新时间：2026-09-12T00:47:23+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRSE】固定・野生乱数自動化 汎用プログラムの紹介

[原文](<https://dokudenpa.hatenablog.jp/entry/RSERNG>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-archive · https://dokudenpa.hatenablog.jp/archive?page=2; article-reference · https://dokudenpa.hatenablog.jp/entry/2024/04/07/203057。
- 原文发表元数据：2024-06-29T00:00:00+09:00；原站更新时间：2026-09-12T00:47:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンRS】method4ラティアスの乱数調整について（自動化利用）

[原文](<https://dokudenpa.hatenablog.jp/entry/Method4Latias>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-08-13T20:39:24+09:00；原站更新时间：2026-09-12T00:52:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】キー入力を考慮した初期Seedリスト（全言語）

[原文](<https://dokudenpa.hatenablog.jp/entry/KeyInput>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-10-17T18:10:07+09:00；原站更新时间：2026-09-12T00:54:33+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】初期Seed集め自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/GetSeed>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-08-06T00:00:00+09:00；原站更新时间：2026-09-12T00:52:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【導入記事】NX Macro Controllerでゲームキューブを自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/GCAutoNX>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：article-reference · https://dokudenpa.hatenablog.jp/entry/FRLG_EGG_RNG; article-reference · https://dokudenpa.hatenablog.jp/entry/GCAutoNX; article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation; article-reference · https://dokudenpa.hatenablog.jp/entry/Abra; article-reference · https://dokudenpa.hatenablog.jp/entry/Feebas; article-reference · https://dokudenpa.hatenablog.jp/entry/Friendship; article-reference · https://dokudenpa.hatenablog.jp/entry/HeartScale; article-reference · https://dokudenpa.hatenablog.jp/entry/LotoID; article-reference · https://dokudenpa.hatenablog.jp/entry/Mushroom; article-reference · https://dokudenpa.hatenablog.jp/entry/Nugget; article-reference · https://dokudenpa.hatenablog.jp/entry/Pokerus; article-reference · https://dokudenpa.hatenablog.jp/entry/PremierBall; article-reference · https://dokudenpa.hatenablog.jp/entry/kazanpaimaster; article-reference · https://dokudenpa.hatenablog.jp/entry/yaseiirogensen; article-reference · https://dokudenpa.hatenablog.jp/entry/PaintSeed。
- 原文发表元数据：2024-08-11T00:00:00+09:00；原站更新时间：2026-09-12T00:52:27+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】固定・野生乱数自動化 汎用プログラムの紹介

[原文](<https://dokudenpa.hatenablog.jp/entry/FRLGRNG>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-08-01T00:00:00+09:00；原站更新时间：2026-09-12T00:51:38+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンFRLG】進化したID調整自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/FRLGID>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-07-30T00:00:00+09:00；原站更新时间：2026-09-12T00:51:29+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンEm】進化したID調整自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/EmTID>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-archive · https://dokudenpa.hatenablog.jp/archive?page=2。
- 原文发表元数据：2024-05-26T20:28:32+09:00；原站更新时间：2026-09-12T00:46:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンコロシアム】ID調整自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/CoID>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-feed · https://dokudenpa.hatenablog.jp/feed; blog-archive · https://dokudenpa.hatenablog.jp/archive?page=1。
- 原文发表元数据：2024-11-11T00:00:00+09:00；原站更新时间：2026-09-12T00:55:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### アゲトセレビィ 乱数調整解説 ＆ 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/AgetoCelebi>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-archive · https://dokudenpa.hatenablog.jp/archive?page=3。
- 原文发表元数据：2022-12-18T00:00:00+09:00；原站更新时间：2026-09-12T00:40:24+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンEm】孵化乱数 徹底解説 & 自動化

[原文](<https://dokudenpa.hatenablog.jp/entry/2024/04/07/203057>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-archive · https://dokudenpa.hatenablog.jp/archive?page=2; article-reference · https://dokudenpa.hatenablog.jp/entry/kazanpaimaster。
- 原文发表元数据：2024-04-07T20:30:57+09:00；原站更新时间：2026-09-12T00:43:43+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【ポケモンEm】乱数調整と自動化を駆使したバトルファクトリーの攻略

[原文](<https://dokudenpa.hatenablog.jp/entry/2024/01/21/183429>)

- 首次发现：2026-10-16；来源博客：dokudenpa.hatenablog.jp。
- 发现依据：blog-archive · https://dokudenpa.hatenablog.jp/archive?page=3; article-reference · https://dokudenpa.hatenablog.jp/entry/Gen3_Automation。
- 原文发表元数据：2024-01-21T18:34:29+09:00；原站更新时间：2026-09-12T00:41:32+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 指振り物拾い続報

[原文](<https://d.hatena.ne.jp/oupo/20100504/1272949556>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://oupo.hatenadiary.com/entry/20100415/1271287693; article-reference · https://d.hatena.ne.jp/oupo/20100415/1271287693。
- 原文发表元数据：2010-05-04T14:05:56+09:00；原站更新时间：2010-05-04T05:05:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 関数が呼ばれたときに呼び出し元アドレスを出力する補助プログラム

[原文](<https://d.hatena.ne.jp/oupo/20100412/1271083728>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/2014/08/08/HGSS%E6%8D%95%E7%8D%B2%E4%B9%B1%E6%95%B0。
- 原文发表元数据：2010-04-12T23:48:48+09:00；原站更新时间：2010-04-12T14:48:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ＦＲＬＧ乱数 ドイツ産 色サファボケンタロス（意地２Ｖ？）

[原文](<https://d.hatena.ne.jp/buster_poke/20131217/1388415058>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/method。
- 原文发表元数据：2013-12-17T23:50:58+09:00；原站更新时间：2013-12-17T14:50:58+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 個体値ズレ

[原文](<https://d.hatena.ne.jp/buster_poke/20130725/1374743834>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/method。
- 原文发表元数据：2013-07-25T18:17:14+09:00；原站更新时间：2013-07-25T09:17:14+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 初期シードズレ（Timerズレ）に関して

[原文](<https://d.hatena.ne.jp/FuchiAz/20110314/1300101840>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://d.hatena.ne.jp/FuchiAz/20120105/1325688187; article-reference · https://d.hatena.ne.jp/FuchiAz/20120106/1325756744; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294650900; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294665049; article-reference · https://fuchiaz.hatenadiary.org/entry/20120105/1325688187; article-reference · https://fuchiaz.hatenadiary.org/entry/20120106/1325756744; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294665049。
- 原文发表元数据：2011-03-14T20:24:00+09:00；原站更新时间：2011-03-14T11:24:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 超初心者向け乱数調整解説

[原文](<https://d.hatena.ne.jp/FuchiAz/20110308/1299522696>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294611196; article-reference · https://d.hatena.ne.jp/FuchiAz/20120104/1325682850; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294655019; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294655019。
- 原文发表元数据：2011-03-08T03:31:36+09:00；原站更新时间：2011-03-07T18:31:36+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 色違い乱数調整【孵化・表裏ID既知→検索の場合】

[原文](<https://d.hatena.ne.jp/FuchiAz/20110202/1296665650>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294611196; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294667514; article-reference · https://d.hatena.ne.jp/FuchiAz/20110206/1297088032; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294667514。
- 原文发表元数据：2011-02-02T01:54:10+09:00；原站更新时间：2011-02-01T16:54:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ボルトロス乱数調整メモ

[原文](<https://d.hatena.ne.jp/FuchiAz/20110125/1295921423>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://d.hatena.ne.jp/FuchiAz/20110207/1297089980。
- 原文发表元数据：2011-01-25T11:10:23+09:00；原站更新时间：2011-01-25T02:10:23+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 色違い乱数調整

[原文](<https://d.hatena.ne.jp/FuchiAz/20110109/1294667514>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294611196; article-reference · https://d.hatena.ne.jp/FuchiAz/20110204/1297085914。
- 原文发表元数据：2011-01-09T22:51:54+09:00；原站更新时间：2011-01-09T13:51:54+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### CギアOFF乱数調整（孵化）

[原文](<https://d.hatena.ne.jp/FuchiAz/20110109/1294665049>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294667514; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294655019; article-reference · https://fuchiaz.hatenadiary.org/entry/20110601/1306938464; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294655019; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294667514。
- 原文发表元数据：2011-01-09T22:10:49+09:00；原站更新时间：2011-01-09T13:10:49+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### サーチ式CギアOFF乱数調整

[原文](<https://d.hatena.ne.jp/FuchiAz/20110109/1294655019>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294667514; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294665049; article-reference · https://d.hatena.ne.jp/FuchiAz/20110206/1297088032; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294665049; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294667514。
- 原文发表元数据：2011-01-09T19:23:39+09:00；原站更新时间：2011-01-09T10:23:39+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### よくある質問

[原文](<https://d.hatena.ne.jp/FuchiAz/20110109/1294650900>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294667514; article-reference · https://d.hatena.ne.jp/FuchiAz/20120104/1325682850; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294655019; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294665049; article-reference · https://d.hatena.ne.jp/FuchiAz/20110314/1300101840; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294655019; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294665049; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294667514。
- 原文发表元数据：2011-01-09T18:15:00+09:00；原站更新时间：2011-01-09T09:15:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ハイリンク乱数調整

[原文](<https://d.hatena.ne.jp/FuchiAz/20110109/1294648910>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294611196。
- 原文发表元数据：2011-01-09T17:41:50+09:00；原站更新时间：2011-01-09T08:41:50+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW乱数調整 用語など

[原文](<https://d.hatena.ne.jp/FuchiAz/20110109/1294612661>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294611196; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294612206; article-reference · https://d.hatena.ne.jp/FuchiAz/20120105/1325688187; article-reference · https://d.hatena.ne.jp/FuchiAz/20110109/1294650900; article-reference · https://fuchiaz.hatenadiary.org/entry/20120105/1325688187; article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294612206。
- 原文发表元数据：2011-01-09T07:37:41+09:00；原站更新时间：2011-01-08T22:37:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 配達員乱数調整

[原文](<https://d.hatena.ne.jp/FuchiAz/20110109/1294612206>)

- 首次发现：2026-10-16；来源博客：d.hatena.ne.jp。
- 发现依据：article-reference · https://fuchiaz.hatenadiary.org/entry/20110109/1294611196。
- 原文发表元数据：2011-01-09T07:30:06+09:00；原站更新时间：2011-01-08T22:30:06+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【SwSh】ポケモン剣盾 レイド乱数調整用ツール SW Seed Calculatorの使い方

[原文](<https://bzl.hatenablog.com/entry/2020/01/05/212130>)

- 首次发现：2026-10-16；来源博客：bzl.hatenablog.com。
- 发现依据：article-reference · https://larvesta10.hatenablog.com/entry/2020/04/01/021029。
- 原文发表元数据：尚未取得；原站更新时间：尚未取得。
- 状态：仅标题线索；语言、主题、作者和日期待核实。

### 【USM限定】5秒でTSVを特定できるツール

[原文](<https://blastoise-x.hatenablog.com/entry/tttsv>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/TID-to-TSV; article-reference · https://milk4724.hatenablog.com/entry/2021/10/13/022746; article-reference · https://milk4724.hatenablog.com/entry/20211113/00000000; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/13/022746。
- 原文发表元数据：2018-03-23T20:00:00+09:00；原站更新时间：2018-03-23T11:01:11+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数調整で遊ぼう

[原文](<https://blastoise-x.hatenablog.com/entry/enjoy-RNG>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1; article-reference · https://buster-poke.hatenablog.com/entry/20171203/1512226107; article-reference · https://mahodoriproject.hatenablog.com/entry/15。
- 原文发表元数据：2017-12-02T00:00:00+09:00；原站更新时间：2017-12-01T15:01:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Ultra Beasts RNG

[原文](<https://blastoise-x.hatenablog.com/entry/Ultra-Beasts-RNG>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1。
- 原文发表元数据：2017-02-10T22:59:31+09:00；原站更新时间：2017-02-10T13:59:31+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【USM対応】トレーナーIDからTSVを求めるツール

[原文](<https://blastoise-x.hatenablog.com/entry/TID-to-TSV>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/SM-shiny-egg; article-reference · https://blastoise-x.hatenablog.com/entry/tttsv。
- 原文发表元数据：2017-09-09T21:00:00+09:00；原站更新时间：2017-09-09T12:00:10+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SM色固定孵化のすすめ

[原文](<https://blastoise-x.hatenablog.com/entry/SM-shiny-egg>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/shiny-egg; article-reference · https://blastoise-x.hatenablog.com/entry/SM-breed; article-reference · https://milk4724.hatenablog.com/entry/2021/10/13/022746; article-reference · https://milk4724.hatenadiary.org/entry/2021/10/13/022746。
- 原文发表元数据：2016-12-07T19:09:22+09:00；原站更新时间：2016-12-07T10:09:22+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SM孵化仕組み検証

[原文](<https://blastoise-x.hatenablog.com/entry/SM-breed>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/shiny-egg; article-reference · https://blastoise-x.hatenablog.com/entry/SM-shiny-egg; article-reference · https://kuzuhiko.hatenadiary.org/entry/20161211/1481472854; article-reference · https://kuzuhiko.hatenadiary.org/entry/20161221/1482319416; article-reference · https://d.hatena.ne.jp/kuzuhiko/20161211/1481472854; article-reference · https://d.hatena.ne.jp/kuzuhiko/20161221/1482319416。
- 原文发表元数据：2016-12-05T22:00:00+09:00；原站更新时间：2016-12-05T13:00:04+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SM乱数調整における初期seed確認方法の提案

[原文](<https://blastoise-x.hatenablog.com/entry/SM-RNG-abuse>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1; article-reference · https://blastoise-x.hatenablog.com/entry/2017/01/29/143804; bookmark-search · https://b.hatena.ne.jp/q/%E5%88%9D%E6%9C%9Fseed?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; article-reference · https://kuzuhiko.hatenadiary.org/entry/20170118/1484741255。
- 原文发表元数据：2017-01-18T12:12:48+09:00；原站更新时间：2017-01-18T03:12:48+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### SM乱数調整用ツール

[原文](<https://blastoise-x.hatenablog.com/entry/SM-RNG-Tool>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1。
- 原文发表元数据：2017-01-26T20:00:00+09:00；原站更新时间：2017-01-26T11:00:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### RNG Guide for VII Gen Stationary Pokemon

[原文](<https://blastoise-x.hatenablog.com/entry/SM-RNG-Guide-forEnglish>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1; article-reference · https://blastoise-x.hatenablog.com/entry/2017/01/29/143804。
- 原文发表元数据：2017-01-30T14:54:05+09:00；原站更新时间：2017-01-30T05:54:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【USM対応】サンムーンID調整

[原文](<https://blastoise-x.hatenablog.com/entry/SM-ID-RNG>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1。
- 原文发表元数据：2017-02-05T18:01:07+09:00；原站更新时间：2017-02-05T09:01:07+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ニドラン系，バルビート・イルミーゼの孵化乱数

[原文](<https://blastoise-x.hatenablog.com/entry/2017/09/02/234902>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1。
- 原文发表元数据：2017-09-02T23:49:02+09:00；原站更新时间：2017-09-02T14:49:02+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ポケモンSM乱数調整について

[原文](<https://blastoise-x.hatenablog.com/entry/2016/12/18/233100>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：bookmark-search · https://b.hatena.ne.jp/q/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%20%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=recent&users=1&date_range=all&safe=on; bookmark-search · https://b.hatena.ne.jp/q/%E3%83%9D%E3%82%B1%E3%83%A2%E3%83%B3%20%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4?mode=rss&target=title&sort=popular&users=1&date_range=all&safe=on; blog-feed · https://blastoise-x.hatenablog.com/feed; blog-archive · https://blastoise-x.hatenablog.com/archive?page=1; article-reference · https://blastoise-x.hatenablog.com/entry/SM-breed; article-reference · https://kuzuhiko.hatenadiary.org/entry/20161221/1482319416; article-reference · https://d.hatena.ne.jp/kuzuhiko/20161221/1482319416。
- 原文发表元数据：2016-12-18T23:31:00+09:00；原站更新时间：2016-12-18T14:31:00+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数調整の略語とか

[原文](<https://blastoise-x.hatenablog.com/entry/2014/10/18/%E4%B9%B1%E6%95%B0%E8%AA%BF%E6%95%B4%E3%81%AE%E7%95%A5%E8%AA%9E%E3%81%A8%E3%81%8B>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=2。
- 原文发表元数据：2014-10-18T22:48:41+09:00；原站更新时间：2014-10-18T13:48:41+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 第5世代乱数調整について

[原文](<https://blastoise-x.hatenablog.com/entry/2014/02/10/031956>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=2。
- 原文发表元数据：2014-02-10T03:19:56+09:00；原站更新时间：2014-02-09T18:19:56+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 今さら感あふれる4GenLCGの性質のあれ

[原文](<https://blastoise-x.hatenablog.com/entry/2014/01/09/165125>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=2。
- 原文发表元数据：2014-01-09T16:51:25+09:00；原站更新时间：2014-01-09T07:51:25+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ホワイトフォレスト野生乱数

[原文](<https://blastoise-x.hatenablog.com/entry/2013/06/13/220544>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=2; article-reference · https://blastoise-x.hatenablog.com/entry/2014/02/10/031956。
- 原文发表元数据：2013-06-13T22:05:44+09:00；原站更新时间：2013-06-13T13:05:44+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### BW Battle RNG

[原文](<https://blastoise-x.hatenablog.com/entry/2013/06/09/021521>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=2。
- 原文发表元数据：2013-06-09T02:15:21+09:00；原站更新时间：2013-06-08T17:15:21+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### ペラップ乱数

[原文](<https://blastoise-x.hatenablog.com/entry/2013/04/03/014951>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/enjoy-RNG; article-reference · https://oupo.hatenadiary.com/entry/20171224/1514041216。
- 原文发表元数据：2013-04-03T01:49:51+09:00；原站更新时间：2013-04-02T16:49:51+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 【忙しい人のための孵化乱数】～ババジジ乱数～

[原文](<https://blastoise-x.hatenablog.com/entry/2013/03/21/125240>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=3。
- 原文发表元数据：2013-03-21T12:52:40+09:00；原站更新时间：2013-03-21T03:52:40+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 新孵化乱数

[原文](<https://blastoise-x.hatenablog.com/entry/2013/02/03/104543>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=3; article-reference · https://blastoise-x.hatenablog.com/entry/2013/03/21/125240。
- 原文发表元数据：2013-02-03T10:45:43+09:00；原站更新时间：2013-02-03T01:45:43+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### 乱数調整補助ツール pokecal

[原文](<https://blastoise-x.hatenablog.com/entry/2013/01/29/231413>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=3。
- 原文发表元数据：2013-01-29T23:14:13+09:00；原站更新时间：2013-01-29T14:14:13+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### おまじないパワー併用野生乱数 実践編

[原文](<https://blastoise-x.hatenablog.com/entry/2013/01/28/000226>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=3。
- 原文发表元数据：2013-01-28T00:02:26+09:00；原站更新时间：2013-01-27T15:02:26+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### おまじないパワー併用野生乱数

[原文](<https://blastoise-x.hatenablog.com/entry/2013/01/28/000105>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：article-reference · https://blastoise-x.hatenablog.com/entry/2014/02/10/031956; blog-archive · https://blastoise-x.hatenablog.com/archive?page=3; article-reference · https://blastoise-x.hatenablog.com/entry/2013/01/28/000226。
- 原文发表元数据：2013-01-28T00:01:05+09:00；原站更新时间：2013-01-27T15:01:05+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

### Lv.1ギャラドスの乱数調整

[原文](<https://blastoise-x.hatenablog.com/entry/2013/01/27/235803>)

- 首次发现：2026-10-16；来源博客：blastoise-x.hatenablog.com。
- 发现依据：blog-archive · https://blastoise-x.hatenablog.com/archive?page=3。
- 原文发表元数据：2013-01-27T23:58:03+09:00；原站更新时间：2013-01-27T14:58:03+09:00。
- 状态：已获取原站正文与日期元数据；语言、相关性与技术结论仍待人工核实。

## 审核规则

1. 打开原文确认宝可梦 RNG 相关性、非中文原文、作者、版本、实机／模拟器条件与发布日期。未来置顶日期不能当作真实发表日期。
2. 检查是否已收录、工具迁移或原作者后续修正；独立撰写中文摘要并指定四级分类。未经授权不发布全文译文。
3. 收录后编辑 data/articles.json；不合适的候选在 discovery_candidates.json 将 review_status 改为 dismissed 并填写 review_note，保留去重记录。
4. 正文指纹不含原文全文，不提供逐字差异；哈希变化只触发复核，不能证明作者修改了技术结论。
