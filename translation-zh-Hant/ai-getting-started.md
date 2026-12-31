# AI：入門

- [簡介](#ai-introduction)
- [為現有應用程式加入 AI](#adding-ai-to-an-existing-application)
- [建立新代理](#building-a-new-agent)

<a name="ai-introduction"></a>
## 簡介

Laravel 提供第一方套件，讓您在應用程式中加入 AI，無論您是為現有應用程式加入單一 AI 功能，還是從頭建立獨立的代理。每個套件各負責一部分的工作，您可以單獨使用它們，也可以搭配使用：

<div class="content-list" markdown="1">

- [Laravel AI SDK](/docs/{{version}}/ai-sdk) 針對 OpenAI、Anthropic 與 Gemini 等 AI 服務提供者，提供統一的 API。您可以用它來建構代理及其工具、產生圖片、轉錄音訊、建立嵌入，以及更多功能。
- [Laravel Converse](/docs/{{version}}/converse) 將您的代理連線到 Slack、Telegram、GitHub、Microsoft Teams，以及您應用程式自己頁面上的網頁聊天。
- [Laravel MCP](/docs/{{version}}/mcp) 讓 ChatGPT 與 Claude 等 AI 用戶端能與您的應用程式互動，也讓您的代理呼叫外部 MCP 伺服器上的工具。
- [Laravel Boost](/docs/{{version}}/boost) 為 Claude Code 與 Cursor 等編碼代理提供 Laravel 指南、說明文件與工具，讓它們寫出準確的 Laravel 程式碼。

</div>

您該從哪裡開始，取決於您是要為現有應用程式加入 AI，還是要建立新的代理。

<a name="adding-ai-to-an-existing-application"></a>
## 為現有應用程式加入 AI

當您想為現有的 Laravel 應用程式加入 AI 時，請從 [AI SDK](/docs/{{version}}/ai-sdk) 開始。它提供您從 PHP 程式碼呼叫模型所需的一切，無論您是要摘要文件、分類客服工單，還是根據您自己的資料回答問題。

當您想要使用者在 Slack、Telegram、GitHub、Microsoft Teams，或您自己頁面上的聊天小工具中與您的代理聊天時，請加入 [Laravel Converse](/docs/{{version}}/converse)。Converse 是選用的，因此每當您需要聊天整合時，都可以安裝它。

若要讓 ChatGPT 與 Claude 等 AI 用戶端讀取您應用程式的資料，或為您的使用者執行動作，請加入 [Laravel MCP](/docs/{{version}}/mcp)。Laravel MCP 讓您將應用程式的部分功能公開為工具、資源與提示，供 MCP 用戶端呼叫；也能反向運作：您的代理可以[連線到外部 MCP 伺服器](/docs/{{version}}/mcp#client)，例如 GitHub 或 Linear，並使用這些伺服器提供的工具。

<a name="building-a-new-agent"></a>
## 建立新代理

如果您要建立新的代理，請從 [Agent Kit](/docs/{{version}}/agent-kit) 開始。Agent Kit 是一個 Laravel 入門套件，隨附已安裝並串接在一起的 AI SDK、Converse、Laravel MCP 與 Laravel Boost。對話記憶、Webhook 路由與佇列處理皆已設定完成，因此您可以用一個指令建立應用程式，並立即開始撰寫您的代理。

Agent Kit 不包含網頁前端或使用者身分驗證。如果您想要使用者在您應用程式自己的頁面上與您的代理聊天，請改為從 Laravel 的全端[入門套件](/docs/{{version}}/starter-kits)中擇一入門，並加入 AI SDK 與 Converse。
