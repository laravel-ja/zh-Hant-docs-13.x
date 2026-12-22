# AI 輔助開發

 - [簡介](#introduction)
     - [為什麼 Laravel 適合 AI 開發？](#why-laravel-for-ai-development)
 - [Laravel Boost](#laravel-boost)
     - [安裝](#installation)
     - [可用工具](#available-tools)
     - [AI 指南](#ai-guidelines)
     - [代理技能](#agent-skills)
     - [說明文件搜尋](#documentation-search)
     - [代理整合](#agents-integration)

<a name="introduction"></a>
## 簡介

Laravel 具備獨特的優勢，是最適合 AI 輔助與代理式開發的框架。諸如 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)、[OpenCode](https://opencode.ai)、[Cursor](https://cursor.com) 與 [GitHub Copilot](https://github.com/features/copilot) 等 AI 編碼代理的興起，已徹底改變開發者撰寫程式碼的方式。這些工具能以空前的速度產生完整功能、除錯複雜問題並重構程式碼——但它們的成效在很大程度上取決於它們對您的程式碼庫瞭解得有多好。

<a name="why-laravel-for-ai-development"></a>
### 為什麼 Laravel 適合 AI 開發？

Laravel 有主見的慣例與定義明確的結構，使其成為 AI 輔助開發的理想框架。當您要求 AI 代理新增控制器時，它確切知道該把它放在哪裡。當您需要新的遷移時，命名慣例與檔案位置都是可預測的。這種一致性消除了更彈性的框架中經常讓 AI 工具出錯的猜測。

除了檔案組織之外，Laravel 富表達力的語法與完整詳盡的說明文件，為 AI 代理提供了產生準確、符合慣例的程式碼所需的情境。像 Eloquent 關聯、表單請求與中介層這類功能，都遵循代理能夠可靠理解並重現的模式。結果就是 AI 產生的程式碼看起來像是由經驗豐富的 Laravel 開發者所撰寫，而不是由通用的 PHP 程式碼片段拼湊而成。

<a name="laravel-boost"></a>
## Laravel Boost

[Laravel Boost](https://github.com/laravel/boost) 搭起 AI 編碼代理與您的 Laravel 應用程式之間的橋樑。Boost 是一台 MCP（Model Context Protocol）伺服器，配備超過 15 種專用工具，讓 AI 代理能深入瞭解您應用程式的結構、資料庫、路由等資訊。當您安裝 Boost 後，您的 AI 代理就會從通用的程式碼助理轉變為瞭解您特定應用程式的 Laravel 專家。

Boost 提供三項主要能力：一組用於檢視您的應用程式並與之互動的 MCP 工具、專為 Laravel 生態系統打造的可組合 AI 指南，以及收錄超過 17,000 筆 Laravel 專屬知識的強大說明文件 API。

<a name="installation"></a>
### 安裝

Boost 可以安裝在執行 PHP 8.1 或更高版本的 Laravel 10、11、12 與 13 應用程式中。若要開始，請將 Boost 安裝為開發相依套件：

```shell
composer require laravel/boost --dev
```

安裝完成後，執行互動式安裝程式：

```shell
php artisan boost:install
```

安裝程式會自動偵測您的 IDE 與 AI 代理，讓您選擇適合專案的整合方式。Boost 會產生必要的設定檔，例如供相容於 MCP 的編輯器使用的 `.mcp.json`，以及供 AI 情境使用的指南檔案。

> [!NOTE]
> 如果您偏好每位開發者自行設定自己的環境，可以安全地將 `.mcp.json`、`CLAUDE.md` 與 `boost.json` 等產生的設定檔加入您的 `.gitignore`。

<a name="available-tools"></a>
### 可用工具

Boost 透過 Model Context Protocol 向 AI 代理公開一組完備的工具。這些工具讓代理能深入瞭解您的 Laravel 應用程式並與之互動：

<div class="content-list" markdown="1">

- **應用程式內省** - 查詢您的 PHP 與 Laravel 版本、列出已安裝的套件，並檢視應用程式的設定與環境變數。
- **資料庫工具** - 檢視您的資料庫結構描述、執行唯讀查詢，並在不離開對話的情況下瞭解您的資料結構。
- **路由檢視** - 列出所有已註冊的路由，以及它們的中介層、控制器與參數。
- **Artisan 指令** - 探索可用的 Artisan 指令及其引數，讓代理能針對您的任務建議並執行正確的指令。
- **日誌分析** - 讀取並分析應用程式的日誌檔案，協助除錯問題。
- **瀏覽器日誌** - 使用 Laravel 前端工具開發時，存取瀏覽器主控台的日誌與錯誤。
- **Tinker 整合** - 透過 Laravel Tinker 在應用程式的情境中執行 PHP 程式碼，讓代理能測試假設並驗證行為。
- **說明文件搜尋** - 搜尋 Laravel 生態系統的說明文件，並取得針對您已安裝套件版本量身打造的結果。

</div>

<a name="ai-guidelines"></a>
### AI 指南

Boost 包含一套完備的 AI 指南，專門為 Laravel 生態系統打造。這些指南教導 AI 代理如何撰寫符合慣例的 Laravel 程式碼、遵循框架慣例，並避免常見的陷阱。指南是可組合且具版本感知的，意思是代理會收到適合您確切套件版本的指示。

Laravel 本身以及 Laravel 生態系統中超過 16 個套件都提供指南，包括：

<div class="content-list" markdown="1">

- Livewire（2.x、3.x 與 4.x）
- Inertia.js（React、Svelte 與 Vue 版本）
- Tailwind CSS（3.x 與 4.x）
- Filament（3.x 與 4.x）
- PHPUnit
- Pest PHP
- Laravel Pint
- 以及更多

</div>

當您執行 `boost:install` 時，Boost 會自動偵測您的應用程式使用了哪些套件，並將相關指南彙整到您專案的 AI 情境檔案中。

<a name="agent-skills"></a>
### 代理技能

[Agent Skills](https://agentskills.io/home) 是輕量、針對性的知識模組，代理可以在處理特定領域時隨選啟用。指南會在開始時預先載入，相較之下，技能讓詳細的模式與最佳實務只在相關時才載入，減少情境膨脹並提升 AI 產生程式碼的相關性。

熱門的 Laravel 套件（例如 Livewire、Inertia、Tailwind CSS、Pest 等）都提供技能。當您執行 `boost:install` 並選擇將技能作為功能時，技能會根據您 `composer.json` 中偵測到的套件自動安裝。

<a name="documentation-search"></a>
### 說明文件搜尋

Boost 包含強大的說明文件 API，讓 AI 代理可以存取超過 17,000 筆 Laravel 生態系統說明文件。與一般的網頁搜尋不同，這些說明文件經過索引、向量化與篩選，以符合您確切的套件版本。

當代理需要瞭解某項功能的運作方式時，可以搜尋 Boost 的說明文件 API，取得準確且特定版本的資訊。這消除了 AI 代理常建議已棄用的方法或舊版框架語法的常見問題。

<a name="agents-integration"></a>
### 代理整合

Boost 可與支援 Model Context Protocol 的熱門 IDE 與 AI 工具整合。如需 Cursor、Claude Code、Codex、Gemini CLI、GitHub Copilot 與 Junie 的詳細設定指示，請參閱 Boost 說明文件的[設定您的代理](/docs/{{version}}/boost#set-up-your-agents)一節。
