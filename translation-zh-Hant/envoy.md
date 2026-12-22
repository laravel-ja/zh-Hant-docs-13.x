# Laravel Envoy

- [簡介](#introduction)
- [安裝](#installation)
- [撰寫任務](#writing-tasks)
    - [定義任務](#defining-tasks)
    - [多部伺服器](#multiple-servers)
    - [初始設定](#setup)
    - [變數](#variables)
    - [故事](#stories)
    - [Hooks](#completion-hooks)
- [執行任務](#running-tasks)
    - [確認任務執行](#confirming-task-execution)
- [通知](#notifications)
    - [Slack](#slack)
    - [Discord](#discord)
    - [Telegram](#telegram)
    - [Microsoft Teams](#microsoft-teams)

<a name="introduction"></a>
## 簡介

[Laravel Envoy](https://github.com/laravel/envoy) 是一套用於在您的遠端伺服器上執行常見任務的工具。使用 [Blade](/docs/{{version}}/blade) 風格的語法，您可以輕鬆地為部署、Artisan 指令等項目設定任務。目前，Envoy 僅支援 Mac 與 Linux 作業系統。不過，透過 [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10) 也可以使用 Windows。

<a name="installation"></a>
## 安裝

首先，請使用 Composer 套件管理員將 Envoy 安裝到您的專案中：

```shell
composer require laravel/envoy --dev
```

Envoy 安裝完成後，Envoy 二進位檔就會位於您應用程式的 `vendor/bin` 目錄中：

```shell
php vendor/bin/envoy
```

<a name="writing-tasks"></a>
## 撰寫任務

<a name="defining-tasks"></a>
### 定義任務

任務是 Envoy 的基本組成單位。任務定義了當任務被叫用時，應在您的遠端伺服器上執行的 shell 指令。例如，您可能會定義一個在所有應用程式的佇列工作者伺服器上執行 `php artisan queue:restart` 指令的任務。

您所有的 Envoy 任務都應定義在應用程式根目錄的 `Envoy.blade.php` 檔案中。以下是一個可讓您開始使用的範例：

```blade
@servers(['web' => ['user@192.168.1.1'], 'workers' => ['user@192.168.1.2']])

@task('restart-queues', ['on' => 'workers'])
    cd /home/user/example.com
    php artisan queue:restart
@endtask
```

如您所見，`@servers` 陣列定義在檔案頂端，讓您可以透過任務宣告的 `on` 選項來參照這些伺服器。`@servers` 宣告應一律放在單一行中。在您的 `@task` 宣告中，您應放置當任務被叫用時，應在您的伺服器上執行的 shell 指令。

<a name="local-tasks"></a>
#### 本地任務

您可以將伺服器的 IP 位址指定為 `127.0.0.1`，以強制指令碼在您的本機電腦上執行：

```blade
@servers(['localhost' => '127.0.0.1'])
```

<a name="importing-envoy-tasks"></a>
#### 匯入 Envoy 任務

使用 `@import` 指令，您可以匯入其他 Envoy 檔案，使其故事與任務新增至您的檔案中。檔案匯入後，您就可以執行其中包含的任務，就像它們定義在您自己的 Envoy 檔案中一樣：

```blade
@import('vendor/package/Envoy.blade.php')
```

<a name="multiple-servers"></a>
### 多部伺服器

Envoy 讓您能夠輕鬆地在多部伺服器上執行任務。首先，請將額外的伺服器新增至您的 `@servers` 宣告中。每部伺服器都應指派一個唯一的名稱。定義好額外的伺服器之後，您就可以在任務的 `on` 陣列中列出每部伺服器：

```blade
@servers(['web-1' => '192.168.1.1', 'web-2' => '192.168.1.2'])

@task('deploy', ['on' => ['web-1', 'web-2']])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate --force
@endtask
```

<a name="parallel-execution"></a>
#### 平行執行

根據預設，任務會依序在每部伺服器上執行。換句話說，任務會在第一部伺服器上執行完畢後，才繼續在第二部伺服器上執行。如果您想要平行地在多部伺服器上執行任務，請在您的任務宣告中新增 `parallel` 選項：

```blade
@servers(['web-1' => '192.168.1.1', 'web-2' => '192.168.1.2'])

@task('deploy', ['on' => ['web-1', 'web-2'], 'parallel' => true])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate --force
@endtask
```

<a name="setup"></a>
### 初始設定

有時，您可能需要在執行 Envoy 任務之前執行任意的 PHP 程式碼。您可以使用 `@setup` 指令來定義一個應在您的任務之前執行的 PHP 程式碼區塊：

```blade
@setup
    $now = new DateTime;
@endsetup
```

如果您需要在任務執行之前引入其他 PHP 檔案，可以在 `Envoy.blade.php` 檔案的頂端使用 `@include` 指令：

```blade
@include('vendor/autoload.php')

@task('restart-queues')
    # ...
@endtask
```

<a name="variables"></a>
### 變數

如有需要，您可以在叫用 Envoy 時於命令列上指定引數，以將引數傳遞給 Envoy 任務：

```shell
php vendor/bin/envoy run deploy --branch=master
```

您可以使用 Blade 的「echo」語法，在您的任務中存取這些選項。您也可以在任務中定義 Blade `if` 陳述式與迴圈。例如，讓我們在執行 `git pull` 指令之前確認 `$branch` 變數是否存在：

```blade
@servers(['web' => ['user@192.168.1.1']])

@task('deploy', ['on' => 'web'])
    cd /home/user/example.com

    @if ($branch)
        git pull origin {{ $branch }}
    @endif

    php artisan migrate --force
@endtask
```

<a name="stories"></a>
### 故事

故事會將一組任務群組在一個方便的名稱之下。例如，`deploy` 故事可以透過在其定義中列出任務名稱，來執行 `update-code` 與 `install-dependencies` 任務：

```blade
@servers(['web' => ['user@192.168.1.1']])

@story('deploy')
    update-code
    install-dependencies
@endstory

@task('update-code')
    cd /home/user/example.com
    git pull origin master
@endtask

@task('install-dependencies')
    cd /home/user/example.com
    composer install
@endtask
```

故事撰寫完成後，您可以用叫用任務的相同方式來叫用它：

```shell
php vendor/bin/envoy run deploy
```

<a name="completion-hooks"></a>
### Hooks

當任務與故事執行時，會執行多個 hook。Envoy 支援的 hook 類型為 `@before`、`@after`、`@error`、`@success` 與 `@finished`。這些 hook 中的所有程式碼都會被解譯為 PHP 並在本機執行，而不是在您的任務所互動的遠端伺服器上執行。

您可以視需要定義任意數量的上述每種 hook。它們會依其在您的 Envoy 指令碼中出現的順序執行。

<a name="hook-before"></a>
#### `@before`

在每次執行任務之前，您的 Envoy 指令碼中註冊的所有 `@before` hook 都會執行。`@before` hook 會接收即將執行之任務的名稱：

```blade
@before
    if ($task === 'deploy') {
        // ...
    }
@endbefore
```

<a name="completion-after"></a>
#### `@after`

在每次執行任務之後，您的 Envoy 指令碼中註冊的所有 `@after` hook 都會執行。`@after` hook 會接收已執行之任務的名稱：

```blade
@after
    if ($task === 'deploy') {
        // ...
    }
@endafter
```

<a name="completion-error"></a>
#### `@error`

在每次任務失敗（以大於 `0` 的狀態碼結束）之後，您的 Envoy 指令碼中註冊的所有 `@error` hook 都會執行。`@error` hook 會接收已執行之任務的名稱：

```blade
@error
    if ($task === 'deploy') {
        // ...
    }
@enderror
```

<a name="completion-success"></a>
#### `@success`

如果所有任務都已執行且沒有發生錯誤，您的 Envoy 指令碼中註冊的所有 `@success` hook 都會執行：

```blade
@success
    // ...
@endsuccess
```

<a name="completion-finished"></a>
#### `@finished`

在所有任務都執行完畢之後（無論結束狀態為何），所有 `@finished` hook 都會執行。`@finished` hook 會接收已完成任務的狀態碼，該狀態碼可以是 `null` 或大於等於 `0` 的 `integer`：

```blade
@finished
    if ($exitCode > 0) {
        // There were errors in one of the tasks...
    }
@endfinished
```

<a name="running-tasks"></a>
## 執行任務

若要執行定義在應用程式 `Envoy.blade.php` 檔案中的任務或故事，請執行 Envoy 的 `run` 指令，並傳入您想要執行的任務或故事名稱。Envoy 會執行該任務，並在任務執行期間顯示來自您的遠端伺服器的輸出：

```shell
php vendor/bin/envoy run deploy
```

<a name="confirming-task-execution"></a>
### 確認任務執行

如果您想要在您的伺服器上執行特定任務之前被提示確認，您應該在您的任務宣告中新增 `confirm` 指令。此選項對於具破壞性的操作特別有用：

```blade
@task('deploy', ['on' => 'web', 'confirm' => true])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate
@endtask
```

<a name="notifications"></a>
## 通知

<a name="slack"></a>
### Slack

Envoy 支援在每個任務執行後傳送通知至 [Slack](https://slack.com)。`@slack` 指令接受一個 Slack hook URL 與一個頻道／使用者名稱。您可以透過在您的 Slack 控制面板中建立「Incoming WebHooks」整合來取得您的 webhook URL。

您應將完整的 webhook URL 作為傳給 `@slack` 指令的第一個引數。傳給 `@slack` 指令的第二個引數應為頻道名稱（`#channel`）或使用者名稱（`@user`）：

```blade
@finished
    @slack('webhook-url', '#bots')
@endfinished
```

根據預設，Envoy 通知會將一則描述已執行任務的訊息傳送至通知頻道。不過，您可以將第三個引數傳給 `@slack` 指令，以您的自訂訊息覆寫此訊息：

```blade
@finished
    @slack('webhook-url', '#bots', 'Hello, Slack.')
@endfinished
```

<a name="discord"></a>
### Discord

Envoy 也支援在每個任務執行後傳送通知至 [Discord](https://discord.com)。`@discord` 指令接受一個 Discord hook URL 與一則訊息。您可以透過在您的伺服器設定中建立「Webhook」並選擇 webhook 應張貼至哪個頻道，來取得您的 webhook URL。您應將完整的 Webhook URL 傳入 `@discord` 指令：

```blade
@finished
    @discord('discord-webhook-url')
@endfinished
```

<a name="telegram"></a>
### Telegram

Envoy 也支援在每個任務執行後傳送通知至 [Telegram](https://telegram.org)。`@telegram` 指令接受一個 Telegram Bot ID 與一個 Chat ID。您可以透過使用 [BotFather](https://t.me/botfather) 建立新的 bot 來取得您的 Bot ID。您可以使用 [@username_to_id_bot](https://t.me/username_to_id_bot) 取得有效的 Chat ID。您應將完整的 Bot ID 與 Chat ID 傳入 `@telegram` 指令：

```blade
@finished
    @telegram('bot-id','chat-id')
@endfinished
```

<a name="microsoft-teams"></a>
### Microsoft Teams

Envoy 也支援在每個任務執行後傳送通知至 [Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams)。`@microsoftTeams` 指令接受一個 Teams Webhook（必填）、一則訊息、主題色彩（success、info、warning、error）與一個選項陣列。您可以透過建立新的 [incoming webhook](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook) 來取得您的 Teams Webhook。Teams API 有許多其他屬性可用來自訂您的訊息方塊，例如標題、摘要與區段。您可以在 [Microsoft Teams 說明文件](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/connectors-using?tabs=cURL#example-of-connector-message) 中找到更多資訊。您應將完整的 Webhook URL 傳入 `@microsoftTeams` 指令：

```blade
@finished
    @microsoftTeams('webhook-url')
@endfinished
```
