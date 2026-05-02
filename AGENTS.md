# 2026-codex — AGENTS.md

## 專案入口

專案名稱：2026-codex
專案用途：班級工具與 Codex 教學工具工作區
主要工作目錄：/Users/zhangjiaxi/Library/CloudStorage/GoogleDrive-runningisfun999@gmail.com/我的雲端硬碟/2026 codex
GitHub repo：https://github.com/runningisfun/2026-codex
預設 branch：main

## Obsidian 對應筆記

Obsidian vault：/Users/zhangjiaxi/Library/CloudStorage/GoogleDrive-runningisfun999@gmail.com/我的雲端硬碟/Secondbrain
專案駕駛艙：2026-codex/專案工作流程.md
收工時優先更新：2026-codex/專案工作流程.md

> 注意：專案駕駛艙是 Obsidian vault 裡的一篇筆記，不是工作資料夾裡的 Markdown 檔。

## 工作桌 + 三個家

- 工作桌：/Users/zhangjiaxi/Library/CloudStorage/GoogleDrive-runningisfun999@gmail.com/我的雲端硬碟/2026 codex
- GitHub：https://github.com/runningisfun/2026-codex
- Obsidian：/Users/zhangjiaxi/Library/CloudStorage/GoogleDrive-runningisfun999@gmail.com/我的雲端硬碟/Secondbrain + 2026-codex/專案工作流程.md
- Firebase：my-teaching-tools-f80c0

## 同步規則

開工時：
- 使用 `startup-sync` 流程
- 讀本檔
- 讀 Obsidian 駕駛艙
- 檢查 Git 狀態
- 不自動 pull / commit / push

收工時：
- 使用 `shutdown-sync` 流程
- 更新 Obsidian 駕駛艙
- 如規則、路徑、專案邊界改變才更新本檔
- 需要時 commit + push GitHub

新專案初始化時：
- 使用 `project-init-sync` 流程

## 主要檔案

入口檔：待建立
設定檔：firebase.json、firestore.rules、.firebaserc、.editorconfig
部署位置：GitHub Pages（main 分支 `/docs`）

## 安全規則

- 不要把每日進度寫進 AGENTS.md
- 不要自動納入無關 git 變更
- 不要把 API key、token、密碼寫進 repo
- 不要儲存學生姓名；正式資料只用座號與班級代號
- Firebase Admin 憑證不可 commit
