# Laravel 13.x 官方文件的繁體中文翻譯倉庫

本倉庫將 Laravel 13.x 的官方英文文件翻譯成繁體中文。本文檔也計畫發布到 readouble.com。

This is a Traditional Chinese translation repository for the Laravel 13.x official documentation.

> 說明：Laravel 的開發者 Taylor Otwell 是英語母語者，且只懂英語。
> 由於他表示無法對自己不理解的内容負責，
> 官方文件只有英文版。因此，**請勿將繁體中文翻譯稱為「官方文件」**。
> 請使用合適的稱呼，例如「繁體中文文件」或「繁體中文翻譯」。

## 營運說明

- 原文與最新的官方文件及其他語言翻譯保持同步，避免任何語言版本落後於其他版本。
- `original-en/` 與 `translation-zh-Hant/` 之間保持逐行對應（1 行 = 1 行，行數與結構相同）。程式碼行等保持英文原文。

## 贊助請求

本翻譯專案由個人維護，費用來自 readouble.com 的廣告收入。為了使翻譯工作能夠持續進行，期待有願意贊助本專案的個人與企業的支持。

可以透過 GitHub Sponsors 或 PayPal 支持：

* 透過 GitHub Sponsors 支持

<https://github.com/sponsors/HiroKws>

支持分為按月贊助與一次性贊助兩種。金額由您自由決定，沒有任何約束。GitHub Sponsors 是 GitHub 用於支持全球開源貢獻者的平台。

* 透過 PayPal 支持

<https://paypal.me/hirokws>

PayPal 介面會以您的瀏覽器語言顯示。舊的「Donate」按鈕已不可用，請以「個人間轉帳」的方式捐贈。

### 回報誤譯、錯字等

> 翻譯尚未完成之前，請勿提交回報。

* 回報誤譯、錯字、未翻譯部分時，請提供以下資訊：（從 readouble.com 的頁面回報時，頁面、原文與目前譯文會自動填入。）
    * 頁面（章節）：GitHub 或 readouble.com 的 URL、頁面標題（如「佇列」「驗證」）等。格式不限，只要能識別頁面即可。（不需要貼上含行號的連結，那樣反而增加麻煩。）
    * 錯誤的繁體中文文本，以及可能的正確文本建議（請在編輯器中搜尋該片段）。
* 對於技術術語的不一致，會在整個專案中搜尋，因此無需指明頁面。對於其他拼寫或表達差異，請指出對應頁面。（表達差異無法一次性修正，會在發現時逐步調整。）
* 本倉庫僅管理 13.x 版本的繁體中文翻譯。發布到 readouble.com 的繁體中文版資訊將另行通知。

#### 回報方式

請透過以下任一方式回報。

* 從 readouble.com 的頁面回報

  在對應頁面的段落上開啟右鍵選單（快顯功能表），選擇「回報翻譯錯誤／改善建議」。會開啟已自動填入頁面 URL、原文與目前譯文的表單，請填寫建議譯文與理由後送出。送出的內容會建立為回報用 issue。

* 透過本倉庫的 Issue 回報

  在頁面 <https://github.com/laravel-ja/zh-Hant-docs-13.x/issues> 點選「New issue」並提交回報。

> 內建於官方文件的第三方套件文件（如 Cashier-mollie 等）既不在英文原文中，也不在本翻譯倉庫中。由於這些文件的用戶較少，原則上不翻譯 mollie 等第三方套件的文件。

#### 透過 Pull Request 回報

* 只修改 translation-zh-Hant 資料夾中的繁體中文 Markdown 翻譯檔案，不要修改其他檔案。
* 翻譯所依據的原文位於 original-en 資料夾。請注意它不是 Laravel 文件倉庫的最新版本。
* 不要修改資料夾或檔案的結構。
* 保持文字結構與原文完全一致。原文與譯文保持逐行相同的結構（空行、標題等）。這樣便於找出每段譯文對應原文的哪一部分，也有助於自動套用原文的變更。
