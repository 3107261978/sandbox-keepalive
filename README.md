# sandbox-keepalive

用 GitHub Actions 的定时任务，从**云端**每 10 分钟访问一次沙箱的公网入口。

## 为什么需要它
沙箱（WorkBuddy/CloudStudio 空间）在长时间无外部访问或会话重挂载时会被平台回收。
容器内部的保活脚本只能"防止被回收"，一旦容器真的被回收，内部一切都会停止——
此时**只有外部访问**才有可能把沙箱重新拉起。

## 配置
- 默认目标：`https://a8b2a2c08494ed4d4.app.workbuddy.host/login`
- 想改目标：仓库 Settings → Secrets and variables → Actions → Variables 新建
  `WAKE_TARGETS`，值用逗号分隔可填多个地址。

## 注意
- GitHub 定时任务最短间隔 5 分钟，高峰期可能延迟几分钟到十几分钟。
- **仓库连续 60 天无提交活动时，GitHub 会自动停用定时任务**（届时手动触发一次或随便提交一次即可恢复）。
- 日志：仓库 Actions → sandbox-keepalive → 最新一次运行。
