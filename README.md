# DSH Channel Plugins Catalog

干净脱敏的 DSH 陪伴底座通道接入插件发布源，供 `dsh-companion` 面板「连接 → 平台 → 接入插件商店」直接抓取清单并校验 SHA-256 一键下载。

## 当前收录插件

- **B 站接入通道（dsh-channel-bilibili）** (`dsh-channel-bilibili@0.1.8`) — B 站接入通道：登录、私信轮询、直播弹幕，通过本地 HTTP 把消息交给消费者插件（不内置人格、不判断、不起 agent）
- **微信接入通道（dsh-channel-wechat）** (`dsh-channel-wechat@0.1.0`) — 微信真实账号接入通道：多后端纯协议适配器（WeChatPadPro / agent-wechat，预留 gewechat / onebot11-bridge），通过本地回环 HTTP 把消息交给消费者插件（零人设、零记忆、零回复判断、零主动日程）
- **知乎接入通道（dsh-channel-zhihu）** (`dsh-channel-zhihu@0.1.0`) — 知乎接入通道：扫码登录、评论/通知轮询、私信收发，通过本地 HTTP 把消息交给消费者插件（不内置人格、不判断、不起 agent）
- **小黑盒接入通道（dsh-channel-xiaoheihe）** (`dsh-channel-xiaoheihe@0.1.0`) — 小黑盒真实个人账号接入通道：Cookie/可选扫码登录、轻重分离轮询、消息收发与只读动态/帖子原子接口，通过本地回环 HTTP 交付给 dsh-companion（零人设、零记忆、零回复决策）
- **抖音接入通道（dsh-channel-douyin）** (`dsh-channel-douyin@0.1.0`) — 抖音接入通道：扫码/短信登录、私信与群聊收发，通过本地 HTTP 把消息交给消费者插件（不内置人格、不判断、不起 agent）
