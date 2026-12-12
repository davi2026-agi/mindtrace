# 知念 MindTrace

本仓库包含本地优先的思考日记 Android MVP。默认不上传私密记录。

## Android APK
GitHub Actions 中运行 `Build Android APK` 工作流。构建完成后下载 `MindTrace-Android-APK` artifact，解压得到 `app-debug.apk`。

## 隐私与限制
当前为本地单机 MVP：密码经 PBKDF2 派生 AES-GCM 密钥，记录加密后保存在本机浏览器存储。忘记密码无法恢复，请保管加密备份。当前不含账号、云同步、公开广场、支付或提现功能。Debug APK 用于测试安装，不是 Google Play 正式签名包。
