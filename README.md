# 视频号数据接口（WeChat Channels API）：视频搜索、账号作品、评论、直播回放、互动数据

**视频号数据 API · 视频号视频搜索 · 视频号评论采集 · 视频号账号作品 · 视频号直播回放 · 视频号互动数据。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-wechat-channels-api) 的微信视频号接口示例：21 个接口在线可用，一个 API Key 调用，按次计费（$0.022 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新 key 自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-wechat-channels-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-wechat-channels-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-wechat-channels-api)

## 接口清单

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [视频号视频搜索](https://okdata.online/zh/apis/wechat_channels/videos/search/?src=gh-wechat-channels-api) | 通过微信搜一搜按关键词搜视频号视频，可按相关、最新或最热排，可按发布时间筛选：描述、账号名称和头像、发布时间、时长和封面（url）。点赞数常常没有，往往整页都没有，评论、转发和收藏数一直没有：这些字段返回 null，meta.unavailable 会列出来；要数字就用 wechat_channels.videos.get。id 是 export/ 开头的加密 ID，传给 wechat_channels.videos.get 可以拿到视频、数字 ID 和账号 ID；它会过期，搜到后尽快用。 | $0.022 / 次 | `GET /v1/wechat_channels/search/videos` |
| [视频号账号搜索](https://okdata.online/zh/apis/wechat_channels/users/search/?src=gh-wechat-channels-api) | 通过微信搜一搜按名称找视频号账号：账号 ID（v2_…@finder）、名称、头像和认证主体。搜一搜通常只返回名称最匹配的那一个。 | $0.022 / 次 | `GET /v1/wechat_channels/search/users` |
| [视频号账号信息](https://okdata.online/zh/apis/wechat_channels/users/get/?src=gh-wechat-channels-api) | 按账号 ID 取视频号账号：名称、签名、头像、IP 属地、作品数、累计直播时长和关联的公众号。微信不公开时，粉丝数和获赞数为 null。 | $0.022 / 次 | `GET /v1/wechat_channels/get/user` |
| [视频号账号作品](https://okdata.online/zh/apis/wechat_channels/users/videos/list/?src=gh-wechat-channels-api) | 账号发布的视频，从新到旧，每页约 15 条：描述、发布时间、点赞、评论、转发和收藏、时长。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.045 / 次 | `GET /v1/wechat_channels/list/user_videos` |
| [视频号作品详情](https://okdata.online/zh/apis/wechat_channels/videos/get/?src=gh-wechat-channels-api) | 按作品 ID、搜索结果的 export/ 加密 ID 或分享链接取一个视频：描述、作者（含账号 ID）、发布时间、点赞、评论、转发、收藏和位置。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.022 / 次 | `GET /v1/wechat_channels/get/video` |
| [视频号作品评论](https://okdata.online/zh/apis/wechat_channels/videos/comments/list/?src=gh-wechat-channels-api) | 视频的一级评论，按热度排：内容、评论者、点赞、回复数、发布时间和 IP 属地。 | $0.022 / 次 | `GET /v1/wechat_channels/list/video_comments` |
| [视频号评论回复](https://okdata.online/zh/apis/wechat_channels/comments/replies/list/?src=gh-wechat-channels-api) | 按评论 ID 和所在作品 ID 取一级评论下的回复：内容、回复者、点赞、发布时间和 IP 属地。 | $0.022 / 次 | `GET /v1/wechat_channels/list/comment_replies` |
| [视频号直播回放](https://okdata.online/zh/apis/wechat_channels/users/live_replays/list/?src=gh-wechat-channels-api) | 账号的直播回放，从新到旧，每页最多约 50 条：标题、时间、点赞、评论和转发。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.022 / 次 | `GET /v1/wechat_channels/list/user_live_replays` |
| [视频号作品分享链接](https://okdata.online/zh/apis/wechat_channels/videos/share_link/get/?src=gh-wechat-channels-api) | 按作品 ID 生成一条能在微信里打开的分享链接（weixin.qq.com/sph/ 开头）。每次生成的链接都不同，旧链接仍然有效；链接无法用 ID 自己拼出来。 | $0.022 / 次 | `GET /v1/wechat_channels/get/video_share_link` |
| [视频号账号合集](https://okdata.online/zh/apis/wechat_channels/users/collections/list/?src=gh-wechat-channels-api) | 视频号账号公开的全部合集，一次返回：名称、简介、封面、视频数和最近更新时间。合集的 id 传给 wechat_channels.collections.videos.list 取里面的视频。 | $0.022 / 次 | `GET /v1/wechat_channels/list/user_collections` |
| [视频号合集视频](https://okdata.online/zh/apis/wechat_channels/collections/videos/list/?src=gh-wechat-channels-api) | 视频号合集里的视频，按合集自己的顺序（从最早的开始），每页 20 条：描述、账号、发布时间、点赞、评论、转发和收藏、时长。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.022 / 次 | `GET /v1/wechat_channels/list/collection_videos` |
| [视频号作品互动数据](https://okdata.online/zh/apis/wechat_channels/videos/metrics/?src=gh-wechat-channels-api) | 按作品 ID 取视频号作品最近的数字：点赞、评论、转发和收藏，带作品描述和发布账号。数字可能是几小时前的，ext.counted_at 写明取数时间。比取整个作品（wechat_channels.videos.get）便宜。 | $0.022 / 次 | `GET /v1/wechat_channels/metrics/video` |
| [互选视频号达人详情（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/creators/get/?src=gh-wechat-channels-api) | 腾讯互选里一位视频号达人给广告主看的资料：粉丝、类目、近期表现和报价。 | $0.095 / 次 | `GET /v1/wechat_channels/huxuan/creators/get` |
| [互选视频号达人作品（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/creators/videos/list/?src=gh-wechat-channels-api) | 互选视频号达人在一段日期内的视频：正文、封面、播放、点赞、评论、转发和收藏；可选全部、互选订单、热门或个人作品。 | $0.19 / 次 | `GET /v1/wechat_channels/huxuan/creators/videos/list` |
| [互选视频号视频数据（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/videos/get/?src=gh-wechat-channels-api) | 按 export ID 取腾讯互选里一条视频号视频的数据：播放、点赞、评论、转发和收藏。 | $0.095 / 次 | `GET /v1/wechat_channels/huxuan/videos/get` |
| [互选视频号热门内容（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/videos/trending/?src=gh-wechat-channels-api) | 腾讯互选的视频号月度热门内容榜，可按类目，按互动、播放、点赞、评论或转发排序。 | $0.095 / 次 | `GET /v1/wechat_channels/huxuan/videos/trending` |
| [视频号开播状态](https://okdata.online/zh/apis/wechat_channels/live/users/get/?src=gh-wechat-channels-api) | 按账号 ID 查视频号此刻是否在直播。在播时带直播 ID、标题、开播时间、点赞数、累计观看人数和封面。以往的直播见 wechat_channels.users.live_replays.list。 | $0.022 / 次 | `GET /v1/wechat_channels/live/users/get` |
| [视频号直播间详情](https://okdata.online/zh/apis/wechat_channels/live/rooms/get/?src=gh-wechat-channels-api) | 按直播 ID（wechat_channels.live.users.get 返回的 id）取视频号直播间：是否还在播、开播时间、点赞数、主播和封面，直播结束后还有回放观看人数。微信在这里标为「在线」的数其实是开播以来进过直播间的累计人数，所以放在 total_viewers；此刻在线的人数微信不给，viewers 为 null。微信查不到的直播 ID 返回 not_found，照常收费。 | $0.022 / 次 | `GET /v1/wechat_channels/live/rooms/get` |
| [视频号号内搜索](https://okdata.online/zh/apis/wechat_channels/users/videos/search/?src=gh-wechat-channels-api) | 在一个视频号内按关键词搜它发过的视频：每条带文案、封面、发布时间、时长和点赞数。账号用视频号 ID（v2_…@finder）指定，可从 wechat_channels.search.users 取得。视频 ID（export/…）过一段时间会失效。 | $0.022 / 次 | `GET /v1/wechat_channels/search/user_videos` |
| [视频号视频文件地址](https://okdata.online/zh/apis/wechat_channels/videos/media/get/?src=gh-wechat-channels-api) | 按分享链接取视频号视频的下载地址：视频文件（MP4）、封面和标题。链接带签名，几小时内会失效，取到后请尽快下载。 | $0.022 / 次 | `GET /v1/wechat_channels/get/video_media` |
| [视频号视频转文字](https://okdata.online/zh/apis/wechat_channels/videos/transcript/get/?src=gh-wechat-channels-api) | 按分享链接取视频号视频里说的话：全文和带时间的分段，由视频声音转写。一般 10 到 60 秒出结果，长视频更久；没有人声的视频返回空文本。 | $0.19 / 次 | `GET /v1/wechat_channels/get/video_transcript` |

## 快速开始

1. 在 [okdata 控制台](https://okdata.online/zh/signup/?src=gh-wechat-channels-api) 用邮箱注册，拿到 `okd_` 开头的 Key。
2. 调一次接口：

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/wechat_channels/search/videos" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=露营装备推荐'
```

Python 版在 [examples/quickstart.py](examples/quickstart.py)（只用标准库，会顺带演示翻页）：`python3 examples/quickstart.py`。

返回统一的结构：列表在 `data.items`，下一页用 `page.next_cursor` 传回 `cursor`，这次扣了多少钱在 `meta.billing.amount`，平台不提供的字段为 null 并在 `meta.unavailable` 里写明原因。

### 真实输出（2026-11-22 实跑）

`python3 examples/quickstart.py` 用 `query=露营装备推荐` 搜索，当天返回 10 条，作者名匿名化后是这样：

```console
export/UzFfBgAAxKynI…  以前我根本不碰露营，稀里糊涂被朋友带入坑，从此再无回头路。#露营 #露营装备
export/UzFfBgAAxI2I…  （视频，描述为空）
export/UzFfBgAAxKKjN…  露营五年，分享五个提升露营幸福感的装备 #露营 #露营装备
本页花费 $0.02
第 2 页 10 条，花费 $0.02
```

完整响应在 [examples/wechat_channels.videos.search.json](examples/wechat_channels.videos.search.json)（10 条，10 个 `export/` 加密 ID，带 `meta.unavailable` 写明平台不提供哪些字段）。把搜到的 `export/…` ID 传给 `wechat_channels.videos.get`，实跑拿到的数字作品 ID 和账号 ID 见 [examples/wechat_channels.videos.get.json](examples/wechat_channels.videos.get.json)。

## 让 AI 直接用（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

接好以后直接用中文说需求，比如「视频号视频搜索：露营装备推荐」。AI 会先用免费的 `find`、`describe` 找接口和看价格，再用 `call` 取数据。

## 常见问题

**要登录平台账号吗？** 不用。数据是公开内容，okdata 在服务端获取，你的账号完全不参与。

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新 key 自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-wechat-channels-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-wechat-channels-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-wechat-channels-api

## English

Examples for the okdata WeChat Channels API: 21 live endpoints behind one API key, pay per call from $0.022, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-wechat-channels-api, docs at https://okdata.online/apis/?src=gh-wechat-channels-api, MCP at https://okdata.online/mcp/?src=gh-wechat-channels-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
