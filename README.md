# ⏱️ ACG & J-POP 倒數站

專為台灣與日本動漫展會、Cosplay 活動及 J-POP 演唱會打造的即時倒數網站，支援跨時區換算、RSS 情報自動過濾、Google 帳號雲端同步與 PWA 離線瀏覽。

🔗 **線上網址**：https://joshroy980701-cloud.github.io/otaku-countdown/

---

## ✨ 主要功能

- **雙領域分類與即時倒數**：整合 **動漫・Cosplay** 與 **J-POP 公演** 兩大分類，頂端自動鎖定並顯示距離最近一場活動的精確秒數倒數。
- **台日跨時區即時切換**：一鍵切換 **當地時間**、**台灣 (UTC+8)** 與 **日本 (UTC+9)**，自動換算開演時刻並顯示目標時區的即時時鐘。
- **RSS 情報自動抓取與過濾**：
  - 內建巴哈姆特 GNN 與日本 Natalie（音楽／コミック）訂閱源，自動解析新聞內的日期、時間與場館。
  - 內建關鍵字過濾器，自動排除已過期活動、手遊改版維護、電競及非日系偶像新聞，並清除標題尾端的媒體名稱後綴。
- **Google 帳號雲端同步**：透過 Google OAuth 登入，將自訂場次、隱藏清單與訂閱源設定加密備份至個人 Google Drive 隱藏空間（`appDataFolder`），同時提供免登入 Base64 備份碼。
- **行事曆與地圖整合**：每張活動卡片皆支援一鍵下載 `.ics` 行事曆檔、開啟 Google Maps 場館導航與前往官方情報頁面。
- **PWA 離線瀏覽與自訂字體**：支援加入手機主畫面作為獨立 App 使用，斷網時仍可讀取快取場次與自訂字體。

---

## 📁 專案檔案結構

```text
otaku-countdown/
├── index.html      # 網站主程式（UI 介面、倒數計時、RSS 解析、Google 雲端同步）
├── sw.js           # Service Worker 離線快取腳本
├── manifest.json   # PWA 應用程式設定檔
├── icon-512.png    # 網站圖示與手機主畫面捷徑圖示
├── custom.ttf      # 自訂字體檔（選用，與 index.html 同層級即可自動套用）
├── events.json     # 遠端靜態場次清單（選用）
└── README.md       # 專案說明文件
```

---

## 🔐 Google 帳號雲端同步設定

若要在新裝置或新專案啟用 Google 帳號同步功能，請至 [Google Cloud Console](https://console.cloud.google.com/) 完成以下設定：

1. **啟用 API**：前往 **「API 和服務」→「程式庫」**，搜尋並啟用 **Google Drive API**。
2. **設定授權來源**：前往 **「憑證」→「建立憑證」→「OAuth 用戶端 ID」**（應用程式類型選 **網頁應用程式**），在 **「已授權的 JavaScript 來源」** 加入：
   ```text
   [https://joshroy980701-cloud.github.io](https://joshroy980701-cloud.github.io)
   ```
3. **加入測試使用者**：前往 **「OAuth 同意畫面」→「目標對象 (Audience)」**，在 **「測試使用者 (Test users)」** 新增允許登入的 Gmail 帳號並儲存。
4. **綁定網站**：開啟網站右上角 **「Google 同步」**，貼上取得之 Client ID 即可登入並進行雲端備份與還原。

---

## 📡 訂閱源與公開試算表格式

點擊網站右上角 **「RSS」** 可自訂訂閱清單，或貼上發佈為網路的 Google 試算表 CSV 連結（第一列為標題列，系統從第二列開始讀取）：

```csv
活動名稱,分類,階段標籤,ISO時間,場館,城市,官方連結
CWT-74《台北場》,anime,首日開場,2026-12-12T10:30:00+08:00,國立臺灣大學綜合體育館,台北,[https://www.comicworld.com.tw/](https://www.comicworld.com.tw/)
YOASOBI 台北演唱會,jpop,首日開演,2027-01-09T18:00:00+08:00,臺北大巨蛋 Taipei Dome,台北,[https://www.yoasobi-music.jp/](https://www.yoasobi-music.jp/)
```

- **分類代碼**：填入 `anime`（動漫・Cosplay）或 `jpop`（J-POP 公演）。
- **ISO 時間格式**：台灣時間請加上 `+08:00`，日本時間請加上 `+09:00`。

---

## 🔤 更換自訂字體

1. 將字體檔重新命名為 **`custom.ttf`** 並上傳至專案根目錄。
2. 若更新字體後手機畫面未立即變化，更新 `sw.js` 中的快取版本號（例如 `acg-countdown-v6`）並重新整理網頁即可。