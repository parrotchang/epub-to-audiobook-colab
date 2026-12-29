# 📚 epub-to-audiobook-colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/parrotchang/epub-to-audiobook-colab/blob/main/epub_to_audiobook_m4b_colab.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-CPU%20Ready-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/parrotchang/epub-to-audiobook-colab/blob/main/epub_to_audiobook_m4b_colab.ipynb)

在 **Google Colab** 上免 GPU 將中文 `.epub` 電子書轉換為 **MP3 章節音檔**與**帶封面、章節書籤的 M4B 有聲書**。

底層採用 [`edge-tts`](https://github.com/rany2/edge-tts)（微軟神經網路語音）、[`ebooklib`](https://github.com/aerkalov/ebooklib)、[`mutagen`](https://github.com/quodlibet/mutagen) 與 `FFmpeg`，並內建 Colab 表單設定介面、Google Drive 掛載與斷點續傳，適合處理長篇中文書籍。

---

## ✨ 功能特色

* **免 GPU、開箱即用**：使用 Google Colab 預設 CPU 執行階段即可運作。
* **Colab 表單介面**：步驟 2 提供下拉選單與勾選欄位，無需手動修改程式碼即可調整語音、語速、位元率與輸出選項。
* **智慧章節解析**：
  * 依 EPUB `spine` 閱讀順序讀取文件。
  * 優先對應目錄（TOC）標題，其次擷取 HTML `<h1>`～`<h3>`。
  * 可自訂字數門檻（`MIN_CHAPTER_CHARS`）與精確標題過濾清單（如版權頁、目錄、封面）。
* **斷點續傳與防損毀寫入**：
  * 合成時先寫入 `.part` 暫存檔，完成且非空才取代為正式 `.mp3`。
  * 重跑時自動略過已存在的完整章節（檔案大於 1 KB）。
  * 內建失敗自動重試與超長章節分段串接（`CHUNK_MAX_CHARS`）。
* **標準 M4B 有聲書封裝**：
  * 透過 `FFmpeg` 轉碼 AAC（可選 `48k`～`128k`），並寫入精確毫秒級章節書籤（`FFMETADATA1`）與 `+faststart`。
  * 透過 `mutagen` 寫入書名、作者、專輯、`Audiobook` 類型標記（`stik = 2`）與封面圖。
  * 若 EPUB 內建封面為 WebP / GIF / BMP 等格式，自動透過 Pillow 轉成 JPEG。
* **彈性輸出與試聽**：支援掛載 Google Drive 直接讀寫、選擇性打包章節 MP3 ZIP，以及轉換完成後直接試聽第一章。

---

## 🚀 快速開始

### 方法一：一鍵在 Google Colab 開啟（推薦）

點擊下方按鈕直接開啟筆記本，接著點選「**檔案 → 在雲端硬碟中儲存副本**」即可開始使用：

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/parrotchang/epub-to-audiobook-colab/blob/main/epub_to_audiobook_m4b_colab.ipynb)

### 方法二：手動上傳 `.ipynb`

1. 下載本儲存庫的 [`epub_to_audiobook_m4b_colab.ipynb`](epub_to_audiobook_m4b_colab.ipynb)。
2. 前往 [Google Colab](https://colab.research.google.com/) →「**檔案 → 上傳筆記本**」。
3. 依序執行步驟 1～6：
   1. **步驟 1**：安裝 Python 相依套件並檢查（必要時補裝）`ffmpeg`。
   2. **步驟 2**：在右側表單調整語音、語速、章節過濾、Google Drive 與 M4B 設定。
   3. **步驟 3**：掛載 Google Drive（選用），並上傳 `.epub` 或指定雲端路徑。
   4. **步驟 4**：解析書名、作者、封面與有效章節清單（輸出前 15 章預覽）。
   5. **步驟 5**：批次產生各章節 MP3（支援斷點續傳與失敗重試）。
   6. **步驟 6**：合併為 `.m4b`（寫入章節書籤與封面），並依設定打包 `.zip` 與觸發瀏覽器下載。

> 💡 **長篇書籍建議**：若全書字數較多，建議在步驟 2 勾選 `USE_GOOGLE_DRIVE` 並關閉 `AUTO_DOWNLOAD`，讓所有音檔直接寫入 Google 雲端硬碟，避免瀏覽器閒置斷線或下載大檔失敗。

---

## ⚙️ 參數說明（步驟 2）

| 參數 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `VOICE` | `zh-TW-HsiaoChenNeural` | TTS 語音角色代碼（見下方語音表） |
| `RATE` | `+0%` | 語速調整，例如 `+15%` 加快、`-10%` 放慢 |
| `VOLUME` | `+0%` | 音量調整，例如 `+10%` |
| `PITCH` | `+0Hz` | 音調調整，例如 `+2Hz`、`-2Hz` |
| `SPEAK_CHAPTER_TITLE` | `True` | 若內文開頭未含標題，是否在章節前朗讀章節標題 |
| `MIN_CHAPTER_CHARS` | `50` | 低於此字數的頁面將被略過 |
| `SKIP_PATTERNS` | `版權頁, 版權, copyright, 目錄, 封面, 封底, 內容簡介, 書名頁` | 依逗號分隔，精確比對章節標題以略過非正文頁 |
| `MAX_RETRIES` | `3` | 單章生成失敗時的最大重試次數 |
| `RETRY_DELAY_SECONDS` | `3` | 重試間隔秒數 |
| `CHUNK_MAX_CHARS` | `0` | 設為 `0` 由 `edge-tts` 自動處理；超長章節易超時可設 `4000`～`5000` |
| `USE_GOOGLE_DRIVE` | `False` | 是否掛載 Google Drive 並存入雲端硬碟 |
| `DRIVE_BASE_DIR` | `/content/drive/MyDrive/EPUB_Audiobooks` | Google Drive 輸出根目錄 |
| `DRIVE_EPUB_PATH` | `""` | 若填寫完整路徑，將直接從雲端讀取 `.epub`，無需手動上傳 |
| `BUILD_M4B` | `True` | 是否合併產生 `.m4b` 有聲書 |
| `M4B_BITRATE` | `64k` | AAC 位元率（可選 `48k`、`64k`、`96k`、`128k`） |
| `BUILD_ZIP` | `False` | 是否額外將所有章節 MP3 打包成 `.zip` |
| `AUTO_DOWNLOAD` | `True` | 完成後是否自動觸發瀏覽器下載 |
| `CUSTOM_COVER_PATH` | `""` | 自訂封面圖片路徑（例如 `/content/cover.jpg`），留空則擷取 EPUB 內建封面 |
| `PREVIEW_FIRST_CHAPTER` | `False` | 步驟 5 結束後是否在筆記本內嵌播放器試聽第一章 |

---

## 🎙️ 常用中文語音代碼

| 語音代碼 (`VOICE`) | 口音 / 性別 | 聲音特色 |
| :--- | :--- | :--- |
| `zh-TW-HsiaoChenNeural` | 台灣 / 女聲 | 自然清晰，適合大多數小說與散文 |
| `zh-TW-YunJheNeural` | 台灣 / 男聲 | 沉穩流暢，適合非虛構、歷史或商業書 |
| `zh-TW-HsiaoYuNeural` | 台灣 / 女聲 | 語氣柔和溫暖 |
| `zh-CN-XiaoxiaoNeural` | 大陸 / 女聲 | 情感豐富，播報感佳 |
| `zh-CN-YunxiNeural` | 大陸 / 男聲 | 年輕有活力，適合輕小說或現代題材 |
| `zh-CN-YunyangNeural` | 大陸 / 男聲 | 新聞播報風格，字正腔圓 |
| `zh-CN-XiaoyiNeural` | 大陸 / 女聲 | 活潑明快 |
| `zh-HK-HiuMaanNeural` | 粵語 / 女聲 | 香港粵語朗讀 |
| `zh-HK-WanLungNeural` | 粵語 / 男聲 | 香港粵語朗讀 |

---

## 📂 輸出目錄結構

執行完成後，檔案會依書名建立獨立資料夾（未開啟 Google Drive 時位於 `/content/audiobook_work/`）：

```text
<WORK_ROOT>/
└── <書名>/
    ├── mp3_chapters/
    │   ├── 001_<章節標題>.mp3
    │   ├── 002_<章節標題>.mp3
    │   └── ...
    ├── files.txt              # FFmpeg 音檔合併清單
    ├── chapters.txt           # FFMETADATA1 章節時間軸
    ├── <書名>.m4b             # 成品有聲書（含封面與章節書籤）
    └── <書名>_MP3章節.zip     #（選用）章節 MP3 壓縮包
```

---

## 📱 播放器匯入與相容性

* **macOS / iOS（Apple Books）**：下載 `.m4b` 後直接拖曳進 Mac 的「書籍」App；或透過 iCloud Drive 在 iPhone「檔案」中將 `.m4b` 分享至「書籍」開啟。
* **Android**：可使用 Smart AudioBook Player、Listen Audiobook Player 等支援 M4B 章節書籤的播放器。
* **自架伺服器**：相容於 Audiobookshelf 等有聲書管理平台。

---

## 🛠️ 常見問題排查

* **中途斷線或部分章節失敗怎麼辦？**
  若有勾選 `USE_GOOGLE_DRIVE`，用相同參數重跑步驟 1～5 即可；步驟 5 會自動略過已完成的章節，只補齊失敗或尚未生成的部分。
* **單章字數過長導致 `edge-tts` 超時**：
  將步驟 2 的 `CHUNK_MAX_CHARS` 改為 `4000` 或 `5000`，程式會依段落與句號自動切段合成後串接。
* **想更換封面圖**：
  上傳圖片至 Colab（例如 `/content/cover.jpg`），填入 `CUSTOM_COVER_PATH`，只需重跑步驟 4 與步驟 6 即可（不需重跑 TTS）。
* **為什麼 `M4B_BITRATE` 預設 `64k`？**
  單人語音朗讀使用 `64k` AAC 通常已清晰且檔案精簡（10 小時約 280 MB）；需要更高音質可改選 `96k` 或 `128k`。

---

## 🧰 相依套件

* Python：`edge-tts`、`ebooklib`、`beautifulsoup4`、`nest_asyncio`、`mutagen`、`pillow`（見 [`requirements.txt`](requirements.txt)）
* 系統工具：`ffmpeg`（Colab 通常已內建，步驟 1 找不到時會自動安裝）

---

## ⚠️ 注意事項

* 本工具僅供個人學習與閱讀輔助使用，請僅轉換您合法擁有或獲授權使用的電子書檔案。
* `edge-tts` 為呼叫 Microsoft Edge 線上朗讀服務的非官方第三方套件，實際連線穩定性與語音清單可能隨上游服務變動而調整。

---

## 🤝 參與貢獻

歡迎透過 Issue 回報問題或提交 Pull Request 改進解析規則、錯誤處理與新功能，詳情請見 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 📄 授權條款

本專案採用 [MIT License](LICENSE) 授權。
