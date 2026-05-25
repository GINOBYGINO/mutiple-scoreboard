# 多人記分板

純前端靜態網頁：2–20 人、自訂名稱與頭像、即時排名（含並列）、淘汰與復活、分數線／名次線輔助對照。資料儲存在瀏覽器 **localStorage**（鍵：`scoreboard-v1`）。

## 免建置：單一 HTML（上傳即可用）

已內建於 **[`docs/index.html`](docs/index.html)**（同一套邏輯與 `scoreboard-v1` 相容，無需 `npm run build`）。

| 做法 | GitHub Pages 設定 |
|------|---------------------|
| **A. 與本專案一併推送** | **Settings → Pages**：Source 選 **Deploy from a branch**，Branch 選 **`main`**，資料夾選 **`/docs`**。網址為 `https://<帳號>.github.io/<倉庫名>/`（首頁即 `docs/index.html`）。 |
| **B. 只放一個檔案** | 將 `docs/index.html` 複製為 **`index.html`** 後放到新倉庫**根目錄**；Pages 選 **`main`** + **`/(root)`**。 |

單檔沒有子路徑資源問題，不必設定 `vite.config.ts` 的 `base`。

## 線上預覽（GitHub Pages — Vite 建置版）

若儲存庫名稱為 `多人記分板`，且已啟用 Pages 指向 `gh-pages` 分支，網址通常為：

`https://<你的帳號>.github.io/多人記分板/`

若儲存庫名稱不同，請修改 [`vite.config.ts`](vite.config.ts) 內的 `GITHUB_PAGES_BASE`（需以 `/` 開頭與結尾），與 GitHub 上的專案路徑一致，否則會出現資源 404。

## 本機開發

```bash
npm install
npm run dev
```

建置：

```bash
npm run build
npm run preview
```

模擬 GitHub Pages 子路徑建置（與 CI 相同）：

```bash
# Linux / macOS
GITHUB_PAGES=true npm run build

# Windows PowerShell
$env:GITHUB_PAGES='true'; npm run build
```

## 部署到 GitHub Pages

1. 將專案推送到 GitHub，預設分支為 `main`。
2. 確認 [`vite.config.ts`](vite.config.ts) 的 `GITHUB_PAGES_BASE` 與儲存庫名稱一致。
3. 在 GitHub 專案 **Settings → Pages**：
   - **Source** 選擇 **Deploy from a branch**
   - **Branch** 選 `gh-pages` / `/(root)`
4. 推送至 `main` 時，會由 [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) 自動執行 `npm ci`、`npm run build`（含 `GITHUB_PAGES=true`），並以 `peaceiris/actions-gh-pages` 發佈到 `gh-pages` 分支。

首次若未出現網站，請確認 Actions 是否成功、Pages 是否已改為讀取 `gh-pages`。

## 功能說明

| 功能 | 說明 |
|------|------|
| 人數 | 預設 4 人；最少 2、最多 20（含已淘汰）。 |
| 名稱 | 可留空，畫面會顯示「玩家 N」（依列表順序）。 |
| 頭像 | Emoji、上傳圖片（自動壓縮，約 ≤200KB）、或彩色首字母。 |
| 分數 | `+1`／`−1`／直接輸入（可負分）。 |
| 排名 | 僅未淘汰者參與；同分同名次（如 1、1、3）。 |
| 淘汰／復活 | 淘汰者移至下方灰階區，可一鍵復活。 |
| 分數線 | 於「分數圖」區拖曳橘色水平線；達標者（分數 ≥ 線）顯示綠框提示。 |
| 名次線 | 於榜單列間拖曳；前 N 名內顯示綠框（與分數線並用時須同時滿足兩條規則才視為達標）。 |
| 重置 | 標題列「重置全部」可清空並還原 4 位新玩家。 |

### 輔助線與「達標」規則

- **僅分數線**：分數 ≥ 分數線即達標。  
- **僅名次線**：名次 ≤ 設定的前 N 名即達標。  
- **兩者皆開**：需**同時**滿足分數線與名次線條件，列背景才會以綠框標示（較嚴格、便於篩選「又高分又居前段」）。

## 技術棧

- [Vite](https://vite.dev/) + [React](https://react.dev/) + TypeScript  
- [Tailwind CSS](https://tailwindcss.com/) v3  

## 授權

MIT（若需其他授權請自行調整。）
