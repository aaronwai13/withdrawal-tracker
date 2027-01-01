# Withdrawal Tracker

一個手機優先嘅靜態 PWA，用嚟追蹤 每年撳錢額度。資料儲存在 Firebase Realtime Database，未登入用戶可讀取，授權 Google 帳號可新增、編輯同刪除記錄。

## Files

- `index.html`: UI、樣式同 app logic
- `manifest.json`: PWA manifest
- `sw.js`: service worker 同快取策略
- `icon.svg`: icon 原稿，方便之後改字或改色
- `icon-192.png`: PWA / Android 基本 icon
- `apple-touch-icon.png`: iPhone / iPad 加到主畫面 icon

## App Config

以下常數寫喺 `index.html`：

- `TOTAL`: 全年額度，現時係 `100000`
- 2027 年起，鼻孔同小刘各自享有全年額度，兩人沿用同一套讀寫權限。
- 每年使用 `records_YYYY`。新記錄編號以 `bikung_` 或 `liu_` 開頭，無前綴嘅舊記錄歸鼻孔。2026 年維持單一清單。
- 只可編輯當年記錄。請更新所有裝置，以免舊版合併顯示兩人記錄。

## Firebase

App 直接使用 Firebase CDN SDK，唔需要 build step 或 `npm install`。

需要對應嘅 Firebase project：

- Authentication: Google Sign-In
- Realtime Database: 儲存記錄

注意：

- 前端白名單只係 UI 層控制
- 真正寫入限制要靠 Firebase Security Rules

## Local Use

因為係純靜態 app，直接用任何簡單 static server 已經得，例如：

```bash
python3 -m http.server 8000
```

之後開 `http://localhost:8000`。

## Deploy

可直接部署去任何靜態 hosting，例如 Firebase Hosting、Netlify 或 GitHub Pages。

## Notes

- 保持零 build step
- 優先延續單頁原生 HTML/CSS/JS 結構
- custom PWA icon 採用白底、`額` 字，並保留 `icon.svg`、`icon-192.png`、`apple-touch-icon.png`
- 如果之後再明顯加功能，先考慮按 guideline 拆 `app.js`
