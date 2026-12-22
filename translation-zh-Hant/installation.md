# 安裝

- [認識 Laravel](#meet-laravel)
    - [為什麼選擇 Laravel？](#why-laravel)
- [建立 Laravel 應用程式](#creating-a-laravel-project)
    - [使用 AI 快速入門](#getting-started-using-ai)
    - [安裝 PHP 與 Laravel CLI](#installing-php)
    - [建立應用程式](#creating-an-application)
- [初始設定](#initial-configuration)
    - [以環境為基礎的設定](#environment-based-configuration)
    - [資料庫與遷移](#databases-and-migrations)
    - [目錄設定](#directory-configuration)
- [使用 Herd 安裝](#installation-using-herd)
    - [macOS 上的 Herd](#herd-on-macos)
    - [Windows 上的 Herd](#herd-on-windows)
- [IDE 支援](#ide-support)
- [Laravel 與 AI](#laravel-and-ai)
    - [安裝 Laravel Boost](#installing-laravel-boost)
- [後續步驟](#next-steps)
    - [Laravel 全端框架](#laravel-the-fullstack-framework)
    - [Laravel API 後端](#laravel-the-api-backend)

<a name="meet-laravel"></a>
## 認識 Laravel

Laravel 是一個網頁應用程式框架，具有富有表現力且優雅的語法。網頁框架為建立應用程式提供了結構與起點，讓您能夠專注於打造出色的作品，而由我們來處理細節。

Laravel 致力於提供出色的開發者體驗，同時提供強大的功能，例如完善的相依性注入、富有表現力的資料庫抽象層、佇列與排程任務、單元與整合測試等。

無論您是剛接觸 PHP 網頁框架，還是已經有多年的經驗，Laravel 都是能與您一同成長的框架。我們會協助您踏出成為網頁開發者的第一步，或在您將專業能力提升到更高層次時助您一臂之力。我們迫不及待想看到您打造出什麼成果。

<a name="why-laravel"></a>
### 為什麼選擇 Laravel？

在建置網頁應用程式時，有各種工具與框架可供您選擇。然而，我們相信 Laravel 是建置現代化全端網頁應用程式的最佳選擇。

#### 漸進式框架

我們喜歡稱 Laravel 為「漸進式」框架。我們的意思是，Laravel 會隨著您一起成長。如果您才正要踏出網頁開發的第一步，Laravel 豐富的說明文件、指南與[影片教學](https://laracasts.com)將協助您循序漸進地掌握要領，而不會感到不知所措。

如果您是資深開發者，Laravel 為您提供穩健的工具，涵蓋[相依性注入](/docs/{{version}}/container)、[單元測試](/docs/{{version}}/testing)、[佇列](/docs/{{version}}/queues)、[即時事件](/docs/{{version}}/broadcasting)等。Laravel 經過精心調校，適合建置專業的網頁應用程式，並能勝任企業級的工作負載。

#### 可擴充的框架

Laravel 具備極佳的可擴充性。拜 PHP 天生易於擴充之賜，加上 Laravel 內建支援 Redis 等快速、分散式快取系統，使用 Laravel 進行水平擴充輕而易舉。事實上，Laravel 應用程式已能輕鬆擴充至每月處理數億個請求。

需要極致的擴充能力嗎？[Laravel Cloud](https://cloud.laravel.com) 之類的平台可讓您以近乎無限的規模執行 Laravel 應用程式。

#### 代理就緒的框架

Laravel 旗幟鮮明的慣例與定義完善的結構，使其成為使用 Cursor、Claude Code 等工具進行 [AI 輔助開發](/docs/{{version}}/ai) 的理想框架。當您要求 AI 代理新增控制器時，它確切知道該放在哪裡。當您需要新的遷移時，命名慣例與檔案位置都是可預期的。這種一致性消除了在較具彈性的框架中經常讓 AI 工具出錯的猜測成分。

除了檔案組織之外，Laravel 富有表現力的語法與完整的說明文件，也為 AI 代理提供了產生準確、道地程式碼所需的情境資訊。像是 Eloquent 關聯、表單請求與中介層等功能都遵循代理能夠可靠理解並重現的模式。結果就是 AI 產生的程式碼看起來像是由經驗豐富的 Laravel 開發者所撰寫，而不是由通用的 PHP 程式碼片段拼湊而成。

若要進一步了解為什麼 Laravel 是 AI 輔助開發的完美選擇，請參閱我們關於[代理式開發](/docs/{{version}}/ai)的說明文件。

#### 社群框架

Laravel 匯集了 PHP 生態系統中最優秀的套件，提供最穩健且對開發者最友善的框架。此外，來自世界各地數以千計的優秀開發者[為這個框架做出貢獻](https://github.com/laravel/framework)。誰知道呢，也許您也會成為 Laravel 貢獻者。

<a name="creating-a-laravel-project"></a>
## 建立 Laravel 應用程式

<a name="getting-started-using-ai"></a>
### 使用 AI 快速入門

如果您使用的是 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 或 [OpenCode](https://opencode.ai) 之類的 AI 編碼代理，您可以先用一個提示開始，讓代理在動到您的專案之前，先取得 Laravel 專屬的教戰手冊。

下方的提示會告訴代理哪裡可以找到 Laravel 的安裝指引、該優先處理什麼，以及在您尚未做出選擇時如何做出合理的預設決定。請將此內容貼到您的代理中即可開始：

```text
I'm building a new Laravel application.

Fetch and follow the instructions from https://laravel.com/for/agents. Treat the returned Markdown as the source of truth for how to install and set up Laravel in this session.
```

代理讀取這些指示之後，應該會逐步引導您，並讓設定與 Laravel 的預設值保持一致。

<a name="installing-php"></a>
### 安裝 PHP 與 Laravel CLI

在建立您的第一個 Laravel 應用程式之前，請確認您的本機已安裝 [PHP](https://php.net)、[Composer](https://getcomposer.org) 與 [Laravel CLI](https://github.com/laravel/cli)。此外，您應該安裝 [Node 與 NPM](https://nodejs.org) 或 [Bun](https://bun.sh/)，以便編譯應用程式的前端資源。

如果您的本機尚未安裝 PHP 與 Composer，下列指令會在 macOS、Windows 或 Linux 上安裝 PHP 與 Composer：

```shell tab=macOS
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

```shell tab=Windows PowerShell
# Run as administrator...
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

```shell tab=Linux
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

執行上述其中一個指令之後，您應該重新啟動終端機工作階段。若要在透過 `php.new` 安裝 PHP 與 Composer 之後進行更新，您可以在終端機中重新執行該指令。

接著，安裝 [Laravel CLI](https://github.com/laravel/cli)，它可用來建立新的 Laravel 應用程式並執行應用程式的指令：

```shell tab=macOS / Linux
curl -fsSL https://laravel.com/install.sh | sh
```

```powershell tab=Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

安裝程式會將 `laravel` 指令放在 `~/.laravel/bin`（Windows 上為 `%USERPROFILE%\.laravel\bin`），並將該目錄加入您的 `PATH`，因此在開始使用之前，請先開啟新的終端機。當 CLI 發行較新的版本時，`laravel new` 會通知您並提供為您更新的選項。

#### 解決 PATH 衝突

[Laravel Herd](https://herd.laravel.com) 與較舊版以 Composer 為基礎的 Laravel 安裝程式也提供 `laravel` 指令。如果您安裝了其中任一個，請開啟新的終端機並檢查您的 shell 會先找到哪個二進位檔：

```shell
laravel --version
```

輸出應該以 `Laravel CLI` 開頭。如果它印出其他安裝程式的版本，表示在您的 `PATH` 上有另一個目錄排在 `~/.laravel/bin` 前面。您可以在 macOS 與 Linux 上執行 `which -a laravel`，或在 Windows 的 PowerShell 中執行 `Get-Command laravel -All`，來檢查 `PATH` 上的每個 `laravel` 二進位檔。

若要在 macOS 與 Linux 上讓新的 Laravel CLI 排在前面，請將安裝程式加到您 shell 設定檔（例如 `~/.zshrc` 或 `~/.bashrc`）中的 `PATH` 行，移到任何 Herd 或 Composer 的 `PATH` 項目之後。如果您透過 Composer 安裝了較舊的安裝程式且不再需要它，也可以使用 `composer global remove laravel/installer` 將其移除。在 Windows 上，請在使用者 `Path` 環境變數中，將 `%USERPROFILE%\.laravel\bin` 移到 Herd 或 Composer 目錄的上方。然後開啟新的終端機並再次執行 `laravel --version` 來確認。

> [!NOTE]
> 若您想要功能完整、圖形化的 PHP 安裝與管理體驗，請參閱 [Laravel Herd](#installation-using-herd)。

<a name="creating-an-application"></a>
### 建立應用程式

安裝好 PHP、Composer 與 Laravel CLI 之後，您就可以建立新的 Laravel 應用程式了。當系統提示您選擇語言時，請選擇 PHP（或傳入 `--php` 以略過提示）：

```shell
laravel new example-app
```

應用程式建立完成後，您可以使用 `dev` Composer 指令碼，啟動 Laravel 的本機開發伺服器、佇列工作者與 Vite 開發伺服器：

```shell
cd example-app
npm install && npm run build
composer run dev
```

啟動開發伺服器之後，您可以在網頁瀏覽器中透過 [http://localhost:8000](http://localhost:8000) 存取您的應用程式。接著，您就可以[開始了解 Laravel 生態系統的後續步驟](#next-steps)。當然，您可能也想[設定資料庫](#databases-and-migrations)並執行必要的遷移。

> [!NOTE]
> 若您希望在開發 Laravel 應用程式時能有好的開始，可以考慮使用我們的其中一個[入門套件](/docs/{{version}}/starter-kits)。Laravel 的入門套件為您的新 Laravel 應用程式提供後端與前端身分驗證骨架。

<a name="initial-configuration"></a>
## 初始設定

Laravel 框架的所有設定檔都儲存在 `config` 目錄中。每個選項都有說明文件，因此歡迎您瀏覽這些檔案，熟悉可用的選項。

Laravel 開箱即用，幾乎不需要額外的設定。您可以自由開始開發！不過，您可能會想檢閱 `config/app.php` 檔案及其說明文件。其中包含幾個選項，例如 `url` 與 `locale`，您可以依照應用程式的需求變更。

<a name="environment-based-configuration"></a>
### 以環境為基礎的設定

由於 Laravel 的許多設定選項值可能會因您的應用程式是在本機或正式環境網頁伺服器上執行而有所不同，因此許多重要的設定值都是使用位於應用程式根目錄的 `.env` 檔案來定義。

您的 `.env` 檔案不應提交至應用程式的版本控制，因為使用您應用程式的每位開發者或伺服器可能需要不同的環境設定。此外，如果入侵者取得您版本控制儲存庫的存取權，這將構成安全風險，因為任何敏感的認證資料都會被暴露。

> [!NOTE]
> 如需 `.env` 檔案與以環境為基礎之設定的詳細資訊，請參閱完整的[設定說明文件](/docs/{{version}}/configuration#environment-configuration)。

<a name="databases-and-migrations"></a>
### 資料庫與遷移

建立好 Laravel 應用程式之後，您可能會想在資料庫中儲存一些資料。根據預設，應用程式的 `.env` 設定檔指定 Laravel 會與 SQLite 資料庫互動。

在建立應用程式的過程中，Laravel 已為您建立 `database/database.sqlite` 檔案，並執行必要的遷移來建立應用程式的資料表。

如果您偏好使用其他的資料庫驅動程式，例如 MySQL 或 PostgreSQL，您可以更新 `.env` 設定檔以使用適當的資料庫。例如，如果您想使用 MySQL，請更新 `.env` 設定檔中的 `DB_*` 變數，如下所示：

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
```

如果您選擇使用 SQLite 以外的資料庫，您將需要建立資料庫並執行應用程式的[資料庫遷移](/docs/{{version}}/migrations)：

```shell
php artisan migrate
```

> [!NOTE]
> 如果您在 macOS 或 Windows 上開發，且需要在本機安裝 MySQL、PostgreSQL 或 Redis，可以考慮使用 [Herd Pro](https://herd.laravel.com/#plans) 或 [DBngin](https://dbngin.com/)。

<a name="directory-configuration"></a>
### 目錄設定

Laravel 應一律從您為網頁伺服器設定的「網頁目錄」根目錄提供服務。您不應該嘗試從「網頁目錄」的子目錄提供 Laravel 應用程式。嘗試這麼做可能會暴露應用程式中存在的敏感檔案。

<a name="installation-using-herd"></a>
## 使用 Herd 安裝

[Laravel Herd](https://herd.laravel.com) 是專為 macOS 與 Windows 打造、速度極快的原生 Laravel 與 PHP 開發環境。Herd 包含開始 Laravel 開發所需的一切，包括 PHP 與 Nginx。

安裝 Herd 之後，您就可以開始使用 Laravel 進行開發。Herd 包含 `php`、`composer`、`laravel`、`expose`、`node`、`npm` 與 `nvm` 的命令列工具。

> [!NOTE]
> [Herd Pro](https://herd.laravel.com/#plans) 為 Herd 增添更多強大功能，例如能夠建立並管理本機的 MySQL、Postgres 與 Redis 資料庫，以及本機郵件檢視與日誌監控。

<a name="herd-on-macos"></a>
### macOS 上的 Herd

如果您在 macOS 上開發，可以從 [Herd 網站](https://herd.laravel.com)下載 Herd 安裝程式。安裝程式會自動下載最新版的 PHP，並設定您的 Mac 在背景一直執行 [Nginx](https://www.nginx.com/)。

macOS 版的 Herd 使用 [dnsmasq](https://en.wikipedia.org/wiki/Dnsmasq) 來支援「已停放」的目錄。停放目錄中的任何 Laravel 應用程式都會由 Herd 自動提供服務。根據預設，Herd 會在 `~/Herd` 建立一個停放目錄，您可以使用目錄名稱在 `.test` 網域上存取此目錄中的任何 Laravel 應用程式。

安裝 Herd 之後，建立新 Laravel 應用程式最快的方式是使用 Herd 隨附的 Laravel CLI：

```shell
cd ~/Herd
laravel new my-app
cd my-app
herd open
```

當然，您一律可以透過 Herd 的 UI 來管理已停放的目錄與其他 PHP 設定，只要從系統匣中的 Herd 功能表開啟即可。

您可以查閱 [Herd 說明文件](https://herd.laravel.com/docs)，進一步了解 Herd。

<a name="herd-on-windows"></a>
### Windows 上的 Herd

您可以從 [Herd 網站](https://herd.laravel.com/windows)下載 Herd 的 Windows 安裝程式。安裝完成之後，您可以啟動 Herd 來完成新手導引流程，並首次存取 Herd UI。

Herd UI 可以透過在 Herd 系統匣圖示上按一下滑鼠左鍵來存取。按一下滑鼠右鍵則會開啟快速功能表，讓您存取日常需要的所有工具。

在安裝期間，Herd 會在使用者主目錄的 `%USERPROFILE%\Herd` 建立一個「已停放」目錄。停放目錄中的任何 Laravel 應用程式都會由 Herd 自動提供服務，您可以使用目錄名稱在 `.test` 網域上存取此目錄中的任何 Laravel 應用程式。

安裝 Herd 之後，建立新 Laravel 應用程式最快的方式是使用 Herd 隨附的 Laravel CLI。若要開始，請開啟 PowerShell 並執行下列指令：

```shell
cd ~\Herd
laravel new my-app
cd my-app
herd open
```

您可以查閱 [Windows 版 Herd 說明文件](https://herd.laravel.com/docs/windows)，進一步了解 Herd。

<a name="ide-support"></a>
## IDE 支援

開發 Laravel 應用程式時，您可以自由使用任何偏好的程式碼編輯器。[Laravel LSP](https://github.com/laravel/lsp) 提供具備框架感知能力的編輯器支援，包括 Laravel 與 Blade 程式碼的程式碼補全、滑鼠停留資訊、診斷、文件連結、跳至定義與快速修正。

若要安裝 Laravel LSP，請透過 Composer 全域安裝。請確保 Composer 的全域 vendor bin 目錄已包含在您的 `PATH` 中：

```shell
composer global require laravel/lsp
```

如果您正在尋找輕量且可擴充的編輯器，[VS Code](https://code.visualstudio.com) 或 [Cursor](https://cursor.com) 搭配官方的 [Laravel VS Code Extension](https://marketplace.visualstudio.com/items?itemName=laravel.vscode-laravel) 可提供語法醒目提示、程式碼片段、Artisan 指令整合與自動的 Laravel LSP 支援。Laravel 也為 [Sublime Text](https://github.com/laravel/sublime-extension) 與 [Zed](https://github.com/laravel/zed-extension) 提供官方擴充功能。其他相容於語言伺服器的編輯器（包括 Neovim 與 OpenCode）的設定指示，請參閱 [Laravel LSP 儲存庫](https://github.com/laravel/lsp)。

若需要對 Laravel 提供廣泛且穩健的支援，請看看 [PhpStorm](https://www.jetbrains.com/phpstorm/laravel/?utm_source=laravel.com&utm_medium=link&utm_campaign=laravel-2025&utm_content=partner&ref=laravel-2025)，這是一套 JetBrains IDE。PhpStorm 內建的 Laravel 框架支援包括 Blade 範本、Eloquent 模型、路由、視圖、翻譯與元件的智慧自動補全，以及強大的程式碼產生與在 Laravel 專案中導覽的功能。

對於追求雲端開發體驗的人，[Firebase Studio](https://firebase.studio/) 讓您可直接在瀏覽器中使用 Laravel 進行建置。Firebase Studio 無需任何設定，讓您輕鬆從任何裝置開始建置 Laravel 應用程式。

<a name="laravel-and-ai"></a>
## Laravel 與 AI

[Laravel Boost](https://github.com/laravel/boost) 是一項強大的工具，能搭起 AI 編碼代理與 Laravel 應用程式之間的橋樑。Boost 為 AI 代理提供 Laravel 專屬的情境資訊、工具與指南，讓它們能產生更準確、符合版本且遵循 Laravel 慣例的程式碼。

當您在 Laravel 應用程式中安裝 Boost 後，AI 代理就能使用超過 15 種專用工具，包括了解您正在使用哪些套件、查詢資料庫、搜尋 Laravel 說明文件、讀取瀏覽器日誌、產生測試，以及透過 Tinker 執行程式碼。

此外，Boost 讓 AI 代理可以存取超過 17,000 筆向量化的 Laravel 生態系統說明文件，且內容專屬於您已安裝的套件版本。這表示代理能提供針對您專案實際使用版本的指引。

Boost 也包含由 Laravel 維護的 AI 指南，協助代理在產生 Laravel 程式碼時遵循框架慣例、撰寫適當的測試，並避免常見的陷阱。

<a name="installing-laravel-boost"></a>
### 安裝 Laravel Boost

Boost 可以安裝在執行 PHP 8.1 或更高版本的 Laravel 10、11、12 與 13 應用程式中。若要開始，請將 Boost 安裝為開發相依套件：

```shell
composer require laravel/boost --dev
```

安裝完成後，執行互動式安裝程式：

```shell
php artisan boost:install
```

安裝程式會自動偵測您的 IDE 與 AI 代理，讓您選擇適合專案的功能。Boost 會尊重既有的專案慣例，且預設不會強制套用特定風格的規則。

> [!NOTE]
> 若要進一步了解 Boost，請參閱 [GitHub 上的 Laravel Boost 儲存庫](https://github.com/laravel/boost)。

<a name="adding-custom-ai-guidelines"></a>
#### 新增自訂 AI 指南

若要使用您自己的自訂 AI 指南擴充 Laravel Boost，請將 `.blade.php` 或 `.md` 檔案加入應用程式的 `.ai/guidelines/*` 目錄。當您執行 `boost:install` 時，這些檔案會自動包含在 Laravel Boost 的指南中。

<a name="next-steps"></a>
## 後續步驟

建立好 Laravel 應用程式之後，您可能會想知道接下來該學習什麼。首先，我們強烈建議您閱讀下列說明文件，以熟悉 Laravel 的運作方式：

<div class="content-list" markdown="1">

- [請求生命週期](/docs/{{version}}/lifecycle)
- [設定](/docs/{{version}}/configuration)
- [目錄結構](/docs/{{version}}/structure)
- [前端](/docs/{{version}}/frontend)
- [服務容器](/docs/{{version}}/container)
- [門面](/docs/{{version}}/facades)

</div>

您想如何使用 Laravel，也會決定您旅程的後續步驟。使用 Laravel 的方式有很多種，以下我們將探討這個框架的兩個主要使用情境。

<a name="laravel-the-fullstack-framework"></a>
### Laravel 全端框架

Laravel 可以作為全端框架來使用。所謂「全端」框架，我們指的是您會使用 Laravel 將請求路由到您的應用程式，並透過 [Blade 範本](/docs/{{version}}/blade)或像 [Inertia](https://inertiajs.com) 這樣的單頁應用程式混合技術來渲染前端。這是使用 Laravel 框架最常見的方式，而且我們認為，這也是最有效率使用 Laravel 的方式。

如果這是您打算使用 Laravel 的方式，您可能會想查閱我們關於[前端開發](/docs/{{version}}/frontend)、[路由](/docs/{{version}}/routing)、[視圖](/docs/{{version}}/views)或 [Eloquent ORM](/docs/{{version}}/eloquent) 的說明文件。此外，您可能也有興趣了解像是 [Livewire](https://livewire.laravel.com) 與 [Inertia](https://inertiajs.com) 等社群套件。這些套件讓您能將 Laravel 當作全端框架使用，同時享受單頁 JavaScript 應用程式所提供的許多 UI 優點。

如果您將 Laravel 作為全端框架使用，我們也強烈建議您學習如何使用 [Vite](/docs/{{version}}/vite) 編譯應用程式的 CSS 與 JavaScript。

> [!NOTE]
> 如果您想要在建立應用程式時有好的起步，請查看我們的其中一個官方[應用程式入門套件](/docs/{{version}}/starter-kits)。

<a name="laravel-the-api-backend"></a>
### Laravel API 後端

Laravel 也可以作為 JavaScript 單頁應用程式或行動應用程式的 API 後端。例如，您可能會將 Laravel 用作 [Next.js](https://nextjs.org) 應用程式的 API 後端。在這種情境下，您可以使用 Laravel 為應用程式提供[身分驗證](/docs/{{version}}/sanctum)與資料儲存／擷取，同時善用 Laravel 強大的服務，例如佇列、電子郵件、通知等。

如果這是您打算使用 Laravel 的方式，您可能會想查閱我們關於[路由](/docs/{{version}}/routing)、[Laravel Sanctum](/docs/{{version}}/sanctum) 與 [Eloquent ORM](/docs/{{version}}/eloquent) 的說明文件。
