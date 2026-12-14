# 简账 2.0

## 更新到现有 GitHub Pages
1. 先在 iPhone 当前简账里进入「预算与设置」→「备份 JSON」，保存备份。
2. 在电脑解压本 ZIP。
3. 打开原来的 GitHub 仓库 `simple-ledger`，进入 Code → Add file → Upload files。
4. 上传本 ZIP 解压后的全部内容，覆盖仓库中同名文件（index.html、manifest.webmanifest、sw.js、icons）。不要删除仓库，不要新建仓库，不要改变 Pages 域名。
5. Commit changes，等待 GitHub Pages 部署完成。
6. 在 iPhone Safari 打开原网址并刷新；若仍显示旧版，完全关闭桌面简账后重新打开，必要时 Safari 刷新。

## 功能与限制
- 语音识别：使用浏览器 Web Speech API，依赖 iOS Safari / 系统权限与语言支持；不支持时可用系统键盘听写或文字输入。
- 截图识别：使用 Tesseract.js CDN + chi_sim/eng OCR，首次需要联网下载识别组件和语言模型；识别结果必须人工确认。图片默认在浏览器本机处理。
- 固定账单：每次打开应用时检查本月到期项目并补记，同一固定项目同一天不会重复生成；不是后台推送。
- 消费分析：本地规则统计，不是云端大模型建议。
- 账单仍保存在浏览器 localStorage。保持原站点域名不变通常可保留旧账单；升级前请先导出 JSON 备份。
