# Telegram 双向聊天 Bot（增强版）

把私聊你 bot 的人，按人分话题转发到一个管理员话题群；你在话题里回复，
bot 自动转发给对方。带答题验证防营销号，适合个人客服 / 朋友私聊中转。

基于 [jikssha/telegram_private_chatbot](https://github.com/jikssha/telegram_private_chatbot)
（MIT License）修改，保留原作者版权声明。

## 增强内容

- **引用上下文**：对方引用回复时，话题里先出现「↩️ 他引用了：原文」；引用图片/视频/文件时把媒体本身复制过去（带引用片段也发媒体，复制失败自动重试并按 file_id 重发）。话题里的普通消息不会误报引用——只有真的手动引用时才发引用上下文
- **转发前内容门**：陌生人带链接/`t.me/`/`@引流账号`/营销词的消息不进话题群、直接封禁（先发正常话再甩链接也拦，话题一并删除）；朋友名单走 `FRIEND_USERNAMES` 变量豁免
- **验证防试错**：动态随机算术题（无固定题库），答错立即作废并锁定，防营销号逐个点选项
- **编辑同步**：对方编辑消息后，话题里补一条「✏️ 他编辑了消息，现在是：…」
- **Webhook 密钥校验**：没有正确密钥的请求一律拒绝，防伪造更新
- **`//` 内部备注**：话题里以 `//` 开头的话不转发给对方
- **命令更宽容**：支持 `/ban@你的bot名`；新增 `/help`
- **省 KV 写入**：已验证用户跳过限速；验证有效期 180 天；话题探测降频

## 一键部署

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/benjojovip-bot/telegram-private-chatbot-plus)

## 部署后配置（5 步）

1. **建 bot**：Telegram 找 @BotFather `/newbot`，拿到 bot token。
2. **建话题群**：建一个群，开启 Topics（话题），把 bot 拉进去并设为管理员，
   至少给「管理话题」和「删除消息」权限。记下群 ID（-100 开头，
   可用 @userinfobot 或把群消息转发给 @getidsbot 查看）。
3. **绑 KV**：Cloudflare 后台 → 你的 Worker → Settings → Bindings →
   Add → KV namespace，变量名 `TOPIC_MAP`，新建一个命名空间绑定。
4. **加环境变量**：Worker → Settings → Variables and Secrets，添加：
   - `BOT_TOKEN`：bot token（选 Secret 类型）
   - `SUPERGROUP_ID`：话题群 ID
   - `WEBHOOK_SECRET`：自己生成的随机字符串（选 Secret 类型，必填；
     本地跑 `openssl rand -hex 24` 生成）
   - `FRIEND_USERNAMES`（可选）：朋友 username 逗号分隔，名单内发链接不拦截；无 username 的朋友用 `FRIEND_NAMES` 按显示名填，同样逗号分隔
   - `ADMIN_IDS`（可选）：管理员 Telegram ID，多个用逗号分隔
5. **绑 webhook**：浏览器打开（尖括号换成你的值，不要保留尖括号）：

   `https://api.telegram.org/bot<TOKEN>/setWebhook?url=https://<你的Worker地址>/&secret_token=<WEBHOOK_SECRET>`

   返回 `{"ok":true,...,"description":"Webhook was set"}` 即成功。

## 使用

- 陌生人私聊 bot 先答一道验证题，通过后消息进话题群，一人一个话题。
- 在话题里直接打字回复，对方收到的是 bot 转发的消息。
- 命令：`/ban` 封禁、`/unban` 解封、`/close` 关闭对话、`/open` 恢复、
  `/trust` 永久信任、`/reset` 重置验证、`/info` 用户信息、
  `/cleanup` 清理失效话题、`/help` 命令清单。
- `//` 开头 = 内部备注，只留在话题里。

## 安全说明

- 不要把 bot token、`WEBHOOK_SECRET` 写进代码或提交到仓库；
  只放在 Cloudflare 的 Secret 变量里。本仓库代码不含任何密钥。
- Webhook 密钥必填：没设 `WEBHOOK_SECRET` 时 Worker 拒绝处理所有请求。
- 话题群请设为私有，只拉你信任的管理员；群管理员在话题里发的话
  都会转发给对应用户（`//` 备注除外）。
- 对方删除消息不会同步到话题（Bot API 不通知删除事件）。
- Worker 日志会记录用户 ID 等运行信息，介意的话在 Cloudflare 后台关掉日志。

## License

MIT。原项目 Copyright (c) 2025 Vaghr，本增强版沿用同一许可证，
见 [LICENSE](LICENSE)。
