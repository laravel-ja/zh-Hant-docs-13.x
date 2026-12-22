# Laravel Boost

- [簡介](#introduction)
- [安裝](#installation)
    - [設定您的代理](#set-up-your-agents)
    - [保持 Boost 資源更新](#keeping-boost-resources-updated)
- [MCP 伺服器](#mcp-server)
    - [可用的 MCP 工具](#available-mcp-tools)
    - [手動註冊 MCP 伺服器](#manually-registering-the-mcp-server)
- [AI 指南](#ai-guidelines)
    - [可用的 AI 指南](#available-ai-guidelines)
    - [新增自訂 AI 指南](#adding-custom-ai-guidelines)
    - [覆寫 Boost AI 指南](#overriding-boost-ai-guidelines)
    - [第三方套件 AI 指南](#third-party-package-ai-guidelines)
- [代理技能](#agent-skills)
    - [可用技能](#available-skills)
    - [自訂技能](#custom-skills)
    - [覆寫技能](#overriding-skills)
    - [第三方套件技能](#third-party-package-skills)
- [指南與技能](#guidelines-vs-skills)
- [專案規則](#project-rules)
    - [記錄規則](#recording-rules)
    - [推斷應用程式的慣例](#inferring-your-applications-conventions)
    - [停用專案規則](#disabling-project-rules)
- [說明文件 API](#documentation-api)
- [擴充 Boost](#extending-boost)
    - [新增對其他 IDE／AI 代理的支援](#adding-support-for-other-ides-ai-agents)

<a name="introduction"></a>
## 簡介

Laravel Boost 透過提供必要的指南與代理技能，加速 AI 輔助開發，協助 AI 代理撰寫遵循 Laravel 最佳實務的高品質 Laravel 應用程式。

Boost 也提供強大的 Laravel 生態系統說明文件 API，結合內建的 MCP 工具與包含超過 17,000 筆 Laravel 專屬資訊的廣大知識庫，並透過使用嵌入的語意搜尋功能加以強化，以提供精確且符合情境的結果。Boost 會指示 Claude Code 與 Cursor 等 AI 代理使用此 API，以瞭解最新的 Laravel 功能與最佳實務。

<a name="installation"></a>
## 安裝

Laravel Boost 可透過 Composer 安裝：

```shell
composer require laravel/boost --dev
```

接著，安裝 MCP 伺服器與編碼指南：

```shell
php artisan boost:install
```

`boost:install` 指令會為您在安裝過程中選取的編碼代理產生相關的代理指南與技能檔案。如果 `CLAUDE.md` 或 `AGENTS.md` 等指南檔案已經存在，Boost 只會取代其 `<laravel-boost-guidelines>` 區塊內的內容，因此您在該區塊之外撰寫的任何內容都會被保留。

安裝 Laravel Boost 之後，您就可以開始使用 Cursor、Claude Code 或您偏好的 AI 代理來撰寫程式碼。

> [!NOTE]
> 歡迎將產生的 MCP 設定檔（`.mcp.json`）、指南檔案（`CLAUDE.md`、`AGENTS.md`、`junie/` 等）以及 `boost.json` 設定檔加入應用程式的 `.gitignore`，因為執行 `boost:install` 與 `boost:update` 時會自動重新產生這些檔案。

<a name="set-up-your-agents"></a>
### 設定您的代理

```text tab=Cursor
1. Open the command palette (`Cmd+Shift+P` or `Ctrl+Shift+P`)
2. Press `enter` on "/open MCP Settings"
3. Turn the toggle on for `laravel-boost`
```

```text tab=Claude Code
Claude Code support is typically enabled automatically. If you find it isn't, open a shell in the project's directory and run the following command:

claude mcp add -s local -t stdio laravel-boost php artisan boost:mcp
```

```text tab=Codex
Codex support is typically enabled automatically. If you find it isn't, open a shell in the project's directory and run the following command:

codex mcp add laravel-boost -- php "artisan" "boost:mcp"
```

```text tab=GitHub Copilot (VS Code)
1. Open the command palette (`Cmd+Shift+P` or `Ctrl+Shift+P`)
2. Press `enter` on "MCP: List Servers"
3. Arrow to `laravel-boost` and press `enter`
4. Choose "Start server"
```

```text tab=Junie
1. Press `shift` twice to open the command palette
2. Search "MCP Settings" and press `enter`
3. Check the box next to `laravel-boost`
4. Click "Apply" at the bottom right
```

<a name="keeping-boost-resources-updated"></a>
### 保持 Boost 資源更新

您可能會想定期更新本機的 Boost 資源（AI 指南與技能），以確保它們反映您已安裝的 Laravel 生態系統套件的最新版本。若要這麼做，您可以使用 `boost:update` Artisan 指令。

```shell
php artisan boost:update
```

您也可以將此流程加入 Composer 的 "post-update-cmd" 指令碼來自動化：

```json
{
  "scripts": {
    "post-update-cmd": [
      "@php artisan boost:update --ansi"
    ]
  }
}
```

根據預設，`boost:update` 指令也會掃描您的應用程式是否有新安裝的套件，並詢問是否要發佈它們對應的指南與技能。當指令以非互動方式執行時（例如從 Composer 指令碼執行），會略過此提示。如果您希望 Boost 只更新應用程式中已發佈的既有 Boost 資源，可以使用 `--no-discover` 選項：

```shell
php artisan boost:update --no-discover
```

<a name="mcp-server"></a>
## MCP 伺服器

Laravel Boost 提供 MCP（Model Context Protocol）伺服器，公開工具供 AI 代理與您的 Laravel 應用程式互動。這些工具讓代理能夠檢查應用程式的結構、查詢資料庫、執行程式碼，以及更多功能。

<a name="available-mcp-tools"></a>
### 可用的 MCP 工具

<div class="overflow-auto">

| 名稱                 | 備註                                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| Browser Logs         | 從瀏覽器讀取日誌與錯誤                                                                                       |
| Database Connections | 檢查可用的資料庫連線，包括預設連線                                                                          |
| Database Query       | 對資料庫執行查詢                                                                                             |
| Database Schema      | 讀取資料庫結構描述                                                                                           |
| Get Absolute URL     | 將相對路徑 URI 轉換為絕對路徑，讓代理產生有效的 URL                                                         |
| Last Error           | 從應用程式的日誌檔案讀取最後一則錯誤                                                                          |
| Read Log Entries     | 讀取最後 N 筆日誌項目                                                                                        |
| Record Rule          | 將持久的[專案規則](#project-rules)記錄到 `.ai/rules`，讓未來的代理繼承                                         |
| Search Docs          | 查詢 Laravel 託管的說明文件 API 服務，依照已安裝的套件擷取說明文件                                           |

</div>

<a name="manually-registering-the-mcp-server"></a>
### 手動註冊 MCP 伺服器

有時您可能需要手動向您選擇的編輯器註冊 Laravel Boost MCP 伺服器。您應該使用下列詳細資料註冊 MCP 伺服器：

<table>
<tr><td><strong>Command</strong></td><td><code>php</code></td></tr>
<tr><td><strong>Args</strong></td><td><code>artisan boost:mcp</code></td></tr>
</table>

JSON 範例：

```json
{
    "mcpServers": {
        "laravel-boost": {
            "command": "php",
            "args": ["artisan", "boost:mcp"]
        }
    }
}
```

<a name="ai-guidelines"></a>
## AI 指南

AI 指南是可組合的指令檔案，會在開始時預先載入，為 AI 代理提供 Laravel 生態系統套件的重要情境資訊。這些指南包含核心慣例、最佳實務與框架專屬模式，協助代理產生一致且高品質的程式碼。

<a name="available-ai-guidelines"></a>
### 可用的 AI 指南

Laravel Boost 包含下列套件與框架的 AI 指南。`core` 指南針對特定套件提供給 AI 通用、概括的建議，適用於所有版本。

<div class="overflow-auto">

| 套件              | 支援的版本             |
| ----------------- | ---------------------- |
| Core & Boost      | core                   |
| Laravel Framework | core, 10.x, 11.x, 12.x, 13.x |
| Livewire          | core, 2.x, 3.x, 4.x    |
| Flux UI           | core, free, pro        |
| Folio             | core                   |
| Herd              | core                   |
| Inertia Laravel   | core, 1.x, 2.x, 3.x    |
| Inertia React     | core, 1.x, 2.x, 3.x    |
| Inertia Vue       | core, 1.x, 2.x, 3.x    |
| Inertia Svelte    | core, 1.x, 2.x, 3.x    |
| MCP               | core                   |
| Pennant           | core                   |
| Pest              | core, 3.x, 4.x         |
| PHPUnit           | core                   |
| Pint              | core                   |
| Sail              | core                   |
| Tailwind CSS      | core, 3.x, 4.x         |
| Livewire Volt     | core                   |
| Wayfinder         | core                   |
| Enforce Tests     | conditional            |

</div>

> **注意：** 若要讓您的 AI 指南保持最新，請參閱[保持 Boost 資源更新](#keeping-boost-resources-updated)一節。

<a name="adding-custom-ai-guidelines"></a>
### 新增自訂 AI 指南

若要使用您自己的自訂 AI 指南擴充 Laravel Boost，請將 `.blade.php` 或 `.md` 檔案加入應用程式的 `.ai/guidelines/*` 目錄。當您執行 `boost:install` 時，這些檔案會自動包含在 Laravel Boost 的指南中。

<a name="overriding-boost-ai-guidelines"></a>
### 覆寫 Boost AI 指南

您可以建立路徑相符的自訂指南，藉此覆寫 Boost 內建的 AI 指南。當您建立與現有 Boost 指南路徑相符的自訂指南時，Boost 會使用您的自訂版本來取代內建版本。

例如，若要覆寫 Boost 的 "Inertia React v2 Form Guidance" 指南，請在 `.ai/guidelines/inertia-react/2/forms.blade.php` 建立檔案。當您執行 `boost:install` 時，Boost 會包含您的自訂指南，而不是預設指南。

<a name="third-party-package-ai-guidelines"></a>
### 第三方套件 AI 指南

如果您維護第三方套件，並希望 Boost 包含其 AI 指南，可以在套件中加入 `resources/boost/guidelines/core.blade.php` 檔案。當套件使用者執行 `php artisan boost:install` 時，Boost 會自動載入您的指南。

AI 指南應提供套件功能的簡要概覽、概述任何必要的檔案結構或慣例，並說明如何建立或使用其主要功能（附範例指令或程式碼片段）。請讓內容簡潔、可執行且專注於最佳實務，讓 AI 能為您的使用者產生正確的程式碼。以下是一個範例：

```markdown
## Package Name

This package provides [brief description of functionality].

### Features

- Feature 1: [clear & short description].
- Feature 2: [clear & short description]. Example usage:

@verbatim
<code-snippet name="How to use Feature 2" lang="php">
$result = PackageName::featureTwo($param1, $param2);
</code-snippet>
@endverbatim
```

<a name="agent-skills"></a>
## 代理技能

[Agent Skills](https://agentskills.io/home) 是輕量、針對性的知識模組，代理可以在處理特定領域時隨選啟用。指南會在開始時預先載入，相較之下，技能讓詳細模式與最佳實務只在相關時才載入，減少情境膨脹並提升 AI 產生程式碼的相關性。

當您執行 `boost:install` 並選擇將技能作為功能時，技能會根據 `composer.json` 中偵測到的套件自動安裝。例如，如果您的專案包含 `livewire/livewire`，`livewire-development` 技能就會自動安裝。Boost 內附的技能（例如 `infer-conventions`）則無論您安裝了哪些套件都會安裝。

<a name="available-skills"></a>
### 可用技能

<div class="overflow-auto">

| 技能                       | 套件           |
| -------------------------- | -------------- |
| fluxui-development         | Flux UI        |
| folio-routing              | Folio          |
| infer-conventions          | Boost          |
| inertia-react-development  | Inertia React  |
| inertia-svelte-development | Inertia Svelte |
| inertia-vue-development    | Inertia Vue    |
| livewire-development       | Livewire       |
| mcp-development            | MCP            |
| pennant-development        | Pennant        |
| pest-testing               | Pest           |
| tailwindcss-development    | Tailwind CSS   |
| volt-development           | Volt           |
| wayfinder-development      | Wayfinder      |

</div>

> **注意：** 若要讓您的技能保持最新，請參閱[保持 Boost 資源更新](#keeping-boost-resources-updated)一節。

<a name="custom-skills"></a>
### 自訂技能

若要建立自己的自訂技能，請將 `SKILL.md` 檔案加入應用程式的 `.ai/skills/{skill-name}/` 目錄。當您執行 `boost:update` 時，您的自訂技能會與 Boost 內建的技能一起安裝。

例如，若要為應用程式的領域邏輯建立自訂技能：

```
.ai/skills/creating-invoices/SKILL.md
```

<a name="overriding-skills"></a>
### 覆寫技能

您可以建立名稱相符的自訂技能，藉此覆寫 Boost 內建的技能。當您建立與現有 Boost 技能名稱相符的自訂技能時，Boost 會使用您的自訂版本來取代內建版本。

例如，若要覆寫 Boost 的 `livewire-development` 技能，請在 `.ai/skills/livewire-development/SKILL.md` 建立檔案。當您執行 `boost:update` 時，Boost 會包含您的自訂技能，而不是預設技能。

<a name="third-party-package-skills"></a>
### 第三方套件技能

如果您維護第三方套件，並希望 Boost 包含其技能，可以在套件中加入 `resources/boost/skills/{skill-name}/SKILL.md` 檔案。當套件使用者執行 `php artisan boost:install` 時，Boost 會依照使用者的偏好自動安裝您的技能。

Boost 技能支援 [Agent Skills 格式](https://agentskills.io/what-are-skills)，應結構化為包含 `SKILL.md` 檔案的資料夾，其中含有 YAML frontmatter 與 Markdown 指示。`SKILL.md` 檔案必須包含必要的 frontmatter（`name` 與 `description`），並可選擇性地包含指令碼、範本與參考資料。

技能應概述任何必要的檔案結構或慣例，並說明如何建立或使用其主要功能（附範例指令或程式碼片段）。請讓內容簡潔、可執行且專注於最佳實務，讓 AI 能為您的使用者產生正確的程式碼：

```markdown
---
name: package-name-development
description: Build and work with PackageName features, including components and workflows.
---

# Package Name Development

## When to use this skill
Use this skill when working with PackageName features...

## Features

- Feature 1: [clear & short description].
- Feature 2: [clear & short description]. Example usage:

$result = PackageName::featureTwo($param1, $param2);
```

<a name="guidelines-vs-skills"></a>
## 指南與技能

Laravel Boost 提供兩種截然不同的方式，為 AI 代理提供應用程式的情境資訊：**指南**與**技能**。

**指南**會在 AI 代理啟動時預先載入，提供 Laravel 慣例與最佳實務的重要情境資訊，廣泛適用於您的程式碼庫。

**技能**會在處理特定任務時隨選啟用，包含特定領域的詳細模式（例如 Livewire 元件或 Pest 測試）。只在相關時載入技能可減少情境膨脹並提升程式碼品質。

<div class="overflow-auto">

| 面向     | 指南                          | 技能                           |
| ----------- | --------------------------------- | -------------------------------- |
| **載入時機**  | 預先載入，一律存在                | 隨選，於相關時載入               |
| **範圍**   | 廣泛、基礎                        | 聚焦、特定任務                   |
| **用途** | 核心慣例與最佳實務                | 詳細實作模式                     |

</div>

指南與技能都用來描述 Laravel 生態系統。若要擷取您自己應用程式的慣例，您應該使用[專案規則](#project-rules)。

<a name="project-rules"></a>
## 專案規則

指南與技能教導代理如何撰寫 Laravel，而專案規則則教導它們如何撰寫您的應用程式。規則是任何您原本需要在每個新工作階段中重新解釋的內容：

<div class="content-list" markdown="1">

- 您、您的代理或您的團隊成員在過程中做出的決策。
- 難以讓代理遵循的樣式指南與偏好。
- 無法從周遭程式碼推斷的陷阱與限制條件。

</div>

規則以 Markdown 檔案儲存於應用程式的 `.ai/rules` 目錄中，並應提交至版本控制。代理自身的記憶是個人的且僅限於該工作階段，相較之下，您的規則會與團隊及每位在您的應用程式上工作的代理共用。

每個規則檔案會在其 frontmatter 中宣告其適用的檔案 glob：

```markdown
---
paths:
  - app/Http/Controllers/**
---

# Http Controllers

## Extend BaseController for tenant scoping

All controllers must extend `App\Http\Controllers\BaseController`, which applies the
current tenant's query scope. Extending Laravel's base controller directly will leak
data across tenants.
```

此外，Boost 會維護一個 `.ai/rules/index.md` 檔案，將 glob 對應到其規則檔案。代理會被指示在規劃或編輯任何檔案之前先查閱此索引，因此規則只會在相關時才載入：

```markdown
# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| app/Http/Controllers/** | .ai/rules/controllers.md |
| app/Models/** | .ai/rules/models.md |
```

> [!NOTE]
> 有別於 `.mcp.json` 與產生的指南檔案，`.ai/rules` 目錄應提交至版本控制，讓您的規則與團隊共用。

<a name="recording-rules"></a>
### 記錄規則

若要記錄規則，您可以直接請代理記住它：

```text
Remember that all money values are stored as integer cents, never as floats.
```

代理會使用 `glob`、簡短的 `title` 與 `note` 呼叫 Boost 的 `record-rule` MCP 工具。接著 Boost 會將規則歸檔到相符的區域、視需要建立規則檔案，並更新索引。

您應該一律使用 `record-rule` 工具來記錄規則，而不是手動建立規則檔案。Boost 會在記錄規則時一併重新產生 `.ai/rules/index.md`，而代理仰賴該索引來探索哪些規則適用於它們正在處理的檔案。手動新增的規則檔案在下次重新產生索引之前不會被發現。

<a name="inferring-your-applications-conventions"></a>
### 推斷應用程式的慣例

一次記錄一條規則對未來而言很有效；然而，既有的應用程式已經包含了多年的慣例。`infer-conventions` 技能會根據您已撰寫的程式碼，為您的規則進行初步建置。若要開始，請要求您的代理使用該技能：

```text
Use the infer-conventions skill
```

該技能會依照 Laravel 慣例面向的清單掃描您的應用程式，包括驗證、控制器、授權、模型、架構、測試、前端、資料庫與主控台，接著再進行一輪開放式的檢查，尋找基底類別、共用的 trait 與模組配置等模式。

該技能記載的是您的程式碼實際的做法，而不是它應該怎麼做。它只會記錄有充分支持、非預設的慣例，略過框架預設值以及 Pint 或 Rector 已經強制執行的任何內容，並回報真正混雜的模式，而不是將它們記錄下來。在寫入任何規則之前，該技能會呈現它發現的每項慣例及其支持證據，供您核准。如果您希望該技能在未經確認的情況下記錄所有發現的慣例，可以告訴它「yolo」。

<a name="disabling-project-rules"></a>
### 停用專案規則

專案規則預設為啟用。若要完全停用它們，請定義下列環境變數。這會移除 `record-rule` MCP 工具，並讓 Boost 停止管理 `.ai/rules` 目錄：

```ini
BOOST_RULES_ENABLED=false
```

<a name="documentation-api"></a>
## 說明文件 API

Laravel Boost 包含說明文件 API，為 AI 代理提供存取廣大知識庫的權限，其中包含超過 17,000 筆 Laravel 專屬資訊。此 API 使用搭配嵌入的語意搜尋，提供精確且符合情境的結果。

`Search Docs` MCP 工具讓代理查詢 Laravel 託管的說明文件 API 服務，依照您已安裝的套件擷取說明文件。Boost 的 AI 指南與技能會自動指示您的編碼代理使用此 API。

<div class="overflow-auto">

| 套件              | 支援的版本         |
| ----------------- | ------------------ |
| Laravel Framework | 10.x, 11.x, 12.x, 13.x |
| Filament          | 2.x, 3.x, 4.x, 5.x |
| Flux UI           | 2.x Free, 2.x Pro  |
| Inertia           | 1.x, 2.x           |
| Livewire          | 1.x, 2.x, 3.x, 4.x |
| Nova              | 4.x, 5.x           |
| Pest              | 3.x, 4.x           |
| Tailwind CSS      | 3.x, 4.x           |

</div>

<a name="extending-boost"></a>
## 擴充 Boost

Boost 開箱即支援許多熱門的 IDE 與 AI 代理。如果您的編碼工具尚未受到支援，您可以建立自己的代理並將其與 Boost 整合。

<a name="adding-support-for-other-ides-ai-agents"></a>
### 新增對其他 IDE／AI 代理的支援

若要為新的 IDE 或 AI 代理新增支援，請建立一個繼承 `Laravel\Boost\Install\Agents\Agent` 的類別，並依您的需求實作下列一或多個契約：

- `Laravel\Boost\Contracts\SupportsGuidelines` - 新增對 AI 指南的支援。
- `Laravel\Boost\Contracts\SupportsMcp` - 新增對 MCP 的支援。
- `Laravel\Boost\Contracts\SupportsSkills` - 新增對代理技能的支援。

<a name="writing-the-agent"></a>
#### 撰寫代理

```php
<?php

declare(strict_types=1);

namespace App;

use Laravel\Boost\Contracts\SupportsGuidelines;
use Laravel\Boost\Contracts\SupportsMcp;
use Laravel\Boost\Contracts\SupportsSkills;
use Laravel\Boost\Install\Agents\Agent;

class CustomAgent extends Agent implements SupportsGuidelines, SupportsMcp, SupportsSkills
{
    // Your implementation...
}
```

如需範例實作，請參閱 [ClaudeCode.php](https://github.com/laravel/boost/blob/main/src/Install/Agents/ClaudeCode.php)。

<a name="registering-the-agent"></a>
#### 註冊代理

在應用程式的 `App\Providers\AppServiceProvider` 的 `boot` 方法中註冊您的自訂代理：

```php
use Laravel\Boost\Boost;

public function boot(): void
{
    Boost::registerAgent('customagent', CustomAgent::class);
}
```

註冊之後，執行 `php artisan boost:install` 時就可以選取您的代理。
