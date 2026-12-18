# 旅遊 App（GitHub Pages）

三人（浣熊、蕭、君）旅遊行程與記帳的單頁網站，網址：https://chen0890210-dotcom.github.io/travel/

## 檔案
- `index.html`：整個網站（HTML + CSS + JS 都在這一個檔），沒有建置步驟，改完 push 就會由 GitHub Pages 發布。
- `sw.js`：Service Worker，離線快取網站與字體、Firebase SDK。改了快取清單、或改了圖檔／字型這類「有快取就不再連網」的檔案內容（例如換圖）時，要把 `VERSION` 加一才會更新。跨網站的圖片（手繪、動態風格）是不透明回應，不快取。
- `manifest.webmanifest`、`icon-*.png`：加到主畫面用的 App 設定與圖示。

## index.html 裡的重點區塊（用搜尋找）
- `const DAYS = `：北海道 10 天行程資料（每天的 items、stay、note）。
- `/* world map */`、`renderWorld`：首頁地圖與插圖；`/* ===== team animation ===== */`：三人走路與飛機動畫。
- `/* ===== trip backgrounds ===== */`：各旅程背景插畫與選單插畫。
- `const TRIPS = [`：旅程清單（名稱、起訖日期 `start`／`end`、`links`、`views`）。**首頁（`#home`，也是網址沒有 hash 時的預設頁）和選單都由日期自動排序分層**：進行中 → 即將出發（越快出發越上面）→ 已結束（沉到最下層），不用手動調整。新增旅程要加在這裡，在 `show()` 的路由加上 hash，並補 `TRIP_ART`／`TRIP_THEME`（首頁卡片插圖與背景主題）。
- 路由：`#home` 首頁；北海道 `#overview`、`#cost`、`#day1`–`#day10`；石垣島 `#ishigaki`、`#ig1`–`#ig8`。每日頁共用 `renderDay(d, cfg)`，北海道用 `HK`、石垣島用 `IG`。
- `IG_DAYS`、`IG_PACK`、`renderIslandMap`：石垣島目前是空白骨架（每天「待安排」），補行程就改 `IG_DAYS` 的 `items`／`stay`；**石垣島還沒有記帳本**，記帳（`TRIP_ID`、Firestore 規則）只屬於北海道，不要動。
- `/* ===== ledger ===== */`：記帳、分攤（平均或自訂金額）、日幣/台幣分開計與結算、匯率（手動輸入即存並同步，或按「改用網路最新匯率」）。
- `FIREBASE_CONFIG`、`TRIP_ID`：記帳同步用的 Firestore 設定；資料在 `trips/{TRIP_ID}/expenses`，共用匯率在 `trips/{TRIP_ID}/meta/rate`。Firebase SDK 版本寫在 `connectFirebase()` 的 `FB` 網址裡，只在第一次進「錢錢」頁才載入。

## 規則
- 介面文字一律繁體中文。
- 保持單檔、不加建置工具；外部只用 Google Fonts、Firebase SDK（gstatic）、匯率 API。
- 「手繪」「動態」兩種插畫風格刻意保留，圖片直接從第三方伺服器載入：`blogger.googleusercontent.com`（いらすとや）與 `fonts.gstatic.com/s/e/notoemoji`（Noto Emoji）。這是允許的外部連線；這兩個來源的圖片是不透明回應，`sw.js` 刻意不快取，新增其他外部圖片來源時也照此處理。授權說明放在 `CREDITS.md`。
- Firestore 安全規則（完整內容在 README）只開放 `expenses` 和 `meta/rate`，並限制欄位與型別；記帳資料新增或改名欄位時，要同步改規則的 `hasOnly([...])`。新旅程若要新帳本，也要同步更新 Firebase 主控台的規則。
- 文字顏色用 `--rose-t`／`--sage-t`／`--mustard-t`（已加深，對比度 ≥ 4.5:1），不要直接用 `--rose` 等原色當小字顏色。
- 改完先在本機用瀏覽器開 `index.html` 測試（記帳在本機會因 Firebase 網域限制而改存手機），再 commit / push。
