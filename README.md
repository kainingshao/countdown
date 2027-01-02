# 发言倒计时

60 秒 / 90 秒 / 2 分钟倒计时，点时长或“重置”立即开始计时，可暂停。时间到后语音播报“时间到，请总结发言”。

话筒默认开启（在“设置”里可关闭）：播报结束后现场安静 3 秒，自动重新开始。话筒只测音量，不录音、不上传。

线上地址：https://countdown.play8.workers.dev

## 部署

合并到 `main` 后由 GitHub Actions 自动发布（需要仓库密钥 `CLOUDFLARE_API_TOKEN`）。手动部署：

    npx wrangler@4 deploy
