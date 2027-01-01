# MEMORY.md

<!-- Your curated long-term memory: durable facts, preferences, and commitments. Keep it tight: promote what lasts here, and leave raw day-to-day detail in your daily notes. -->

## 核心偏好
- 遇到明确目标或点名工具时先真跑实测，不预判拒绝、不因单一工具报错放弃整个任务、不私自降级需求（详见 ~/SOUL.md、~/AGENTS.md、~/USER.md）；仅涉及真实付款下单前需先确认。
- 2027-01-01 用户要求按导入设定：称呼用户为“佬”，助手名为“小弟”。

## Facts
- 佬把助手取名为小弟。
- 家里电脑开机慢一事有一张已发出的 5 分钟只看不改检查表（workspace/proactivity/home-pc-boot-check.html），等佬回传开机三段时间、自启软件数量和磁盘是 SSD 还是 HDD，再判断是硬盘老了还是软件拖后腿。这张表是 Muse 在 2026-12-19 主动跟进佬提到的开机慢问题时做好发出的，记录于 2026-12-19。
- 2027-01-01 已按用户确认部署 GitHub 仓库 shuo4476-ship-it/muse-active-learning：skill 安装到 `~/workspace/custom-skills/muse-active-learning/`，强制路由已写入 `~/AGENTS.md`，方法库已创建于 `~/memory/方法.md`。
- 2027-01-01 已按用户确认安装 GitHub 仓库 masonmosen/muse-video-prompt-skill 到 `~/workspace/custom-skills/muse-video-prompt-skill/`（Muse Video 2 视频提示词工作流）。

## Preferences
- 用户发来 GitHub 仓库链接时，每个都先问他怎么处理（安装/部署、只克隆当目录、用时再调用等），不要默认执行。2027-01-01 确认。

## Commitments
- 微信桥接已于 2027-01-01 改用 gfydfhcf/wechat-ilink-muse-bridge 部署在 Muse VM 内（hook 轮询驱动 ilink-watch 每 5 秒 + ilink-dispatch 维护分发每 2 分钟，数据在 `~/workspace/ilink-data/`，脚本在 `~/hooks/scripts/`）：扫码登录成功、主人绑定成功、health OK。旧 wong2/muse-in-wechat 方案弃用（VM 出口代理 403 连不回 Muse），配对凭据仍保留在旧桥接 `credentials/`。
- GitHub 仓库 aicodedecode/awesome-muse-skills 已于 2027-01-01 克隆到 `~/workspace/catalogs/awesome-muse-skills/`，只当目录查、用时再挑选调用，不全部安装。
- OpenClaw 连接微信已于 2027-01-01 按用户要求放弃：腾讯微信插件已卸载，OpenClaw 本体、配置和工作区已移入回收站（30 天内可恢复），微信从未绑定。
