# 发言倒计时

60 秒 / 90 秒 / 2 分钟倒计时，可暂停、重置。时间到后语音播报“时间到，请总结发言”。

线上地址：https://countdown.play8.workers.dev

## 部署

合并到 `main` 后由 GitHub Actions 自动发布（需要仓库密钥 `CLOUDFLARE_API_TOKEN`）。手动部署：

    npx wrangler@4 deploy
