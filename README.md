# 知念 MindTrace

一款私密思考日记。写下真实的念头，让每一次反省都留下痕迹。

在线体验（GitHub Pages）：https://davi2026-agi.github.io/mindtrace/

备用入口：https://4mbhp3dzvwdts.doubao.link/app/app_17m2md2cquc

## 它是什么

不是打卡工具，也不是待办清单。它只做一件事：给你一个安静、加密、不会评判的地方，把此刻脑子里真正在转的东西写下来，然后过一段时间回看它如何变化。

## 核心功能

- **五处反思空间**：海滩 · 潮汐、云海 · 破晓、森林 · 光隙、瀑布 · 水声、星夜 · 长夜。每处有自己的实景画面、叩问句、心境词与配色，空间会自动带出对应的心境与主题。
- **身临其境**：轻点画面进入全屏沉浸，实景照片缓慢推进（Ken Burns），滚动与轻拖产生视差，可开启 WebAudio 合成的环境声（浪、风、林、水、夜）。
- **私密存储**：本地优先，可选口令加密（PBKDF2-SHA256 250,000 次派生 + AES-GCM），密钥只存在这台设备上，服务端不接收任何正文。
- **今日叩问**：按空间轮换的每日提问，避免对着空白输入框发呆。
- **成长轨迹**：连续记录天数、累计篇数、周目标、热力图，逐列点亮。
- **回顾**：近 30 天回顾与年度回顾，按心境与主题聚拢你写过的句子。
- **档案**：全文搜索、标签筛选、收藏、回收站（软删除可恢复）、Markdown 导出、整库备份与还原。
- **语音与 PDF**：浏览器语音输入（Web Speech），一键打印为 PDF。
- **苹果式动效**：渐显入场、数字滚动、底部 Dock 随选中项滑动、保存时的轻微脉冲反馈，均使用 transform/opacity 与统一缓动曲线。

## 技术说明

单文件应用：`src/index.html` 内含全部 HTML、CSS 与 JavaScript，无构建步骤、无外部依赖、无后端。

- 存储：`localStorage`（键 `mt-v1`），加密后写入
- 加密：Web Crypto API，PBKDF2 派生 + AES-GCM 加解密，口令不落盘
- 动效：IntersectionObserver 渐显 + CSS 过渡，`prefers-reduced-motion` 下自动降级
- 声音：WebAudio 噪声源 + 低通滤波 + LFO 调制，运行时合成，无音频文件
- 图片：`src/assets/` 下的实景摄影，随仓库一起分发

## 运行

直接用浏览器打开 `src/index.html` 即可，无需安装。

线上版本由 `.github/workflows/pages.yml` 部署：推送到 `main` 后自动把 `src/` 发布到 GitHub Pages。

如需打包成 App（Capacitor）：

```bash
npm install
npx cap sync
npx cap open android
```

## 目录

```
src/index.html     应用本体（单文件）
src/assets/        五张实景摄影
scripts/           构建与检查脚本
tests/             自动化测试
capacitor.config.json
```

## 隐私

正文加密保存在浏览器本地。清空浏览器数据或忘记口令，内容无法找回——这是设计的一部分，不是缺陷。
