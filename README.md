# 2026-codex

班級工具與 Codex 教學工具工作區。

## 目前狀態

- 已初始化 Git repository
- 已加入基本專案設定
- 已連接 Firebase 專案：`my-teaching-tools-f80c0`
- 已建立 Obsidian 專案駕駛艙：`2026-codex/專案工作流程.md`
- 已安裝 Codex 全域流程：`startup-sync`、`shutdown-sync`、`project-init-sync`
- GitHub repo：`https://github.com/runningisfun/2026-codex`
- GitHub Pages：使用 `main` 分支 `/docs`

## 工作模式

- 開始工作時說「開工」：讀取 `AGENTS.md`、Obsidian 駕駛艙，並檢查 Git 狀態。
- 結束工作時說「收工」：整理本次更動、更新 Obsidian 駕駛艙，必要時 commit / push。
- 新工具開發前先確認是否會使用 Firebase、GitHub Pages 或其它部署目標。

## 主要檔案

- `AGENTS.md`：Codex 專案規則與路徑
- `firebase.json`：Firebase 專案設定
- `firestore.rules`：Firestore 安全規則
- `.firebaserc`：Firebase 預設專案
- `docs/notes.md`：專案筆記與決策紀錄
- `docs/index.html`：GitHub Pages 首頁

## 建議下一步

請指定第一個班級工具，例如：

- 即時文字雲
- 課堂投票工具
- 小組抽籤工具
- 學生回饋表單
- 計分板或排行榜

## 安全原則

- 不提交 `.env`、API key、token、密碼或 Firebase Admin 憑證。
- 學生資料只存座號與班級代號，不存真名。
- 前端 Firebase config 可以公開；管理員憑證不可公開。
