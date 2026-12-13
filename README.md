# DSH Channel Plugins Catalog

干净脱敏的 DSH 陪伴底座通道接入插件发布源，供 `dsh-companion` 面板「连接 → 平台 → 接入插件商店」直接抓取清单并校验 SHA-256 一键下载。

## 通道更新

六个通道统一限制为回环地址访问，拒绝跨站请求。B 站、抖音修复长轮询提前结束，知乎等支持立即返回。小黑盒兼容通用通道令牌，并减少日志中的请求参数。

新增百度贴吧通道，配合陪伴插件 m133 及以上版本。安装后请先按随包说明在独立 Python 3.11+ 环境执行 `python -m pip install -r requirements.txt`，将 `DSH_TIEBA_PYTHON` 设为该环境的 Python 绝对路径。在宿主启用插件并重启后，从「连接 → 平台 → 贴吧 → 管理」进入。未登录也可阅读。仅通过本机或可信 HTTPS 面板验证自己的账号。默认只读，允许角色公开回复前请先确认所在吧的规则。

## 当前收录插件

- **B 站接入通道（dsh-channel-bilibili）** (`dsh-channel-bilibili@0.1.10`) — B 站接入通道：登录、私信轮询、直播弹幕，通过本地 HTTP 把消息交给消费者插件（不内置人格、不判断、不起 agent）
- **微信接入通道（dsh-channel-wechat）** (`dsh-channel-wechat@0.1.1`) — 微信真实账号接入通道：多后端纯协议适配器（WeChatPadPro / agent-wechat，预留 gewechat / onebot11-bridge），通过本地回环 HTTP 把消息交给消费者插件（零人设、零记忆、零回复判断、零主动日程）
- **知乎接入通道（dsh-channel-zhihu）** (`dsh-channel-zhihu@0.1.1`) — 知乎接入通道：扫码登录、评论/通知轮询、私信收发，通过本地 HTTP 把消息交给消费者插件（不内置人格、不判断、不起 agent）
- **小黑盒接入通道（dsh-channel-xiaoheihe）** (`dsh-channel-xiaoheihe@0.1.1`) — 小黑盒真实个人账号接入通道：Cookie/可选扫码登录、轻重分离轮询、消息收发与只读动态/帖子原子接口，通过本地回环 HTTP 交付给 dsh-companion（零人设、零记忆、零回复决策）
- **抖音接入通道（dsh-channel-douyin）** (`dsh-channel-douyin@0.1.1`) — 抖音接入通道：扫码/短信登录、私信与群聊收发，通过本地 HTTP 把消息交给消费者插件（不内置人格、不判断、不起 agent）
- **百度贴吧接入通道（dsh-channel-tieba）** (`dsh-channel-tieba@0.1.0`) — 按吧名或主题浏览公开帖子，验证后接收回复和提及。默认只读，可开启手动回帖或新提及回复。另需 Python 3.11+ 及随包说明中的依赖。
