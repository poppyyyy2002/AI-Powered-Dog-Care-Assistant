![AI-Powered Dog Care Assistant Cover](cover.svg)

# AI-Powered Dog Care Assistant (Dog Profile Pro)

一款結合 **AI 獸醫小幫手、健康追蹤、日常行程管理與狗狗身分證產生器** 的行動優先雙語（English / 繁體中文）毛孩照護 Web App。  
從單頁小工具出發，歷經多輪 UI/UX 重構與功能迭代，打造出零框架、輕量、高質感且可直接部署於 GitHub Pages 的完整作品。

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=github&logoColor=white)

> **Live Demo**：[https://poppyyyy2002.github.io/AI-Powered-Dog-Care-Assistant/](https://poppyyyy2002.github.io/AI-Powered-Dog-Care-Assistant/)  
> **Repository**：[https://github.com/poppyyyy2002/AI-Powered-Dog-Care-Assistant](https://github.com/poppyyyy2002/AI-Powered-Dog-Care-Assistant)

---

## 專案簡介

現代飼主在照顧狗狗時，往往需要在備忘錄、行事曆、相簿與搜尋引擎之間來回切換。**AI-Powered Dog Care Assistant** 將「**每日情緒打卡、體重／便便／疫苗追蹤、看診紀錄、花費與作息管理、AI 個人化照護建議、防走失身分證**」整合進一個直覺、療癒且免安裝的單頁應用中。

---

## 核心功能（5 大分頁架構）

### 1. Home／主頁
- **多隻狗狗快速切換**：支援新增、切換與刪除多隻毛孩檔案，資料彼此獨立保存。
- **原創 6 隻情緒小角色打卡**：點選「開心／爆衝／驚喜／愛玩／發呆／撒嬌」即可記錄當日心情，並即時更新下方 **本週 7 天心情條列**。
- **即時飲水量與熱量計算**：依體重、年齡與活動量以靜止能量需求（RER）公式自動計算每日建議值。
- **Doggy Mood Quiz**：內建 `0–100` 共 **101 筆不重複雙語結果**，支援數字輸入與隨機滾動抽籤動畫。
- **互動狗狗主視覺**：支援滑鼠磁吸微動、點擊隨機飄出粉彩自繪小圖示與對話泡泡。

### 2. AI Vet／AI 建議
- **毛孩基本資料與進度條**：含品種（10 種常見犬種）、年齡、體型、活動量、體重與自由備註；填寫完成 `5/5` 後**自動收合為精簡摘要**，方便回訪者直接向 AI 提問。
- **AI 個人化照護建議與追問聊天室**：串接 **Cloudflare Workers + Gemini AI**，整合狗狗條件與飼主描述生成建議，並支援多輪上下文追問。
- **重點照護速覽**：自動將建議去蕪存菁，分為「優先留意（Warnings）」與「日常要點（Checklist）」，搭配內嵌人類年齡換算膠囊與展開／收合設計。

### 3. Health／健康
- **總覽月曆與 9 種分類篩選**：支援 `全部／心情／體重／便便／疫苗／看醫生／照護／花費／看診日記` 單排橫向篩選，`全部` 模式採俐落灰階標記，點選任一日期即可檢視當天所有紀錄。
- **體重狀態橫幅與 2×2 KPI 總覽**：搭配原創**搖尾巴灰色小狗＋體重計墊**動畫插畫，點擊 KPI 卡片可直接跳轉對應功能頁。
- **體重趨勢追蹤**：動態繪製 SVG 折線趨勢圖與最新體重變化膠囊。
- **疫苗與照護倒數提醒**：支援疫苗、驅蟲、洗澡、潔牙、健檢等週期設定，自動顯示到期／逾期倒數並可一鍵標記「今天完成」。
- **便便形狀與顏色追蹤器**：提供 **5 種自繪便便形狀 SVG** 與 **6 種顏色圓點**（圖示即時同步著色）並附帶健康提醒。
- **看診日記與醫療檢查紀錄**：記錄診所、檢查項目與診斷備註，支援上傳 **圖片或 PDF 報告**（上限 1.5 MB），清單內可直接預覽縮圖或下載。
- **AI 健康趨勢分析**：統整近期體重、照護提醒與便便紀錄交由 AI 產生暖心摘要。

### 4. Life／日常
- **每日作息表（Checklist + 行程表海報）**：
  - 支援 **6 色分類標籤**（吃飯／散步／吃藥／玩耍／休息／其他）與每日打勾重置。
  - 內建 **幼犬／成犬／熟齡犬** 三組一鍵範例範本。
  - 透過 HTML5 Canvas 即時繪製**手帳風直式每日行程表**（含空白手寫勾選框與主人聯絡資訊），支援 **`存成圖片 (PNG)`** 與專用 **`@media print` 列印排版**。
- **花費紀錄**：依分類（飼料零食／醫療看診／美容洗澡／日用品／其他）追蹤日常支出，自動計算本月總花費。

### 5. ID Card／身分證
- **共用主人聯絡資訊**：所有狗狗共用同一份主人姓名、電話與地址，只需填寫一次即可同步顯示於每張身分證。
- **純白質感卡片設計**：搭配 6 隻原創小角色、自由填寫年齡、短介紹與照片上傳等比例裁切（`cover`）；未上傳照片時顯示同款**灰色垂耳小狗頭**向量插畫。
- **手機友善存相簿**：整合 **Web Share API（`navigator.share`）**，在 iOS Safari / Android Chrome 可直接儲存影像至相簿；於不支援原生分享的內建瀏覽器（如 LINE／IG）則提供長按預覽視窗作為備援。

---

## 技術架構

| 類別 | 使用技術 |
| --- | --- |
| **前端** | HTML5、CSS3（RWD / `@media print` / CSS Keyframes）、Vanilla JavaScript（ES6+） |
| **視覺與繪圖** | 自繪 Inline SVG 圖示與動態角色、HTML5 Canvas API（身分證／行程表 PNG 匯出） |
| **AI 串接** | Cloudflare Workers（無伺服器安全代理）+ Google Gemini AI（`gemini-3.5-flash-lite`） |
| **資料儲存** | Browser `localStorage`（多隻狗狗隔離儲存、共用主人資料、舊版資料自動遷移） |
| **行動匯出** | Web Share API（`files` 分享至相簿）＋ Blob URL 下載＋長按預覽 Modal |
| **部署** | GitHub Pages（純靜態前端） |

```mermaid
flowchart LR
    A["使用者瀏覽器 (GitHub Pages)"] -->|"POST JSON (狗狗條件 / 追問 / 健康紀錄)"| B["Cloudflare Worker 代理"]
    B -->|"讀取 Secret: GEMINI_API_KEY"| C["Google Gemini API"]
    C -->|"回傳個人化建議"| B
    B -->|"CORS JSON 回應"| A
    A -->|"本機保存"| D["localStorage (多隻狗狗檔案與紀錄)"]
```

> **安全性設計**：`GEMINI_API_KEY` 僅存放於 Cloudflare Workers 的 Production Secret 環境變數中，前端原始碼完全不暴露任何金鑰。

---

## 設計與 UX 亮點

- **柔和 6 色馬卡龍視覺系統**：統一採用薄荷綠 `#B8F2B6`、蜜桃橘 `#FFBE98`、薰衣草紫 `#DEC4FF`、奶油黃 `#FFF0A6`、天空藍 `#B8E0FF` 與櫻花粉 `#FFC2DC`，搭配純白底與輕盈霧面白色底部導覽列。
- **行動優先的 5 分頁與單層子導覽**：透過 `Home / AI Vet / Health / Life / ID Card` 搭配 `Health` 單排橫向滑動子分頁與篩選列，避免長頁疲勞與按鈕擁擠。
- **完整雙語同步（EN / 繁體中文）**：所有按鈕、表單、預設範本、月曆、海報輸出與提示文字皆可即時切換，不需重新載入。
- **零外部框架依賴**：整個應用收斂於單一檔案 [index.html](index.html)，載入快速、易於維護與部署。

---

## 版本演進

- **Original → v2**：基礎狗狗檔案表單、雙欄排版、備註欄、動態背景與品種照護建議擴充。
- **v3 → v4**：狗狗主視覺磁吸微動互動、串接 Cloudflare Workers + Gemini AI 即時分析。
- **v5 → v6**：擴充 101 筆不重複雙語心情測驗、全站自繪 SVG 圖示化與語言切換狀態修正。
- **v7 → v8**：進度條與慶祝動畫、飲水量／熱量計算卡、AI 追問聊天室、多隻狗狗管家、健康日記與狗狗身分證產生器。
- **v9 → v10**：全面重構為 Wellny 風格 5 分頁行動 App 介面、導入原創 6 隻情緒角色與灰色小狗插畫、新增便便追蹤／花費紀錄／看診日記（含 PDF／影像上傳）／可列印行程表海報，並升級手機端直接存相簿體驗。

---

## 本地預覽

本專案為純靜態前端，下載後直接以瀏覽器開啟 [index.html](index.html) 即可使用（無須安裝 `npm` 或建置流程）：

```bash
git clone https://github.com/poppyyyy2002/AI-Powered-Dog-Care-Assistant.git
cd AI-Powered-Dog-Care-Assistant
```

> **提示**：手機端「直接儲存至相簿（Web Share API）」需在 `HTTPS` 環境（如 GitHub Pages）下運作；所有健康紀錄與上傳照片皆儲存在使用者的瀏覽器本機 `localStorage`，不會上傳至外部資料庫。

---

## 作者

**Poppy H.**  
GitHub：[@poppyyyy2002](https://github.com/poppyyyy2002)
