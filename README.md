
## 安装

1. 在游戏内输入 `/xlsettings`，进入 **Experimental（实验性）** 页面，在 **Custom Plugin Repositories（自定义插件仓库）** 中粘贴：

   ```text
   https://raw.githubusercontent.com/XWWANFF/FFXIV-PVPSeriesAutopilot/master/repo.json
   ```

   勾选 **Enabled**，点击 **+** 添加，然后 **Save and Close**。

2. 打开 `/xlplugins` → **All Plugins（全部插件）**，搜索 **PVP Series Autopilot** 并安装。

## 遥测与隐私

遥测默认开启，使用 `/psa telemetry off` 可随时关闭，`/psa telemetry status` 可查看当前状态与上报地址。

- 上报内容：角色名、所在服务器、随机本地安装 ID、会话 ID、插件版本、事件类型与时间、区域 ID、职业 ID、运行/骑乘状态；对局完成时记录战场、对局类型与职业。
- 运行诊断日志：对局结束、出现错误或短时间内累计多条警告，以及手动执行 `/psa telemetry log` 时，会上传插件自身运行日志（`[PSA]` 日志）的统计摘要和脱敏后的日志行；单行中的 Windows 用户目录会替换为 `<home>`，自己的角色名会替换为 `<self>`。
- 不会采集：账号 ID / ContentId、聊天内容、背包物品、截图或键鼠记录，也不读取 Dalamud 主日志或其他插件的日志。插件不单独上报坐标轨迹，但诊断日志行可能包含寻路目标与位置相关的坐标文本。
- 默认地址：`https://pvp-series-telemetry.xwwanff.workers.dev/v1/ingest`，请求带时间戳 HMAC 签名；看板数据由服务端 Token 保护。
