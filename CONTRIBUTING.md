# 參與貢獻（Contributing Guide）

感謝你對 **epub-to-audiobook-colab** 的興趣！歡迎提出建議、回報錯誤或提交 Pull Request。

## 回報問題與功能建議

* 提交 Bug 前，建議先透過 [Issues](https://github.com/parrotchang/epub-to-audiobook-colab/issues) 搜尋是否已有類似回報。
* 回報時請盡量附上：
  * 問題發生的步驟編號（例如步驟 4 解析、步驟 5 TTS、步驟 6 M4B 合併）
  * 完整錯誤訊息截圖或文字
  * 相關參數設定（例如 `VOICE`、`CHUNK_MAX_CHARS`、`USE_GOOGLE_DRIVE`）
  * 該 EPUB 是否包含特殊排版、多重目錄或非標準封面格式（請勿上傳受版權保護的書籍原檔）

## 提交 Pull Request 流程

1. Fork 本專案至你的 GitHub 帳號。
2. 建立新的分支：`git checkout -b feat/your-feature-name`
3. 修改筆記本或文件（提交 `.ipynb` 前建議先清除包含個人路徑或試聽輸出的 Cell Outputs）。
4. 在 Google Colab 實際跑過步驟 1～6，確認無語法或執行錯誤。
5. 提交 Commit 並推上你的 Fork，接著建立 Pull Request。

## 歡迎協助改進的方向

* 簡繁轉換整合選項（如朗讀前透過 `OpenCC` 轉換）
* 多層級 EPUB 目錄與自訂章節標題正規表達式過濾
* 批次處理多本 EPUB 佇列
* 更彈性的封面裁切或自動生成預設文字封面
