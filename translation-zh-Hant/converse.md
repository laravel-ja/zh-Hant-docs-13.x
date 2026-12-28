# Laravel Converse

- [簡介](#introduction)
- [安裝](#installation)
- [設定](#configuration)
    - [Webhooks](#webhooks)
    - [佇列](#queues)
    - [速率限制](#rate-limits)
    - [資料庫、快取與儲存](#database-and-cache)
- [平台](#platforms)
    - [Slack](#slack)
    - [Telegram](#telegram)
    - [GitHub](#github)
    - [Microsoft Teams](#microsoft-teams)
- [定義機器人](#defining-bots)
    - [從終端機聊天](#chatting-from-the-terminal)
    - [去抖動訊息](#debouncing-messages)
    - [中介層](#middleware)
- [AI 代理](#ai-agents)
    - [代理機器人](#agent-bots)
    - [代理工具](#agent-tools)
    - [工具核准](#tool-approvals)
    - [排程輪次](#scheduled-turns)
    - [向代理提示](#prompting-agents)
- [處理常式](#handlers)
    - [建立處理常式](#creating-handlers)
    - [機器人事件](#bot-events)
    - [連結平台帳號](#linking-platform-accounts)
    - [訂閱](#subscriptions)
    - [批次訊息](#batched-messages)
    - [結合代理與處理常式](#combining-agents-and-handlers)
- [討論串](#threads)
    - [傳送訊息](#sending-messages)
    - [編輯、刪除與回應](#editing-deleting-and-reacting)
    - [輸入中指示](#typing-indicators)
    - [討論串中繼資料](#thread-metadata)
    - [訊息記錄](#message-history)
    - [頻道與直接訊息](#channels-and-direct-messages)
    - [支援功能](#capabilities)
- [卡片](#cards)
    - [處理按鈕點擊](#handling-button-clicks)
    - [選單](#menus)
    - [連結按鈕](#link-buttons)
    - [原始平台酬載](#raw-platform-payloads)
- [附件](#attachments)
- [網頁聊天](#web-chat)
    - [渲染聊天介面](#rendering-the-chat)
    - [執行網頁輪次](#running-web-turns)
    - [分頁訊息](#paginating-messages)
    - [開始新討論串](#starting-new-threads)
    - [從瀏覽器傳送訊息](#sending-messages-from-the-browser)
    - [從瀏覽器傳送檔案](#sending-files-from-the-browser)
    - [在瀏覽器中核准工具](#approving-tools-in-the-browser)
    - [對聊天訊息回應](#reacting-to-the-chat)
    - [處理錯誤](#handling-errors)
    - [識別網頁使用者](#identifying-web-users)
    - [允許訪客](#allowing-guests)
    - [建立您自己的聊天介面](#building-your-own-chat)
- [自訂驅動程式](#custom-drivers)
- [修剪討論串](#pruning-threads)
- [測試](#testing)
    - [測試網頁聊天](#testing-web-chats)

<a name="introduction"></a>
## 簡介

[Laravel Converse](https://github.com/laravel/converse) 提供統一的 API，讓您建構可在 Slack、Telegram、GitHub、Microsoft Teams 以及您自己應用程式的網頁之間溝通的聊天機器人。您只需撰寫一次機器人，Converse 便會處理每個平台的 Webhook、討論串與訊息格式。

例如，您可以建構一個支援機器人，在團隊的 Slack 頻道中回答問題、回覆新的 GitHub issue，並在應用程式的說明頁面上與客戶對談。Converse 也整合了 [Laravel AI SDK](/docs/{{version}}/ai-sdk)，因此 AI 代理可以回答您機器人的訊息，而 Converse 則負責管理對話記憶、輸入中指示、[工具](#agent-tools)與[工具核准](#tool-approvals)。

如果您要從頭開始新的代理專案，請查看 [Agent Kit](/docs/{{version}}/agent-kit)，它已隨附設定完成的 Converse 與 AI SDK。

<a name="installation"></a>
## 安裝

Converse 需要 PHP 8.4 或更高版本。請透過 Composer 將它安裝到您的應用程式中：

```shell
composer require laravel/converse
```

接著，執行 `converse:install` Artisan 指令：

```shell
php artisan converse:install
```

此指令會發佈 `config/converse.php`、`routes/bot.php` 以及 Converse 與 AI SDK 的遷移檔案。它也會在 `app/Ai/Agents` 中產生一個 `Assistant` 代理、將它註冊為 `assistant` 機器人，並詢問是否要執行您的資料庫遷移。

安裝期間，指令會詢問您是否打算建構網頁聊天。回答是，會將 `assistant` 機器人註冊到 `web` 連線，並在使用 Vue 或 React 的 Inertia 應用程式中，建立[網頁聊天指南](#web-chat)所述聊天頁面的基本架構。回答否，則 `assistant` 不會有平台連線，直到您在 `routes/bot.php` 中加入連線為止。您也可以傳入 `--without-web` 來略過此提示。

`Assistant` 代理使用 AI SDK 的預設服務提供者，因此請將您服務提供者的認證資料（例如 `OPENAI_API_KEY`）加入 `.env`。若要設定其他服務提供者，請查看 [AI SDK 設定指南](/docs/{{version}}/ai-sdk#configuration)。

安裝 Converse 後，您可以直接在終端機中以 `php artisan converse:chat assistant` 測試 `assistant` 機器人。若要深入瞭解終端機聊天的選項，請查看[從終端機聊天](#chatting-from-the-terminal)。

> [!WARNING]
> Converse 會在您的佇列上處理來自聊天平台與網頁聊天的訊息，因此您的機器人只有在[佇列工作者](/docs/{{version}}/queues#running-the-queue-worker)執行時才會回覆。

<a name="configuration"></a>
## 設定

Converse 將其設定儲存在 `config/converse.php`。其中的 `connections` 陣列會將每個驅動程式與單一平台帳號的認證資料配對，並在開始時為每個支援的平台提供一個連線：

```php
'connections' => [
    'slack' => [
        'driver' => 'slack',
        'bot_token' => env('SLACK_BOT_TOKEN'),
        'webhook_secret' => env('SLACK_WEBHOOK_SECRET'),
    ],

    'telegram' => [
        'driver' => 'telegram',
        'bot_token' => env('TELEGRAM_BOT_TOKEN'),
        'bot_username' => env('TELEGRAM_BOT_USERNAME'),
        'webhook_secret' => env('TELEGRAM_WEBHOOK_SECRET'),
    ],

    'github' => [
        'driver' => 'github',
        'app_id' => env('GITHUB_APP_ID'),
        'private_key' => env('GITHUB_PRIVATE_KEY'),
        'webhook_secret' => env('GITHUB_WEBHOOK_SECRET'),
    ],

    'teams' => [
        'driver' => 'teams',
        'client_id' => env('TEAMS_CLIENT_ID'),
        'client_secret' => env('TEAMS_CLIENT_SECRET'),
        'tenant_id' => env('TEAMS_TENANT_ID'),
    ],

    'web' => [
        'driver' => 'web',
        // ...
    ],
],
```

由於每個連線代表一個帳號，您可以使用相同的驅動程式定義多個連線，例如為不同的 Slack 工作區建立兩個 Slack 連線。若要瞭解 `web` 連線的選項，請查看[執行網頁輪次](#running-web-turns)。

<a name="webhooks"></a>
### Webhooks

每個機器人會在其連線的下列 URL 接收 Webhook：

```text
{APP_URL}/converse/{bot}/{connection}
```

例如，名為 `support` 的機器人會在 `/converse/support/slack` 接收 Slack Webhook。Converse 會立即驗證並確認每個傳入的 Webhook，然後在您的佇列上處理該事件。

機器人只會接受在 `routes/bot.php` 中[註冊於該機器人](#defining-bots)的連線所傳來的 Webhook。對於傳送到任何未註冊連線的 Webhook（包括平台的驗證請求），Converse 會傳回 `404` 狀態碼。請先在其連線上註冊機器人，再設定該平台。

<a name="queues"></a>
### 佇列

除非您使用 `CONVERSE_QUEUE_CONNECTION` 與 `CONVERSE_QUEUE_NAME` 覆寫，否則 Converse 會使用您應用程式的預設佇列連線與佇列名稱：

```ini
CONVERSE_QUEUE_CONNECTION=redis
CONVERSE_QUEUE_NAME=converse
```

用來回答機器人訊息的佇列任務預設會在 60 秒後逾時。如果您的代理會呼叫數個執行緩慢的工具，請使用 `CONVERSE_TURN_TIMEOUT` 提高此限制，並讓佇列連線的 [`retry_after`](/docs/{{version}}/queues#job-expiration) 值保持高於該逾時時間：

```ini
CONVERSE_TURN_TIMEOUT=180
```

此逾時也適用於網頁聊天輪次，詳見[執行網頁輪次](#running-web-turns)。

<a name="rate-limits"></a>
### 速率限制

當 Slack、Telegram、GitHub 或 Microsoft Teams 對 API 請求施加速率限制時，Converse 會依平台要求的時間長度等待後再重試。對於短暫的等待（預設最多 5 秒），Converse 會暫停該任務並就地重試請求。您可以將 `rate_limit_wait` 加入 `config/converse.php` 的 `turns` 陣列來調整此臨界值：

```php
'turns' => [
    // ...
    'rate_limit_wait' => 10,
],
```

若等待時間較長，Converse 會將該任務釋放回您的[佇列](#queues)，以便在等待時間到期後再次執行；它也會將受速率限制的動作、回應與指令釋放回佇列。每個任務預設最多有 3 次嘗試，您可以透過 `turns` 陣列中的 `max_attempts` 變更。一旦嘗試次數用盡，Converse 會捨棄該輪次，而不傳送失敗訊息。由於 `sync`、`deferred` 與 `background` 佇列驅動程式無法延遲任務，這些驅動程式上受速率限制的任務會立即失敗，而 Converse 會在下一則訊息抵達時重新處理其訊息。

重試的處理常式會從頭開始執行，因此會重新傳送它在觸及速率限制前已傳送的任何訊息。對於代理機器人，Converse 會快取已完成的回覆，並在下次嘗試時傳送，而不會再次提示代理，除非在此期間有新的訊息抵達。

在輪次之外（例如在您自己的佇列任務中），受速率限制的請求會擲出 `RateLimitedException`。請呼叫其 `retryAfter` 方法來取得要等待的秒數：

```php
use Laravel\Converse\Exceptions\RateLimitedException;

try {
    $thread->send('Your deployment finished.');
} catch (RateLimitedException $exception) {
    $this->release($exception->retryAfter());
}
```

<a name="database-and-cache"></a>
### 資料庫、快取與儲存

Converse 會將討論串與訊息儲存在您應用程式的預設資料庫連線上，並使用預設的快取存放區在機器人回答時鎖定每個討論串。快取存放區必須支援[原子鎖定](/docs/{{version}}/cache#atomic-locks)；若您在多部伺服器上執行佇列工作者，每個工作者都必須共用相同的快取存放區。請設定 `CONVERSE_DB_CONNECTION` 與 `CONVERSE_CACHE_STORE` 來選擇不同的資料庫連線或快取存放區：

```ini
CONVERSE_DB_CONNECTION=pgsql
CONVERSE_CACHE_STORE=redis
```

Converse 會將[使用者傳送的檔案](#attachments)儲存到您應用程式的預設檔案系統磁碟。由於佇列工作者會在處理訊息時儲存每個檔案，而您的網頁伺服器之後可能會將它提供給瀏覽器，這兩個程序必須都能存取同一個磁碟。當您的佇列工作者與網頁伺服器在不同的伺服器上執行時（例如在 [Laravel Cloud](https://cloud.laravel.com) 上），請將附件儲存在物件儲存體中，例如 S3 儲存桶。

<a name="platforms"></a>
## 平台

Converse 隨附 Slack、Telegram、GitHub 與 Microsoft Teams 的驅動程式。每個平台都需要自己的認證資料，並會將 Webhook 傳送到公開的 HTTPS URL，例如您的 [Laravel Cloud](https://cloud.laravel.com) 網域，或來自 [Laravel Herd](https://herd.laravel.com)、[Expose](https://expose.dev) 或 [Ngrok](https://ngrok.com/) 的通道。

執行 `converse:setup` Artisan 指令來連接平台，並將其認證資料寫入您本機的 `.env` 檔案。如果 Webhook URL 指向已部署的環境，請將這些變數一併複製到您的正式環境。您可以在 URL 變更時隨時重新執行 `converse:setup`；當多個機器人共用一個連線時，請傳入 `--bot`。

<a name="slack"></a>
### Slack

連接 Slack 機器人最快的方式是使用 `converse:setup`。請先確認您已[在 `slack` 連線上註冊機器人](#webhooks)，然後執行：

```shell
php artisan converse:setup slack
```

此指令會使用應用程式設定權杖來建立 Slack App，您可以在 [api.slack.com/apps](https://api.slack.com/apps) 的 **Your App Configuration Tokens** 之下產生該權杖。Converse 不會儲存該權杖。在您安裝應用程式並貼上其機器人權杖後，此指令會將 `SLACK_BOT_TOKEN` 與 `SLACK_WEBHOOK_SECRET` 寫入 `.env`，並將應用程式指向您的 Webhook URL，Slack 會立即驗證該 URL。

<a name="configuring-slack-manually"></a>
#### 手動設定 Slack

如果您偏好自行建立 Slack App，請先確認您的應用程式可透過公開的 HTTPS URL 連線，且您的機器人已[在 `slack` 連線上註冊](#webhooks)，因為 Slack 會在您建立應用程式後立即傳送驗證請求。在本機開發時，請使用通道（例如 [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)、[Expose](https://expose.dev) 或 [Ngrok](https://ngrok.com/)）來公開您的應用程式。

開啟 [api.slack.com/apps](https://api.slack.com/apps)，點擊 **Create New App**，選擇 **From a manifest**，然後選取您的工作區。貼上下列 manifest，將 `support` 取代為您機器人的名稱，並將每個 URL 取代為您機器人的 [Webhook URL](#webhooks)：

```json
{
    "display_information": {
        "name": "support"
    },
    "features": {
        "app_home": {
            "home_tab_enabled": false,
            "messages_tab_enabled": true,
            "messages_tab_read_only_enabled": false
        },
        "bot_user": {
            "display_name": "support",
            "always_online": true
        },
        "agent_view": {
            "agent_description": "Answers questions from the support team."
        },
        "slash_commands": [
            {
                "command": "/support",
                "url": "https://example.com/converse/support/slack",
                "description": "Talk to the support bot",
                "should_escape": false
            }
        ]
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "app_mentions:read",
                "assistant:write",
                "channels:history",
                "channels:read",
                "chat:write",
                "chat:write.public",
                "commands",
                "files:read",
                "files:write",
                "groups:history",
                "groups:read",
                "im:history",
                "im:read",
                "im:write",
                "mpim:history",
                "mpim:read",
                "reactions:read",
                "reactions:write",
                "users:read"
            ]
        },
        "pkce_enabled": false
    },
    "settings": {
        "event_subscriptions": {
            "request_url": "https://example.com/converse/support/slack",
            "bot_events": [
                "app_mention",
                "message.channels",
                "message.groups",
                "message.im",
                "message.mpim",
                "reaction_added",
                "reaction_removed"
            ]
        },
        "interactivity": {
            "is_enabled": true,
            "request_url": "https://example.com/converse/support/slack"
        },
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false,
        "is_mcp_enabled": false
    }
}
```

建立 Slack App 後，Slack 會警告請求 URL 尚未驗證。這是預期中的情況，因為在您設定簽章密鑰之前，Converse 會拒絕 Slack 的驗證請求。

在您的工作區中安裝 Slack App，然後從 **Install App** 複製「Bot User OAuth Token」，並從 **Basic Information** 複製「Signing Secret」到您的環境變數中：

```ini
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_WEBHOOK_SECRET=your-signing-secret
```

重新部署您的應用程式，然後在 **App Manifest** 頁面的警告中點擊 **Click here to verify**。Slack 會重新傳送驗證挑戰，而 Converse 會確認該端點。

接著，在每個頻道中傳送 `/invite @support`，將機器人邀請到它應讀取的每個頻道。機器人不需要邀請即可接收直接訊息。每當您變更 Slack App 的範圍時，請在您的工作區中重新安裝該應用程式。

您的機器人只有在其[處理常式](#creating-handlers)實作 `HandlesCommands` 時，才會回應 manifest 中的 `/support` 斜線指令，因為代理機器人不會自行回應斜線指令。如果您不需要斜線指令，請從 manifest 中移除 `slash_commands` 區塊。

<a name="telegram"></a>
### Telegram

連接 Telegram 機器人最快的方式是使用 `converse:setup`。請先確認您已[在 `telegram` 連線上註冊機器人](#webhooks)，然後執行：

```shell
php artisan converse:setup telegram
```

此指令會引導您透過 [@BotFather](https://t.me/botfather) 建立機器人、將 `TELEGRAM_BOT_TOKEN`、`TELEGRAM_BOT_USERNAME` 與 `TELEGRAM_WEBHOOK_SECRET` 寫入 `.env`，並向 Telegram 註冊您機器人的 Webhook URL。

<a name="configuring-telegram-manually"></a>
#### 手動設定 Telegram

如果您偏好自行設定機器人，請傳送 `/newbot` 給 [@BotFather](https://t.me/botfather)。將機器人的權杖、不含 `@` 的使用者名稱，以及隨機的 Webhook 密鑰加入 `.env`。Telegram 允許密鑰中包含字母、數字、底線與連字號：

```ini
TELEGRAM_BOT_TOKEN=123456789:your-bot-token
TELEGRAM_BOT_USERNAME=support_bot
TELEGRAM_WEBHOOK_SECRET=your-random-secret
```

接著，向 Telegram 註冊機器人的 Webhook URL 與密鑰，並替換為您的機器人權杖、Webhook URL 與密鑰：

```shell
curl -X POST "https://api.telegram.org/bot<your-bot-token>/setWebhook" \
    -d "url=https://example.com/converse/support/telegram" \
    -d "secret_token=<your-webhook-secret>" \
    -d "allowed_updates=[\"message\",\"edited_message\",\"channel_post\",\"edited_channel_post\",\"callback_query\",\"message_reaction\"]"
```

根據預設，Telegram 的隱私模式會將機器人限制為只能接收直接指向它的群組訊息，例如指令與對機器人的回覆。若要接收群組中的每則訊息，請傳送 `/setprivacy` 給 BotFather，選擇「Disable」，然後將機器人從每個群組移除並重新加入。Telegram 也只會將回應事件傳送給具備群組管理員身分的機器人。

在 Telegram 上，每個聊天都是一個頻道。在啟用主題的群組中，每個主題各自是一個討論串。否則，整個聊天就是單一討論串。

<a name="github"></a>
### GitHub

在 GitHub 上，一個儲存庫是一個頻道，每個 issue 或 pull request 是一個討論串，而每則留言是一則訊息。您的機器人會以 GitHub App 的身分發佈留言。

連接 GitHub 機器人最快的方式是使用 `converse:setup`。請先確認您已[在 `github` 連線上註冊機器人](#webhooks)，然後執行：

```shell
php artisan converse:setup github
```

此指令會開啟一個已預填機器人所需權限、事件與 Webhook URL 的 GitHub 頁面。一旦您在 GitHub 上確認，此指令會將 `GITHUB_APP_ID`、`GITHUB_PRIVATE_KEY`、`GITHUB_WEBHOOK_SECRET`、`GITHUB_CLIENT_ID` 與 `GITHUB_CLIENT_SECRET` 寫入 `.env`，並印出安裝該應用程式的連結。

<a name="configuring-github-manually"></a>
#### 手動設定 GitHub

如果您偏好自行建立 GitHub App，請為您的使用者或組織開啟 **Settings > Developer settings > GitHub Apps**，點擊 **New GitHub App**，並設定下列項目：

<div class="content-list" markdown="1">

- **Webhook URL**：您機器人的 [Webhook URL](#webhooks)，例如 `https://example.com/converse/support/github`。
- **Webhook secret**：Converse 用來驗證每個 Webhook 的隨機字串。
- **Repository permissions**：**Issues** 與 **Pull requests** 選擇「Read and write」，**Metadata** 選擇「Read-only」。
- **Subscribe to events**：**Issues**、**Issue comment**、**Pull request** 與 **Pull request review comment**。
- **Where can this GitHub App be installed?**：如果應用程式應服務您自己以外的帳號，請選擇「Any account」。

</div>

建立應用程式後，複製其「App ID」並點擊 **Generate a private key**。在您的機器人服務的儲存庫上安裝該應用程式，然後將 App ID、私密金鑰與 Webhook 密鑰加入 `.env`。請以雙引號包住金鑰，讓它可以橫跨多行，或傳入指向金鑰檔案的 `file://` URL：

```ini
GITHUB_APP_ID=123456
GITHUB_WEBHOOK_SECRET=your-random-secret
GITHUB_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"

# Or...
GITHUB_PRIVATE_KEY=file:///path/to/your-app.private-key.pem
```

對於託管在 GitHub Enterprise Server 上的儲存庫，請將包含您執行個體 API URL 的 `base_url` 選項加入 `config/converse.php` 中的 `github` 連線：

```php
'github' => [
    'driver' => 'github',
    // ...
    'base_url' => 'https://github.example.com/api/v3',
],
```

<a name="github-platform-differences"></a>
#### GitHub 平台差異

issue 或 pull request 的內文是其討論串中的第一則訊息。pull request 的 **Files changed** 分頁上的留言會形成個別的討論串，因此您機器人的回覆會顯示在它所回應的審查留言之下。Converse 會將 `@{slug}` 與 `@{slug}[bot]` 都視為提及，其中 `{slug}` 是您 GitHub App 的 slug。

GitHub 會將留言渲染為 GitHub Flavored Markdown。Converse 會將純文字字串以字面文字發佈，因此 Markdown 字元會被跳脫，而 `@` handle 也不會通知任何人。若要格式化留言或提及使用者，請傳送 [`Markdown` 執行個體](#sending-messages)。Converse 也會將[卡片](#cards)渲染為 Markdown，把連結按鈕轉為連結，並將其他控制項轉為粗體標籤。

由於 GitHub 不支援互動式按鈕，[工具核准](#tool-approvals)請求會要求使用者以 `approve` 或 `reject` 等字詞回覆。回覆可以提及機器人，例如 `@support approve`。

在 GitHub 上，事件的[使用者](#bot-events) `id` 方法會傳回作者的 GitHub 登入名稱，例如 `taylorotwell`。

您的機器人可以新增與移除 GitHub 支援的八種回應，它們對應到下列 `Emoji` 列舉成員：`ThumbsUp`、`ThumbsDown`、`Laugh`、`Thinking`、`Heart`、`Party`、`Rocket` 與 `Eyes`。GitHub 不會將回應事件傳遞給您的機器人，而且雖然您的機器人可編輯 issue 或 pull request 的內文，卻無法刪除它。若要查看 GitHub 支援的其他功能，請參閱[支援功能](#capabilities)表。

<a name="microsoft-teams"></a>
### Microsoft Teams

在 Microsoft Teams 上，與您機器人的個人聊天是直接訊息，而群組聊天是只有單一討論串的頻道。在 Teams 頻道中，每則貼文與其回覆會形成一個討論串，因此您的機器人會在它被提及的回覆串中回答。

連接 Teams 機器人最快的方式是使用 `converse:setup`。請先確認您已[在 `teams` 連線上註冊機器人](#webhooks)，然後執行：

```shell
php artisan converse:setup teams
```

您需要一個可以上傳自訂 Teams 應用程式的 Microsoft 365 帳號。此指令無法為您設定機器人的傳訊端點，因此會顯示您的 Webhook URL，並引導您在 [Teams Developer Portal](https://dev.teams.microsoft.com/bots) 中建立機器人。在您貼上機器人 ID、用戶端密鑰與租戶 ID 後，此指令會以 Microsoft Entra 檢查它們，並將 `TEAMS_CLIENT_ID`、`TEAMS_CLIENT_SECRET` 與 `TEAMS_TENANT_ID` 寫入 `.env`。

<a name="configuring-microsoft-teams-manually"></a>
#### 手動設定 Microsoft Teams

如果您偏好自行設定機器人，請在 [Teams Developer Portal](https://dev.teams.microsoft.com/bots) 中開啟 **Tools > Bot management** 並建立新的機器人。在 **Configure** 之下，選擇 **HTTPS endpoint** 並輸入您機器人的 [Webhook URL](#webhooks)，例如 `https://example.com/converse/support/teams`。在 **Client secrets** 之下，新增密鑰並複製其值。然後將機器人 ID、密鑰與您的 Microsoft Entra 租戶 ID 加入 `.env`：

```ini
TEAMS_CLIENT_ID=00000000-0000-0000-0000-000000000000
TEAMS_CLIENT_SECRET=your-client-secret
TEAMS_TENANT_ID=00000000-0000-0000-0000-000000000000
```

若要向機器人傳送訊息，請在 Developer Portal 的 **Apps > App features > Bot** 之下將它加入 Teams 應用程式，並選擇 **Preview in Teams**。

> [!WARNING]
> 當 `TEAMS_TENANT_ID` 為空時，機器人是多租戶的，會接受來自任何安裝它的 Microsoft 365 組織的訊息。請設定租戶 ID 以將機器人限制在您自己的組織。

<a name="microsoft-teams-platform-differences"></a>
#### Microsoft Teams 平台差異

根據預設，Teams 只會將提及您機器人的頻道與群組聊天訊息傳送給它。Converse 會從訊息文字中移除對機器人本身的提及，並將對其他人的提及轉為 `@Name`。

在 Teams 上，事件的[使用者](#bot-events) `id` 方法會傳回該人員的 Microsoft Entra 物件 ID，或當 Teams 未傳送時傳回其 Teams 使用者 ID。Converse 會將純文字字串以純文字發佈。若要格式化訊息或提及使用者，請傳送 [`Markdown` 執行個體](#sending-messages)。

Converse 會將[卡片](#cards)渲染為 Adaptive Cards，因此按鈕、選單與[工具核准](#tool-approvals)的運作方式與在 Slack 上相同。Teams 機器人無法新增回應或傳送暫時性訊息，而 Converse 不會下載使用者在 Teams 上傳送的檔案。若要查看 Teams 支援的其他功能，請參閱[支援功能](#capabilities)表。

<a name="github-installation-tokens"></a>
#### GitHub 安裝權杖

有時您會希望其他 GitHub 用戶端（例如 GitHub 的 MCP 伺服器）扮演您的機器人。您可以要求 GitHub 驅動程式透過 `installationToken` 方法提供安裝存取權杖，而不必自行簽署 GitHub App 權杖。由於 `Converse::connection` 可能傳回任何驅動程式，請在呼叫前檢查是否為 `GithubDriver`：

```php
use Laravel\Converse\Drivers\Github\GithubDriver;
use Laravel\Converse\Facades\Converse;

$github = Converse::connection('github');

if ($github instanceof GithubDriver) {
    $token = $github->installationToken('laravel/converse');
}
```

根據預設，該權杖只能存取您指定的儲存庫，因此可安全地交給代理的工具使用。如果用戶端需要您 GitHub App 安裝所服務的每個儲存庫，請將 `scoped` 引數設為 `false`。Converse 接著會傳回它用於自身 GitHub 請求的相同權杖：

```php
$token = $github->installationToken('laravel/converse', scoped: false);
```

GitHub 安裝權杖會在一小時後過期。Converse 會快取每個權杖，並在它過期前替換，因此您應在每次需要權杖時呼叫 `installationToken`，而不是自行儲存該值。

<a name="defining-bots"></a>
## 定義機器人

您可以使用 `Converse` 門面在 `routes/bot.php` 中註冊機器人。執行 `converse:install` 已經會在其中註冊 `assistant` 機器人：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connections([
        'web',
        // 'slack',
        // 'telegram',
    ]);
```

每個機器人都有一個名稱、一個或多個[連線](#configuration)，以及負責回應傳入訊息的 AI 代理或處理常式：

<div class="content-list" markdown="1">

- **代理機器人**使用 [AI 代理](#ai-agents)回應訊息，並以 `Converse::agent` 註冊。若您需要開放式的對話（例如回答支援問題），請選擇代理機器人。
- **處理常式機器人**使用您撰寫的 PHP [處理常式](#handlers)類別回應訊息，並以 `Converse::bot` 註冊。若您需要可預期的指令與工作流程（例如有人輸入 `/deploy` 時執行部署），請選擇處理常式機器人。

</div>

代理機器人也可以搭配處理常式來處理特定事件，例如斜線指令。若要瞭解它們如何搭配運作，請查看[結合代理與處理常式](#combining-agents-and-handlers)。

使用 `php artisan make:bot SupportAgent --agent` 產生代理，或使用 `php artisan make:bot DeployBot` 產生處理常式。若要瞭解如何自訂每個類別，請查看[代理機器人](#agent-bots)與[建立處理常式](#creating-handlers)。在 `routes/bot.php` 中，使用 `connection` 傳入一個或多個連線名稱，或使用 `connections` 傳入陣列來註冊它們：

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\DeployBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram');

Converse::bot('deploy', DeployBot::class)
    ->connection('slack');
```

機器人每次在討論串中回應新訊息的過程稱為一個「輪次」。Converse 每個討論串一次最多只執行一個輪次。

若要檢視每個已註冊的機器人及其連線，請執行 `converse:list` Artisan 指令：

```shell
php artisan converse:list
```

<a name="chatting-from-the-terminal"></a>
### 從終端機聊天

在建構機器人時，您可以使用 `converse:chat` 在本機的終端機中與它聊天：

```shell
php artisan converse:chat support
```

若要以您應用程式的使用者身分聊天，請將使用者的 ID 傳給 `--user`。Converse 會透過機器人 `web` 連線上設定的守衛，或您應用程式的預設守衛來載入該使用者；若您已定義[使用者解析器](#identifying-web-users)，也會先讓它處理。每個機器人事件的 `user` 方法會傳回該使用者，而代理機器人會以它的 [`$participant`](#agent-bots) 接收到該使用者，就像在 `web` 連線上時一樣：

```shell
php artisan converse:chat support --user=1
```

終端機聊天會在您的 shell 中同步執行，因此不需要聊天平台、部署或佇列工作者。對於代理機器人，它也會印出代理進行的每個工具呼叫。

您輸入的每一行都會以直接訊息的形式送達。如果處理常式實作了 `HandlesMentions`，但未實作 `HandlesDirectMessages` 或 `HandlesMessages`，Converse 會將終端機訊息傳遞給 `handleMention`，因此 `make:bot` 產生的處理常式無需額外設定即可回應。

以 `/` 開頭的行會以斜線指令的形式送達，但終端機聊天的內建指令除外，您可以輸入 `/help` 來列出它們。輸入 `exit` 或按 Escape 即可離開聊天。此指令會印出討論串的 ID，讓您之後可以用 `--thread` 繼續該對話。當您繼續以使用者身分進行的對話時，請傳入與開始時相同的 `--user` ID。

當您的應用程式只定義一個機器人時，您可以省略機器人名稱。您也可以將訊息作為第二個引數傳入，以傳送單一提示、印出回覆並結束：

```shell
php artisan converse:chat support "Where is my order?"
```

<a name="debouncing-messages"></a>
### 去抖動訊息

人們經常連續傳送數則簡短訊息，而不是一個段落。呼叫 `debounce` 可在訊息抵達後等待幾秒再開始輪次，讓 Converse 將後續訊息分組到同一個輪次中：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->debounce(3);
```

若要為每個機器人套用預設的去抖動延遲，請在 `.env` 中設定 `CONVERSE_TURN_DEBOUNCE`。

<a name="middleware"></a>
### 中介層

中介層可讓您在機器人處理傳入的機器人事件之前，檢視、轉換或捨棄這些事件。使用 `make:bot-middleware` 在 `app/Bots/Middleware` 中產生中介層類別：

```shell
php artisan make:bot-middleware EnsureUserIsEmployee
```

呼叫 `$next($event)` 可將事件傳遞給您的機器人，或傳回 `null` 來捨棄它：

```php
<?php

namespace App\Bots\Middleware;

use Closure;
use Laravel\Converse\Contracts\BotEvent;

class EnsureUserIsEmployee
{
    /**
     * Handle an incoming bot event.
     */
    public function handle(BotEvent $event, Closure $next): mixed
    {
        if (! in_array($event->user()->id(), config('services.slack.employees', []))) {
            return null;
        }

        return $next($event);
    }
}
```

在 `routes/bot.php` 中使用 `middleware` 將中介層附加到機器人，它接受類別名稱、閉包與中介層執行個體：

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\Middleware\EnsureUserIsEmployee;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(EnsureUserIsEmployee::class);
```

例如，若要將機器人限制為僅處理直接訊息，請傳入會捨棄其他所有事件的閉包：

```php
use App\Ai\Agents\SupportAgent;
use Closure;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(function (BotEvent $event, Closure $next) {
        return $event->isDirectMessage() ? $next($event) : null;
    });
```

當 Converse 將在輪次進行中抵達的訊息[批次](#batched-messages)到下一輪次時，您的中介層會針對批次中的每則訊息各執行一次。被您的中介層捨棄的訊息不會納入該輪次，而通過的最新訊息會驅動該輪次。

中介層也會針對[排程](#scheduled-turns)輪次與[提示](#prompting-agents)輪次執行，這些輪次的使用者是匿名的，因此上述的 `EnsureUserIsEmployee` 會捨棄它們。如果您想讓這些輪次通過，請檢查 `$event->isScheduled()`。

<a name="ai-agents"></a>
## AI 代理

任何使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 建構的代理都可以回答機器人的訊息。Converse 會將 AI SDK 安裝為相依套件，而 `converse:install` 會發佈代理儲存對話歷史記錄所需的遷移檔案。

<a name="agent-bots"></a>
### 代理機器人

回答機器人訊息的代理應使用 AI SDK 的 [`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) trait，以便在其對話歷史記錄中保留每個討論串先前的訊息。以 `--agent` 執行 `make:bot` 會產生已套用該 trait 的代理，您也可以使用 AI SDK 的 `make:agent` 指令產生代理並自行加入該 trait：

```shell
php artisan make:bot SupportAgent --agent
```

一旦以 `Converse::agent` 註冊，代理便會回答提及、直接訊息以及已訂閱討論串中的訊息，而 Converse 會在它運作時顯示輸入中指示。不同於處理常式機器人，代理機器人不會等待進行中的輪次結束：如果在輪次進行中有新訊息抵達，Converse 會停止目前的輪次，並以所有等待中的訊息開始新的輪次。停止輪次不會復原工具已經完成的工作。

在 Slack、Telegram 與 `converse:chat` 上，代理機器人不會回應斜線指令。若要處理斜線指令，請[將代理與處理常式搭配](#combining-agents-and-handlers)，並讓該處理常式實作 `HandlesCommands`。在 `web` 連線上，只有當機器人的處理常式實作 `HandlesCommands` 時，以 `/` 開頭的訊息才會被視為斜線指令。否則，它會以一般訊息的形式抵達代理。

根據預設，代理機器人會訂閱每個有人提及它的討論串，因此後續的回覆不需要再次提及。在 `routes/bot.php` 中呼叫 `unsubscribeFromMentions`，即可要求每則訊息都必須提及它：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->unsubscribeFromMentions();
```

如果您需要在執行時選擇由哪個代理處理輪次，請將閉包傳給 `Converse::agent`。Converse 會將目前的 `Thread` 傳給該閉包：

```php
use App\Ai\Agents\ConciergeAgent;
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;

Converse::agent('support', fn (Thread $thread) => $thread->isDirectMessage()
    ? new ConciergeAgent
    : new SupportAgent
)->connection('slack');
```

您的閉包也可以宣告 `$message` 參數來接收最新的 `BotEvent`，例如將傳送者傳給您的代理。在排程輪次與[提示](#prompting-agents)輪次中，該使用者是匿名的：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (BotEvent $message) => new SupportAgent($message->user()))
    ->connection('slack');
```

在 [`web` 連線](#web-chat)上，或是在[從終端機聊天](#chatting-from-the-terminal)時使用 `--user`，您的閉包也可以宣告 `$participant` 參數來接收該聊天的擁有者。通常這是您應用程式中已通過身分驗證的使用者，因此您可以將它傳給您的代理及其工具，以便將查詢限制在他們自己的記錄內：

```php
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', fn (?User $participant) => new Assistant($participant))
    ->connection('web');
```

> [!WARNING]
> 網頁輪次會在您的佇列上執行，而在那裡沒有任何使用者通過身分驗證，因此您的代理及其工具內部的 `auth()->user()` 會傳回 `null`。請改為將 `$participant` 傳給您的代理。對於[訪客](#allowing-guests)以及其他連線，`$participant` 會是 `null`，除非您在終端機聊天時使用 `--user`。

<a name="agent-tools"></a>
### 代理工具

Converse 會為每個代理機器人提供用來與目前討論串互動的內建工具。有了這些工具，代理可以讀取討論串歷史記錄、查詢使用者與頻道、下載附件、新增與移除回應，以及管理討論串訂閱。這些工具依功能分組：

<div class="overflow-auto">

| 群組 | 工具 | 預設啟用 |
| --- | --- | --- |
| `threadContext` | `ListMessages`, `ListUsers`, `GetUser`, `GetChannel`, `DownloadAttachment` | 是 |
| `reactions` | `AddReaction`, `RemoveReaction` | 是 |
| `subscriptions` | `Subscribe`, `Unsubscribe` | 是 |
| `messaging` | `SendMessage`, `EditMessage`, `DeleteMessage`, `UpdateStatus` | 否 |
| `cards` | `SendCard`, `EditCard` | 否 |

</div>

Converse 只會註冊目前討論串所支援的工具。例如，回應工具只有在平台支援[回應](#capabilities)時才會註冊，而 `ListUsers`、`GetChannel`、`Subscribe` 與 `Unsubscribe` 在直接訊息中不會註冊。由於網頁聊天只有單一使用者且沒有頻道，`web` 連線上的代理不會收到任何預設工具。

若要為代理機器人停用特定的預設工具，請在 `routes/bot.php` 中呼叫 `withoutTools`：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Ai\Tools\Subscribe;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->withoutTools([Subscribe::class]);
```

`messaging` 與 `cards` 群組預設為停用。若要啟用它們，請在代理的 `tools` 方法中使用 `Converse::tools()` 傳回它們：

```php
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging(),
        ...Converse::tools()->cards(),
    ];
}
```

`cards` 工具讓代理可以傳送含按鈕的互動式[卡片](#cards)。點擊其中一個按鈕會為代理開始新的輪次。若要改用自己的 PHP 程式碼處理按鈕點擊，請[將代理與處理常式搭配](#combining-agents-and-handlers)，並讓該處理常式實作 [`HandlesActions`](#handling-button-clicks)。Converse 仍會自動處理工具核准按鈕。

在 Slack 上，您也可以在代理的 `tools` 方法中傳回 `SendEphemeralMessage`，以傳送只有開啟該輪次的使用者才能看到的回覆。不同於分組工具，`SendEphemeralMessage` 預設[需要核准](#tool-approvals)。如果代理應在不詢問的情況下傳送暫時性訊息，請呼叫 `withoutApproval`：

```php
use Laravel\Converse\Ai\Tools\Slack\SendEphemeralMessage;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        (new SendEphemeralMessage)->withoutApproval(),
    ];
}
```

您自己的 [AI SDK 工具](/docs/{{version}}/ai-sdk#tools)會與 Converse 的工具一同執行。若要根據討論串有條件地註冊自訂工具，請在工具中加入 `shouldRegister` 方法。Converse 會傳入目前的 `Thread`、從[服務容器](/docs/{{version}}/container)注入其他以型別提示的相依性，並且只在該方法傳回 `true` 時註冊工具：

```php
use Laravel\Converse\Enums\Capability;
use Laravel\Converse\Thread;

/**
 * Determine if the tool should be registered for the given thread.
 */
public function shouldRegister(Thread $thread): bool
{
    return $thread->supports(Capability::EditMessage);
}
```

Converse 只在機器人回答討論串時呼叫 `shouldRegister`。如果您直接提示代理（例如 `(new SupportAgent)->prompt('...')`），您的自訂工具一律會被註冊，而 `Converse::tools()` 傳回的群組會是空的，因為它們需要作用中的討論串。

<a name="using-the-current-thread-in-tools"></a>
#### 在工具中使用目前的討論串

您的自訂工具也可以作用於目前的討論串，例如傳送卡片。從[服務容器](/docs/{{version}}/container)解析 `Laravel\Converse\ThreadContext`，並呼叫其 `thread` 方法；當您在機器人之外直接提示代理時，該方法會傳回 `null`：

```php
use App\Models\Order;
use Laravel\Ai\Tools\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;
use Laravel\Converse\ThreadContext;
use Stringable;

/**
 * Execute the tool.
 */
public function handle(Request $request): Stringable|string
{
    $thread = app(ThreadContext::class)->thread();

    if ($thread === null) {
        return 'This tool may only be used in a chat.';
    }

    $order = Order::findOrFail($request['order_id']);

    $thread->send(
        Card::make("Order #{$order->id}")
            ->withChildren(Text::make("**Total:** {$order->total}"))
            ->withFallback("Order #{$order->id}"),
    );

    return 'The order card was sent.';
}
```

<a name="tool-approvals"></a>
### 工具核准

每當代理機器人呼叫[需要核准](/docs/{{version}}/ai-sdk#human-tool-approval)的工具時，Converse 會暫停該輪次，並傳送含有 **Approve** 與 **Reject** 按鈕的卡片。一旦使用者回應，Converse 便會繼續該輪次。您自己需要核准的工具無需額外設定即可自動運作。

> [!NOTE]
> 工具核准需要一個使用 `RemembersConversations` trait 的代理。

Converse 的內建工具群組預設不需要核准。若要為特定工具要求核准，請將其類別名稱傳給工具群組上的 `requireApproval`：

```php
use Laravel\Converse\Ai\Tools\SendMessage;
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging()->requireApproval(SendMessage::class),
    ];
}
```

在沒有引數的情況下呼叫 `requireApproval`，會要求該群組中每個支援核准的工具都必須核准。`threadContext` 工具與 `UpdateStatus` 永遠不需要核准。

只有以其訊息開啟該輪次的使用者可以回應核准請求。在[排程](#scheduled-turns)輪次與[提示](#prompting-agents)輪次中，由於沒有使用者開啟該輪次，討論串中的任何人都可以回應。

使用者可以點擊按鈕，或以 `yes`、`approve`、`no` 或 `reject` 等單一字詞回覆。在沒有按鈕的平台上（例如 [GitHub](#github-platform-differences)），以文字回覆是唯一的選項。

核准卡片會完整顯示工具的所有引數。如果引數太大而平台無法顯示，Converse 會拒絕執行該工具，並在討論串中通知使用者該請求太大而無法審查。

在聊天平台上，待處理的核准預設會在一小時後過期。若要變更該期間，請將以秒為單位的 `approval_ttl` 加入 `config/converse.php` 的 `turns` 陣列：

```php
'turns' => [
    // ...
    'approval_ttl' => 7200,
],
```

在核准被請求與決定時，Converse 會在聊天平台上派送 `ApprovalRequested` 與 `ApprovalResolved` [事件](/docs/{{version}}/events)。請在 `AppServiceProvider` 的 `boot` 方法中註冊監聽器，以稽核或記錄每個決定：

```php
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Converse\Events\ApprovalResolved;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(function (ApprovalResolved $event) {
        Log::info('Tool approval resolved.', ['approved' => $event->isApproved()]);
    });
}
```

在 `web` 連線上，改由瀏覽器渲染並提交核准請求，而 Converse 會派送 `WebApprovalRequested` 與 `WebApprovalResolved`。若要在您的前端處理核准，請查看[在瀏覽器中核准工具](#approving-tools-in-the-browser)。

<a name="scheduled-turns"></a>
### 排程輪次

代理機器人可以透過 Laravel 的[任務排程器](/docs/{{version}}/scheduling)依排程執行。在 `routes/bot.php` 中，以提示與選用的排程名稱呼叫 `schedule`，呼叫 `in` 選擇目的地，並串接任何[排程器頻率方法](/docs/{{version}}/scheduling#schedule-frequency-options)：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->schedule('Summarize yesterday and flag anything unusual.', 'daily-summary')
    ->in('slack', '#general')
    ->weekdays()
    ->dailyAt('09:00');
```

第二個選用引數會為排程命名，讓您可以用 `converse:schedule:run` 觸發它。由於名稱預設為機器人的名稱，當一個機器人定義多個排程時，請為每個排程指定唯一的名稱。

`in` 方法接受頻道 ID 或名稱（例如 `#general`），在 Slack 上它也接受像 `@taylor` 這樣的使用者名稱來傳送直接訊息。您可以在呼叫 `connection` 之後，多次串接 `in` 以指定多個目的地。

如果代理判斷沒有什麼可報告的（例如被要求發佈失敗的部署，但沒有任何部署失敗），Converse 不會傳送訊息。當代理確實發佈訊息時，使用者可以在該討論串中回覆，而不需要提及機器人。

排程預設使用您應用程式的時區。請在 `.env` 中設定 `CONVERSE_SCHEDULES_TIMEZONE` 來變更每個排程的預設值，或在單一排程上串接 `timezone`：

```php
->weekdays()
->dailyAt('09:00')
->timezone('Europe/Lisbon');
```

若要停用所有排程輪次（例如在您的本機上），請在 `.env` 中設定 `CONVERSE_SCHEDULES_ENABLED=false`。

使用 `converse:schedule:list` 列出每個已註冊的排程，或使用 `converse:schedule:run` 立即將其中一個派送到您的佇列：

```shell
php artisan converse:schedule:list

php artisan converse:schedule:run support daily-summary
```

> [!NOTE]
> 排程輪次同時需要執行中的[排程器](/docs/{{version}}/scheduling#running-the-scheduler)與佇列工作者。

<a name="prompting-agents"></a>
### 提示代理

當您應用程式中的事件應觸發代理輪次時（例如在事件監聽器或佇列任務中發生部署失敗），請在從代理機器人取得的討論串上呼叫 `prompt`。與排程輪次相同，提示的輪次會在您的佇列上執行：

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->thread('slack', '#deployments')
    ->prompt("Deployment {$deployment->id} failed. Find out why and tell the team.");
```

傳入 `key` 引數可讓提示具備冪等性。Converse 會忽略同一討論串中具有相同 key 的任何後續提示，避免重試的任務觸發重複的輪次：

```php
->prompt('Summarize the incident.', key: "incident-{$incident->id}");
```

不同於傳入的使用者訊息，提示的輪次會等待討論串中任何進行中的輪次結束，而不是中斷它。與排程輪次相同，如果代理判斷沒有什麼可報告的，Converse 不會發佈任何內容。

<a name="handlers"></a>
## 處理常式

處理常式機器人使用您自己的 PHP 程式碼而非 AI 代理來回應訊息。例如，處理常式機器人可以在有人執行 `/deploy` 時觸發部署，或在訂單需要審查時發佈互動式卡片。

<a name="creating-handlers"></a>
### 建立處理常式

使用 `make:bot` Artisan 指令在 `app/Bots` 中產生新的處理常式：

```shell
php artisan make:bot DeployBot
```

Converse 會透過[服務容器](/docs/{{version}}/container)解析處理常式，因此您可以在建構函式中以型別提示任何相依性。請為處理常式應接收的每種事件類型實作對應的契約：

```php
<?php

namespace App\Bots;

use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Contracts\HandlesMentions;

class DeployBot implements HandlesMentions
{
    /**
     * Handle a message that mentions the bot.
     */
    public function handleMention(Message $message): void
    {
        $message->thread()->send('Hello, '.($message->user()->name() ?? 'there').'!');
    }
}
```

Converse 在 `Laravel\Converse\Contracts` 中提供這些處理常式契約，以下依 Converse 檢查它們的順序列出：

<div class="overflow-auto">

| 契約 | 方法 | 接收 |
| --- | --- | --- |
| `HandlesDirectMessages` | `handleDirectMessage` | 直接傳送給機器人的訊息。 |
| `HandlesSubscribedMessages` | `handleSubscribedMessage` | [已訂閱討論串](#subscriptions)中的訊息。 |
| `HandlesMentions` | `handleMention` | 提及機器人的訊息。 |
| `HandlesMessages` | `handleMessage` | 其他任何訊息。 |
| `HandlesMessageUpdates` | `handleMessageUpdate` | 已編輯的訊息。 |
| `HandlesMessageDeletions` | `handleMessageDeletion` | 已刪除的訊息。 |
| `HandlesCommands` | `handleCommand` | 斜線指令。 |
| `HandlesActions` | `handleAction` | 按鈕點擊與選單選取。 |
| `HandlesReactions` | `handleReaction` | 表情符號回應。 |
| `HandlesFallback` | `handleFallback` | 其他方法都不處理的任何事件。 |

</div>

Converse 只會呼叫此表中第一個符合的方法，即使一則訊息符合多個契約也一樣，並且一律忽略由您機器人本身觸發的事件。

`make:bot` 產生的處理常式只實作 `HandlesMentions`。在[終端機聊天](#chatting-from-the-terminal)與[網頁聊天](#web-chat)中，由於每則訊息都是直接訊息，Converse 會將這些訊息路由到 `handleMention`，因此產生的處理常式無需額外設定即可運作。

<a name="bot-events"></a>
### 機器人事件

每個處理常式方法都會收到來自 `Laravel\Converse\BotEvents` 的事件，例如傳給 `handleMention` 的 `Message` 事件。每個事件都提供 `thread` 方法，傳回該事件的 [`Thread`](#threads)：

<div class="overflow-auto">

| 事件 | 方法 |
| --- | --- |
| `Message` | `id`, `text`, `user`, `sentAt`, `isMention`, `isDirectMessage`, `isEdited`, `isScheduled`, `attachments`, `batch`, `others`, `addReaction`, `removeReaction` |
| `Command` | `name`, `text`, `user` |
| `Action` | `actionId`, `value`, `messageId`, `user` |
| `Reaction` | `emoji`, `is`, `isAdded`, `messageId`, `user` |
| `MessageUpdated` | `message` |
| `MessageDeleted` | `messageId`, `deletedAt` |

</div>

事件的 `user` 方法會傳回 `Laravel\Converse\User` 執行個體，其中包含 `id`、`name`、`username`、`isBot` 與 `isAnonymous` 方法。當平台未提供時，`name` 與 `username` 會傳回 `null`；而對於訪客與排程輪次，`isAnonymous` 會傳回 `true`。

在 `Command` 事件上，`name` 會傳回不含開頭斜線的指令名稱：

```php
use App\Jobs\DeployApplication;
use Laravel\Converse\BotEvents\Command;

/**
 * Handle a slash command.
 */
public function handleCommand(Command $command): void
{
    match ($command->name()) {
        'deploy' => DeployApplication::dispatch($command->thread()),
        default => $command->thread()->send("Unknown command [/{$command->name()}]."),
    };
}
```

由於每個平台對表情符號的命名方式不同，請使用 `is` 將回應與 `Emoji` 列舉成員進行比較：

```php
use Laravel\Converse\BotEvents\Reaction;
use Laravel\Converse\Enums\Emoji;

/**
 * Handle an emoji reaction.
 */
public function handleReaction(Reaction $reaction): void
{
    if ($reaction->is(Emoji::ThumbsUp) && $reaction->isAdded()) {
        // ...
    }
}
```

<a name="linking-platform-accounts"></a>
### 連結平台帳號

每個平台都會指派自己的使用者 ID（例如 Slack 上的 `U0123456789`），因此同一個人在每個平台上會有不同的 ID。Converse 可以將每個平台帳號連結到您應用程式的其中一個使用者。首先，請發佈並執行儲存這些連結的遷移檔案：

```shell
php artisan vendor:publish --tag=converse-account-migrations

php artisan migrate
```

該遷移檔案會將應用程式使用者儲存在 `morphs` 欄位中。如果您的使用者使用 UUID 或 ULID 主鍵，請在執行遷移前，於發佈的遷移檔案中將其改為 `uuidMorphs` 或 `ulidMorphs`。

一旦平台帳號完成連結，[機器人事件](#bot-events)的 `account` 方法會傳回擁有該帳號的應用程式使用者；若尚未有人連結該帳號，則傳回 `null`：

```php
public function handleMessage(Message $message): void
{
    $user = $message->account();

    // ...
}
```

由於代理機器人的閉包可以同時接收網頁聊天的 [`$participant`](#agent-bots) 與傳入的 `$message`，單一機器人定義便能跨每個連線解析出應用程式使用者：

```php
use App\Ai\Agents\SupportAgent;
use App\Models\User;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (?User $participant, Message $message) => new SupportAgent(
    $participant ?? $message->account(),
))->connection('web', 'slack', 'telegram');
```

<a name="requiring-linked-accounts"></a>
#### 要求連結帳號

若只回應已連結帳號的人，請將 `RequireLinkedAccount` [中介層](#middleware)加入您的機器人：

```php
use Laravel\Converse\Accounts\RequireLinkedAccount;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram', 'github')
    ->middleware(RequireLinkedAccount::class);
```

此中介層會捨棄來自未連結帳號者的事件，並改為傳送連結給他們。任何開啟該連結的人都會成為該平台帳號的擁有者，因此中介層只會在寄件者自己才能看到的地方傳送它：在使用者所傳訊息的直接訊息中、在 Slack 上以暫時性訊息傳送，或在 Telegram 上以直接訊息傳送。當機器人無法先主動向 Telegram 使用者傳訊時，它會請該使用者先傳送直接訊息給它。在使用者完成連結之前，機器人會持續提供相同的連結。來自其他機器人與 Telegram 頻道的事件無法連結，因此中介層會捨棄它們而不傳送連結。此中介層不適用於網頁聊天或終端機，在那裡由[連線的守衛與訪客設定](#web-chat)決定誰可以聊天，而 `account` 方法會傳回 `null`。

該連結會在您的應用程式中開啟一個確認頁面，並受 `web` 與 `auth` 中介層保護。與 [Laravel Fortify](/docs/{{version}}/fortify) 相同，Converse 並未隨附此頁面，因此您應使用 `linkAccountView` 方法告知 Converse 如何渲染它，通常是在應用程式 `AppServiceProvider` 的 `boot` 方法中。該閉包會收到描述平台帳號的 `PendingLink`：

```php
use Laravel\Converse\Accounts\PendingLink;
use Laravel\Converse\Facades\Converse;

Converse::linkAccountView(fn (PendingLink $link) => view('accounts.link', [
    'platform' => $link->platform(),
    'handle' => $link->user()->username() ?? $link->user()->id(),
    'action' => $link->url(),
]));
```

該頁面應要求已登入的使用者確認，並向該連結的 `url` 提交 `POST` 請求。有人可能將自己的連結傳給使用者並請他們開啟，一旦確認，那個人的聊天帳號就能以該使用者的身分行事。因此頁面應標明平台與該帳號的 handle，並告訴使用者只有在他們自己向機器人要求連結時才繼續。顯示名稱可能被偽造，因此請顯示 handle 而非名稱：

```blade
<form method="POST" action="{{ $action }}">
    @csrf

    <p>Connect the {{ $platform }} account <strong>{{ $handle }}</strong> to your account?</p>

    <p>Only continue if you asked the bot for this link yourself.</p>

    <button type="submit">Connect</button>
</form>
```

使用者確認後，Converse 會連結該帳號、派送 `Laravel\Converse\Events\AccountLinked` 事件，並將瀏覽器重新導向至 `/`，同時以 `converse.linked` 將連線名稱閃存到工作階段。接著機器人會告知使用者帳號已連結，並回答使用者在連結前所傳送的訊息，因此他們不需要再次傳送。您可以在 `config/converse.php` 設定檔的 `accounts` 區段中變更重新導向路徑、保護這些路由的中介層，以及連結有效的秒數。

在 GitHub 上，每則留言都是公開的，因此機器人改為發佈一個讓使用者以 GitHub 登入的連結。登入會證明誰擁有該 GitHub 帳號，因此開啟連結的陌生人只能連結自己的帳號。為支援此功能，請將 GitHub App 的用戶端 ID 與用戶端密鑰加入您的 `.env` 檔案，並將 `https://example.com/converse/accounts/github/callback` 加入為該應用程式的回呼 URL。`converse:setup` 指令在建立應用程式時會為您完成這兩件事。對於已存在的應用程式，請在 GitHub 上的應用程式設定中產生用戶端密鑰並加入回呼 URL；若您已發佈 `config/converse.php` 設定檔，請將 `client_id` 與 `client_secret` 選項加入其 `github` 連線：

```ini
GITHUB_CLIENT_ID=Iv1.0123456789abcdef
GITHUB_CLIENT_SECRET=your-client-secret
```

GitHub 的登入名稱可能會變更，而新使用者之後可能採用別人放棄的登入名稱。因此，Converse 會以每個帳號的數字 ID 來連結 GitHub 帳號，該 ID 是從每則留言的 Webhook 讀取，所以連結絕不會隨著登入名稱轉移到新的擁有者。

<a name="linking-accounts-from-your-application"></a>
#### 從您的應用程式連結帳號

使用者也可以從您的應用程式開始連結，例如從設定頁面。`linkCode` 方法會為指定的使用者與連線建立短期的代碼：

```php
use Laravel\Converse\Facades\Converse;

$code = Converse::linkCode($request->user(), 'telegram');

$code->code(); // link-...
$code->url();  // https://t.me/your_bot?start=link-...
```

當使用者在直接訊息中將代碼傳送給您的機器人時，Converse 會將其平台帳號連結到您的使用者，並回覆帳號已連結。任何先傳送該代碼的人都會被連結，因此您應只向已登入的使用者顯示它。每個代碼只能使用一次，而張貼在機器人可讀取的頻道或群組中的代碼會立即失效。代碼絕不會移動已經連結到其他使用者的平台帳號，因此該使用者必須先解除連結。在 Telegram 上，`url` 方法會傳回開啟與您機器人聊天並為使用者傳送代碼的連結。在 GitHub 上，它會傳回讓使用者以 GitHub 登入的 URL。在 Slack 上，`url` 會傳回 `null`，因此您應顯示代碼並請使用者在直接訊息中將它傳送給您的機器人。

若要自行連結、查詢或解除連結帳號，請使用 `linkAccount`、`linkedAccount` 與 `unlinkAccount` 方法。每個連結都會儲存為 `Laravel\Converse\Models\LinkedAccount` 模型，因此您可以將關聯加入 `User` 模型，以列出或移除使用者的連結：

```php
use Illuminate\Database\Eloquent\Relations\MorphMany;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Models\LinkedAccount;

Converse::linkAccount('slack', 'U0123456789', $user);

Converse::linkedAccount('slack', 'U0123456789'); // App\Models\User

Converse::unlinkAccount('slack', 'U0123456789');

/**
 * Get the user's linked chat accounts.
 */
public function linkedAccounts(): MorphMany
{
    return $this->morphMany(LinkedAccount::class, 'account');
}
```

<a name="subscriptions"></a>
### 訂閱

當您的處理常式應接收該討論串中每則後續訊息而不需要再次提及時，請在討論串上呼叫 `subscribe`。Converse 會將已訂閱討論串中的後續訊息路由到 `handleSubscribedMessage`：

```php
use Laravel\Converse\BotEvents\Message;

/**
 * Handle a message that mentions the bot.
 */
public function handleMention(Message $message): void
{
    $message->thread()->subscribe();
}
```

呼叫 `unsubscribe` 可停止監聽該討論串，呼叫 `isSubscribed` 可檢查機器人目前是否已訂閱。

<a name="batched-messages"></a>
### 批次訊息

在處理常式機器人輪次進行中或[去抖動](#debouncing-messages)時抵達的訊息會等待到下一輪次，而 Converse 會將最新的訊息傳給您的處理常式。呼叫 `batch` 可從最舊到最新逐一走訪該輪次中的每則訊息：

```php
foreach ($message->batch() as $turnMessage) {
    // ...
}
```

呼叫 `others` 可取得相同的訊息，但不包含最新的訊息。

<a name="combining-agents-and-handlers"></a>
### 結合代理與處理常式

有時您會希望由 AI 代理處理開放式對話，而由您自己的 PHP 程式碼處理特定事件，例如斜線指令或按鈕點擊。在 `routes/bot.php` 中，將處理常式類別傳給代理機器人的 `handler`：

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\SupportBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->handler(SupportBot::class)
    ->connection('slack');
```

您的處理常式會接收其已實作契約所涵蓋的每種事件類型。代理則繼續接收所有其餘的提及、直接訊息、已訂閱討論串與機器人開啟的討論串中的訊息、按鈕點擊，以及[排程](#scheduled-turns)或[提示](#prompting-agents)輪次。如果您的處理常式實作 `HandlesFallback`，`handleFallback` 只會接收處理常式與代理都未認領的事件。

請記住，`HandlesMessages` 會接住其他處理常式契約都未認領的每則訊息，包括提及與直接訊息。如果您的處理常式實作 `HandlesMessages`，代理將只會回應按鈕點擊以及排程或提示輪次。

<a name="threads"></a>
## 討論串

`Laravel\Converse\Thread` 代表平台上的一個對話討論串，例如 Slack 討論串或 GitHub issue。在 AI 工具內部，請透過[討論串情境](#using-the-current-thread-in-tools)存取作用中的討論串。

若要在輪次之外發佈訊息（例如從佇列任務中），請在任何機器人上使用 `thread` 取得討論串。請傳入連線名稱、頻道 ID 或名稱，以及選用的討論串 ID。若未提供討論串 ID，Converse 會直接發佈到頻道，而 GitHub 不支援這種方式：

```php
use Laravel\Converse\Facades\Converse;

$channel = Converse::bot('support')->thread('slack', '#support');

$thread = Converse::bot('support')->thread('slack', '#support', '1712345678.000100');

$issue = Converse::bot('support')->thread('github', 'laravel/converse', '42');
```

`Converse::bot` 會傳回任何已註冊的機器人，無論它是代理機器人還是處理常式機器人。與[排程輪次](#scheduled-turns)上的 `in` 相同，`thread` 會將 `#support` 等頻道名稱解析為其平台 ID。

若要稍後回覆某個討論串（例如在長時間執行的任務完成時），請儲存該討論串的 `connection`、`channel()->id()` 與 `id` 值，並將它們傳回 `thread`：

```php
$order->update([
    'chat_connection' => $thread->connection(),
    'chat_channel' => $thread->channel()->id(),
    'chat_thread' => $thread->id(),
]);

Converse::bot('support')
    ->thread($order->chat_connection, $order->chat_channel, $order->chat_thread)
    ->send('Your order has shipped.');
```

<a name="sending-messages"></a>
### 傳送訊息

以字串、`Markdown` 執行個體或[卡片](#cards)呼叫 `send`。它會傳回 `SentMessage` 執行個體：

```php
use Laravel\Converse\Markdown;

$thread->send('Deployment complete.');

$thread->send(Markdown::make('**Deployed**. See the [release notes](https://example.com).'));
```

若要提及使用者，請在 `Markdown` 訊息中內插 `$thread->mention($user)`：

```php
$thread->send(Markdown::make('Reviewed by '.$thread->mention($message->user())));
```

呼叫 `sendEphemeral` 可傳送只有觸發該事件的使用者才看得到的訊息。在沒有暫時性訊息的平台上，Converse 會改為傳送直接訊息給該使用者，而在直接訊息內部則傳送一般回覆。在輪次之外，請將收件者作為第二個引數傳入：

```php
$message->thread()->sendEphemeral('Only you can see this message.');

$thread->sendEphemeral('Only you can see this message.', $userId);
```

由於 GitHub 既不支援暫時性訊息也不支援直接訊息，`sendEphemeral` 在 GitHub 上會擲出 `UnsupportedCapabilityException`。

<a name="editing-deleting-and-reacting"></a>
### 編輯、刪除與回應

您可以編輯、刪除 `send` 傳回的 `SentMessage`，並對它新增或移除回應：

```php
use Laravel\Converse\Enums\Emoji;

$sent = $thread->send('Working on it...');

$sent->edit('All done!');
$sent->addReaction(Emoji::ThumbsUp);
$sent->removeReaction(Emoji::ThumbsUp);
$sent->delete();
```

您也可以在處理常式中直接對傳入的 `Message` 作出回應，例如用來確認您的機器人已收到它：

```php
$message->addReaction(Emoji::Eyes);
```

當您只有訊息的 ID 時（例如從 `Action` 或 `Reaction` 事件取得的 `$action->messageId()`），請在討論串上呼叫 `edit`、`delete`、`addReaction` 或 `removeReaction`：

```php
$thread->edit($messageId, 'All done!');

$thread->addReaction($messageId, Emoji::ThumbsUp);
```

除了 `Emoji` 列舉成員之外，回應方法也接受表情符號字元或簡碼，例如 `'👀'` 或 `'eyes'`。每個平台都會限制機器人可使用的回應。`ThumbsUp`、`ThumbsDown`、`Heart`、`Party` 與 `Eyes` 在 Slack、Telegram 與 GitHub 上皆可使用。

> [!NOTE]
> Telegram 允許您的機器人對每則訊息只能有一個回應，因此新增的回應會取代先前的回應。

<a name="typing-indicators"></a>
### 輸入中指示

呼叫 `updateStatus` 可顯示平台的輸入中指示，呼叫 `clearStatus` 可將它隱藏。Slack 與 `converse:chat` 也會顯示您傳入的狀態文字，省略時預設為「is thinking...」。Slack 只在討論串內顯示狀態文字，Telegram 與 Teams 會忽略該文字，而在沒有輸入中指示的平台上（例如 GitHub），這兩個方法都不會執行任何動作：

```php
$thread->updateStatus('Searching the docs...');

$thread->clearStatus();
```

<a name="thread-metadata"></a>
### 討論串中繼資料

每個討論串都可以將鍵值中繼資料保存在您的資料庫中，讓您的機器人可以在輪次之間保留狀態：

```php
$thread->putMeta('step', 'awaiting-order-number');

$step = $thread->meta('step', 'start');

$thread->forgetMeta('step');
```

當該鍵可能還不存在時，請將預設值作為第二個引數傳給 `meta`。

<a name="message-history"></a>
### 訊息記錄

呼叫 `messages` 可從討論串擷取最多 500 則訊息，並以最新的在前排序。請將您已讀取的最舊訊息 ID 作為 `cursor` 傳入，以繼續往前分頁。在沒有歷史記錄 API 的平台上（例如 Telegram 與 Teams），Converse 改為傳回您的資料庫中為該討論串儲存的訊息：

```php
foreach ($thread->messages(limit: 20) as $message) {
    // ...
}

$older = $thread->messages(limit: 20, cursor: $message->id());
```

呼叫 `users` 可列出討論串中的人類參與者（不含機器人），呼叫 `attachments` 可列出 Converse 為該討論串儲存的每個附件。呼叫 `getUser` 可查詢使用者的詳細資料，它在不支援使用者查詢的平台上會傳回 `null`：

```php
$user = $thread->getUser($userId);
```

<a name="channels-and-direct-messages"></a>
### 頻道與直接訊息

若要在父頻道中發佈訊息而不是在討論串內回覆，請呼叫 `forChannel`，它會傳回以該頻道本身為目標的 `Thread`。由於 GitHub 的每則留言都位於 issue 或 pull request 上，因此 GitHub 上無法使用頻道討論串：

```php
$thread->forChannel()->send('Deployment v2.0 is live.');
```

呼叫 `channel` 可取得 `Channel` 執行個體，其中包含 `id`、`name`、`memberCount` 與 `isDirectMessage` 方法。平台未提供的任何欄位會是 `null`。

若要與使用者開啟直接訊息，請在機器人上呼叫 `directMessage`：

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->directMessage('slack', $userId)
    ->send('Your export is ready.');
```

在 Telegram 上，您的機器人只能向已經與它開始聊天的使用者傳送直接訊息。

<a name="capabilities"></a>
### 支援功能

每個平台支援的功能組合都不同。如果您在不支援的平台上編輯、刪除、回應、傳送附件、傳送暫時性訊息或開啟直接訊息，Converse 會擲出 `UnsupportedCapabilityException`。請使用 `supports` 與 `Capability` 列舉預先檢查支援情況：

```php
use Laravel\Converse\Enums\Capability;

if ($thread->supports(Capability::EditMessage)) {
    $sent->edit('Updated.');
}
```

此表顯示哪些平台支援最常見的 `Capability` 列舉成員：

<div class="overflow-auto">

| 功能 | Slack | Telegram | GitHub | Teams |
| --- | --- | --- | --- | --- |
| `EditMessage` | 是 | 是 | 是 | 是 |
| `DeleteMessage` | 是 | 是 | 是 | 是 |
| `AddReaction` | 是 | 是 | 是 | 否 |
| `RemoveReaction` | 是 | 是 | 是 | 否 |
| `UpdateStatus` | 是 | 是 | 否 | 是 |
| `SendAttachment` | 是 | 是 | 否 | 否 |
| `DownloadAttachment` | 是 | 是 | 否 | 否 |
| `SendEphemeralMessage` | 是 | 否 | 否 | 否 |
| `OpenDirectMessage` | 是 | 是 | 否 | 否 |
| `ListMessages` | 是 | 否 | 是 | 否 |
| `GetUser` | 是 | 否 | 是 | 否 |
| `GetChannel` | 是 | 是 | 是 | 否 |

</div>

<a name="cards"></a>
## 卡片

卡片是由每個驅動程式原生渲染的結構化訊息。Slack 收到 Block Kit 區塊、Telegram 收到含內嵌鍵盤的格式化文字、GitHub 收到 GitHub Flavored Markdown，而 Microsoft Teams 收到 Adaptive Cards。在 `web` 連線上，卡片只會渲染其備援文字，而不含按鈕或選單：

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Button;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Field;
use Laravel\Converse\Cards\Fields;
use Laravel\Converse\Cards\Text;

$thread->send(
    Card::make('Refund request')
        ->withChildren(
            Text::make('**Order #1042** on the _Pro_ plan'),
            Fields::make(Field::make('Amount', '$49.00')),
            Actions::make(
                Button::make('approve-refund')
                    ->withLabel('Approve')
                    ->withValue('1042')
                    ->primary(),
                Button::make('deny-refund')
                    ->withLabel('Deny')
                    ->withValue('1042')
                    ->danger(),
            ),
        )
        ->withFallback('Refund request for order #1042'),
);
```

Slack 會在通知中顯示備援文字，而其他平台會在卡片沒有可見內容時使用它。如果您省略備援文字，Converse 會改用卡片的標題。`Laravel\Converse\Cards` 命名空間提供下列元素：

<div class="overflow-auto">

| 元素 | 說明 |
| --- | --- |
| `Text` | 一段 Markdown 文字。 |
| `Image` | 含選用替代文字的圖片。 |
| `Fields` 與 `Field` | 成對的標籤與值。 |
| `Table` | 表頭、資料列與選用的說明文字。 |
| `Section` | 一組元素。 |
| `Divider` | 分隔線。 |
| `Link` | 連結。 |
| `Actions` | 一列控制項。 |
| `Button` | 向您的機器人傳送動作的按鈕。 |
| `LinkButton` | 開啟 URL 的按鈕。 |
| `Select` 與 `RadioSelect` | 選項選單。 |

</div>

卡片及其元素都是不可變的。`withLabel` 與 `primary` 等方法會傳回新的執行個體，因此請串接它們，或將傳回的執行個體指定給變數。

當卡片超出平台限制時（例如 `Actions` 列中有超過 25 個控制項，或 `Select` 中有超過 100 個選項），Converse 會擲出 `InvalidCardException`。

<a name="handling-button-clicks"></a>
### 處理按鈕點擊

當使用者點擊 `Button` 時，只要您的處理常式實作 `HandlesActions`，Converse 便會將 `Action` 事件傳遞給處理常式的 `handleAction` 方法。呼叫 `actionId` 可讀取按鈕的 ID，呼叫 `value` 可讀取其值。通常您會在處理點擊後編輯卡片，讓按鈕無法再次被點擊：

```php
use App\Models\Order;
use Laravel\Converse\BotEvents\Action;

/**
 * Handle a button click or menu selection.
 */
public function handleAction(Action $action): void
{
    if ($action->actionId() !== 'approve-refund') {
        return;
    }

    Order::findOrFail($action->value())->refund();

    if ($action->messageId() !== null) {
        $action->thread()->edit($action->messageId(), "Refund for order #{$action->value()} approved.");
    }
}
```

若要將點擊轉送到其他應用程式而不是在您的機器人中處理，請以公開的 HTTPS URL 呼叫 `withCallbackUrl`。Converse 會從佇列任務送出每次點擊，而串接 `once` 只會傳遞第一次點擊：

```php
use Laravel\Converse\Cards\Button;

Button::make('approve-refund')
    ->withLabel('Approve')
    ->withCallbackUrl('https://example.com/webhooks/refunds')
    ->once();
```

每個回呼請求都會傳送包含 `type`、`actionId`、`value`、`user`、`threadId`、`messageId` 與 `deliveryId` 的 JSON 主體。`deliveryId` 值也會出現在 `Converse-Delivery` 標頭中，且在重試之間保持一致，讓您可以去除重複的傳遞。

Converse 會快取回呼按鈕 30 天。在 `once` 按鈕首次被點擊之後，或按鈕過期之後，點擊會改以一般的 `Action` 事件回到您的機器人，因此 `handleAction` 應忽略未預期的動作 ID。

Converse 會使用 `CONVERSE_CALLBACKS_SIGNING_SECRET` 為每個回呼請求簽章，該變數必須設定為專用的隨機密鑰。在沒有此密鑰的情況下傳送回呼按鈕會擲出 `InvalidActionCallbackException`。如果接收的應用程式也使用 Converse，請將 `converse.signed` 中介層附加到該端點。當簽章無效、時間戳記相差超過五分鐘，或 nonce 被重複使用時，`converse.signed` 會以 `403` 回應。請在 `routes/api.php` 中定義該路由，或讓它豁免 CSRF 保護，因為 Converse 不會傳送 CSRF 權杖：

```php
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function () {
    // ...
})->middleware('converse.signed');
```

請以秒數作為中介層參數傳入，以縮短或延長時間戳記的容許範圍：

```php
->middleware('converse.signed:60');
```

如果接收的應用程式不使用 Converse，請將共用的密鑰儲存在 `services.converse.signing_secret` 等設定值中，並自行驗證 `Converse-Signature`。該標頭包含 `v1=`，其後接著以句點串接的 `Converse-Timestamp`、`Converse-Nonce` 與原始請求主體的 HMAC SHA-256 雜湊。請拒絕 `Converse-Timestamp` 過舊的請求：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function (Request $request) {
    $payload = $request->header('Converse-Timestamp').'.'.$request->header('Converse-Nonce').'.'.$request->getContent();

    $signature = 'v1='.hash_hmac('sha256', $payload, config('services.converse.signing_secret'));

    abort_unless(hash_equals($signature, (string) $request->header('Converse-Signature')), 403);
    abort_unless(abs(time() - (int) $request->header('Converse-Timestamp')) <= 300, 403);

    // ...
});
```

<a name="menus"></a>
### 選單

`Select` 與 `RadioSelect` 元素在使用者選擇選項時也會傳送 `Action` 事件。`actionId` 會傳回選單的 ID，而 `value` 會傳回所選選項的值：

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Select;

Actions::make(
    Select::make('priority')
        ->withPlaceholder('Choose a priority')
        ->option('High', 'high')
        ->option('Low', 'low'),
);
```

Slack 會將 `Select` 渲染為下拉式選單，並將 `RadioSelect` 渲染為單選按鈕。Telegram 會將每個選項渲染為按鈕，Teams 會將 `Select` 渲染為下拉式選單並將 `RadioSelect` 渲染為含送出按鈕的單選按鈕，而 GitHub 會將選項渲染為文字。

<a name="link-buttons"></a>
### 連結按鈕

當按鈕應直接在使用者的瀏覽器中開啟 URL，而不是將 `Action` 事件傳送給您的機器人時，請使用 `LinkButton`：

```php
use Laravel\Converse\Cards\LinkButton;

LinkButton::make('View the order', 'https://example.com/orders/1042');
```

<a name="raw-platform-payloads"></a>
### 原始平台酬載

當您需要 `Card` 所提供之外的平台特定格式時，請將驅動程式名稱與原始酬載傳給 `withRaw`。其他平台仍會渲染標準卡片：

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;

Card::make('Release notes')
    ->withChildren(Text::make('Version 2.0 has shipped.'))
    ->withRaw('slack', ['blocks' => [
        ['type' => 'section', 'text' => ['type' => 'mrkdwn', 'text' => '*Version 2.0* has shipped.']],
    ]]);
```

對於 GitHub，請將留言的 Markdown 放在原始酬載的 `body` 鍵中：

```php
->withRaw('github', ['body' => "> [!TIP]\n> **Version 2.0** has shipped."]);
```

對於 Microsoft Teams，請將 Adaptive Card 本身作為原始酬載傳入：

```php
->withRaw('teams', [
    'type' => 'AdaptiveCard',
    'version' => '1.5',
    'body' => [['type' => 'TextBlock', 'text' => '**Version 2.0** has shipped.', 'wrap' => true]],
]);
```

<a name="attachments"></a>
## 附件

在將訊息傳遞給您的機器人之前，Converse 會將每個附加的檔案下載並儲存在您設定的附件磁碟上。使用 `$message->attachments()` 讀取儲存的檔案：

```php
foreach ($message->attachments() as $attachment) {
    $name = $attachment->name();
    $mimeType = $attachment->mimeType();
    $contents = $attachment->contents();

    $attachment->store('exports/'.$name);
}
```

根據預設，Converse 每則訊息最多接受 5 個檔案，每個檔案最大 10 MB，且僅限圖片、PDF、純文字與 CSV 檔案。Converse 會從檔案內容而非檔名來驗證每個檔案的 MIME 類型。您可以在 `config/converse.php` 的 `attachments` 之下調整這些限制，其中 `mime_types` 接受 `image/*` 等萬用字元。相同的限制也適用於 [`web` 連線](#web-chat)上的上傳，超過這些限制的訊息會以 `422` 回應被拒絕。

未通過這些檢查的檔案不會被儲存。使用 `unavailableAttachments` 檢視被略過的檔案，並使用 `unavailable` 讀取每個檔案被拒絕的原因：

```php
foreach ($message->unavailableAttachments() as $attachment) {
    $message->thread()->send(
        "I skipped {$attachment->name()}: {$attachment->unavailable()}."
    );
}
```

GitHub 不會將附件傳送給機器人，因此 `attachments` 在 GitHub 上一律傳回空集合。

> [!WARNING]
> 由於這些檔案是由使用者上傳，Converse 拒絕將它們儲存在公開的磁碟上。當您的佇列工作者與網頁伺服器在不同的伺服器上執行時，請使用 [S3 等物件儲存體](#database-and-cache)，讓兩個處理程序都能存取這些檔案。

若要從您的機器人傳送檔案，請將 `Attachment` 執行個體與選用的說明文字傳給 `sendAttachment`：

```php
use Laravel\Converse\Attachment;

$thread->sendAttachment(Attachment::fromStorage('reports/summary.pdf'), "This month's summary.");

$thread->sendAttachment(Attachment::fromPath(storage_path('app/exports/orders.csv')));

$thread->sendAttachment(Attachment::fromContents($csv, 'export.csv', 'text/csv'));
```

<a name="web-chat"></a>
## 網頁聊天

Converse 也可以直接在您應用程式的網頁中提供聊天功能。網頁聊天會將註冊在 `web` 連線上的機器人，與 `@laravel/converse-react` 或 `@laravel/converse-vue` 的 `Chat` 元件搭配使用。

在 `converse:install` 期間對網頁聊天提示回答是，會為您建立所有基本架構：它會將 `assistant` 註冊到 `web` 連線、發佈網頁聊天遷移檔案、發佈聊天頁面及其元件、加入 `/chat` 路由，並詢問是否要安裝與建置前端套件。

安裝程式會將聊天頁面發佈到 `resources/js/pages`，並將其元件發佈到 `resources/js/components/converse`，您可以在那裡自由自訂它們。除非您傳入 `--force`，否則重新執行 `converse:install` 絕不會覆寫已發佈的檔案。

<a name="rendering-the-chat"></a>
### 渲染聊天介面

若要手動設定網頁聊天，請先發佈並執行網頁聊天遷移檔案，它會建立儲存每個網頁輪次及其事件的資料表：

```shell
php artisan vendor:publish --tag=converse-web-migrations

php artisan migrate
```

接著，在 `routes/bot.php` 中將您的機器人註冊到 `web` 連線：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web');
```

`web` 連線上的任何代理都必須使用 AI SDK 的 `RemembersConversations` trait，因為 Converse 會從代理儲存的對話中讀取瀏覽器的訊息紀錄。

處理常式機器人也能在 `web` 連線上運作。每則網頁訊息都會以直接訊息的形式抵達，而既未實作 `HandlesDirectMessages` 也未實作 `HandlesMessages` 的處理常式，會在 `handleMention` 中接收它們。

`web` 連線會註冊用於傳送訊息、串流事件、下載附件與取消輪次的路由。這些路由會套用 `config/converse.php` 中 `middleware` 之下列出的每個中介層，預設為 `['web']`。您的[機器人中介層](#middleware)也會在網頁輪次上執行。

接著，使用 `Converse::chat` 將聊天 props 傳給您的 Inertia 頁面。這些 props 包含已通過身分驗證的使用者與該機器人的最新討論串，以及該機器人端點的 URL。請以 `auth` 中介層保護該頁面路由，讓已登入的使用者擁有該聊天。除非您[允許訪客](#allowing-guests)，否則在沒有已通過身分驗證的使用者時呼叫 `Converse::chat` 會擲出 `AuthenticationException`，而機器人的路由會以 `401` 回應：

```php
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function () {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant'),
    ]);
})->middleware('auth')->name('chat');
```

請為您的框架安裝前端套件：

```shell tab=React
npm install @laravel/converse-react
```

```shell tab=Vue
npm install @laravel/converse-vue
```

最後，從您的頁面以 `chat` prop 渲染 `Chat` 元件。它的 render prop 或 slot 會提供討論串的 `messages`、供使用者草稿使用的 `composer`，以及 `isAwaitingContent`。呼叫 `composer.submit` 會傳送並清除草稿，而 `composer.clear` 會在不傳送的情況下清空它。當回覆已開始但尚無內容時，`isAwaitingContent` 會傳回 `true`，因此您可以顯示「Thinking...」指示：

```tsx tab=React
import { Chat } from "@laravel/converse-react";
import type { ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    return (
        <Chat chat={chat}>
            {({ messages, composer, isAwaitingContent }) => (
                <>
                    {messages.map((message) => (
                        <div key={message.key}>
                            <strong>{message.role}</strong>
                            <p>{isAwaitingContent(message) ? "Thinking..." : message.content}</p>
                        </div>
                    ))}

                    <form
                        onSubmit={(event) => {
                            event.preventDefault();
                            composer.submit();
                        }}
                    >
                        <input
                            value={composer.draft}
                            onChange={(event) => composer.setDraft(event.target.value)}
                        />

                        <button type="submit">Send</button>
                    </form>
                </>
            )}
        </Chat>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat } from "@laravel/converse-vue";
import type { ChatPayload } from "@laravel/converse-vue";

defineProps<{ chat: ChatPayload }>();
</script>

<template>
    <Chat :chat v-slot="{ messages, composer, isAwaitingContent }">
        <div v-for="message in messages" :key="message.key">
            <strong>{{ message.role }}</strong>
            <p>{{ isAwaitingContent(message) ? "Thinking..." : message.content }}</p>
        </div>

        <form @submit.prevent="composer.submit()">
            <input v-model="composer.draft" />

            <button type="submit">Send</button>
        </form>
    </Chat>
</template>
```

每則訊息的 `content` 屬性保存其完整文字。當輪次包含工具呼叫或推理時，請改為渲染 `message.parts`，以依每段抵達的順序顯示它們。不同於 `isAwaitingContent`，`isAwaitingNextPart` 在工具呼叫結束而模型準備下一段時也會傳回 `true`，因此您可以讓「Thinking...」指示持續顯示在這些段落下方，直到回覆恢復。

由 AI 服務提供者本身執行的工具（例如 `WebSearch` 或 `WebFetch`）會以每次呼叫一個 `provider-tool` 段落的形式出現。`toolName` 保存工具的名稱，`state` 會從 `running` 轉變為 `complete` 或 `error`，而 `data` 會帶有服務提供者的最新詳細資料，例如搜尋查詢。

每則訊息的 `citations` 陣列會列出每個被引用的來源一次。每個項目提供 `title`、`url` 與 `host`（例如 `laravel.com`），讓您可以在回覆下方顯示引用。

若要在回覆串流進來時將每個新提示捲動到訊息紀錄的頂端，請查看[捲動訊息紀錄](#scrolling-the-transcript)。

聊天的 `status` 值會追蹤目前狀態：`ready`、`submitted`、`streaming`、`resuming` 或 `error`。例如，在 `status` 為 `submitted` 或 `streaming` 時顯示狀態訊息：

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, status }) => (
        <>
            {/* ... */}

            {(status === "submitted" || status === "streaming") && <p>Answering...</p>}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, status }">
    <!-- ... -->

    <p v-if="status === 'submitted' || status === 'streaming'">Answering...</p>
</Chat>
```

由於在輪次進行中傳送的訊息會[自動排入佇列](#sending-messages-from-the-browser)，您不需要在機器人回覆時停用輸入。

輪次結束後，訊息的 `id` 會更新為已保存的資料庫 ID，而 `key` 保持不變。請務必以 `message.key` 作為渲染訊息的 key，這樣 React 或 Vue 就不會在輪次結束時重新掛載它們。

Converse 會將 Markdown 而非 HTML 串流到瀏覽器。在回覆串流期間，其 Markdown 可能暫時不完整，例如尚未關閉的連結。請將 `message.content` 傳給 `renderStreamingMarkdown`，它會跳脫不安全的輸入，並傳回可在 React 中用於 `dangerouslySetInnerHTML` 或在 Vue 中用於 `v-html` 的安全 HTML：

```tsx tab=React
import { renderStreamingMarkdown } from "@laravel/converse-react";

{messages.map((message) => (
    <div
        key={message.key}
        dangerouslySetInnerHTML={{ __html: renderStreamingMarkdown(message.content) }}
    />
))}
```

```vue tab=Vue
<script setup lang="ts">
import { renderStreamingMarkdown } from "@laravel/converse-vue";
</script>

<template>
    <div
        v-for="message in messages"
        :key="message.key"
        v-html="renderStreamingMarkdown(message.content)"
    />
</template>
```

<a name="scrolling-the-transcript"></a>
#### 捲動訊息紀錄

與大多數 AI 聊天介面一樣，`Chat` 可以將每個新的使用者提示捲動到訊息紀錄的頂端，並在回覆於下方串流時將其固定在該處。使用者會從第一行開始閱讀答案，而不必一直捲動到畫面底部。

若要啟用此行為，請將 `composer.container` 作為 `ref` 附加到您可捲動的訊息紀錄元素上，將 `promptAttribute` 加入每個使用者訊息元素，並在訊息紀錄末端放置一個具有 `composer.spacerStyle` 的空元素。此間隔元素會在底部建立足夠的空間，讓最新的提示能捲動到頂端。

由於捲動的是訊息紀錄容器而不是頁面，全頁聊天會將可捲動容器放在表單上方，並置於填滿視埠的 flex 直向容器中。`converse:install` 建立的聊天基本架構已採用此版面配置：

```tsx tab=React
import { promptAttribute } from "@laravel/converse-react";

<div className="flex h-dvh flex-col">
    <div ref={composer.container} className="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
        {messages.map((message) => (
            <div key={message.key} {...(message.role === "user" ? { [promptAttribute]: "" } : {})}>
                {message.content}
            </div>
        ))}

        <div style={composer.spacerStyle} />
    </div>

    <form>{/* ... */}</form>
</div>
```

```vue tab=Vue
<script setup lang="ts">
import { promptAttribute } from "@laravel/converse-vue";
</script>

<template>
    <div class="flex h-dvh flex-col">
        <div :ref="composer.container" class="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
            <div
                v-for="message in messages"
                :key="message.key"
                v-bind="message.role === 'user' ? { [promptAttribute]: '' } : {}"
            >
                {{ message.content }}
            </div>

            <div :style="composer.spacerStyle" />
        </div>

        <form><!-- ... --></form>
    </div>
</template>
```

在會渲染標頭（header）的版面配置中（例如入門套件的應用程式版面配置），請將該直行的大小調整為填滿標頭下方的空間，而不是整個視口。

根據預設，`Chat` 會將每個新提示固定在可捲動容器頂端下方 24 像素處。請在可捲動元素上以 `scroll-padding-top` 變更該位移。由於 `Chat` 會在每個新提示時讀取該屬性，因此此位移可以回應斷點：

```tsx tab=React
<div ref={composer.container} className="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

```vue tab=Vue
<div :ref="composer.container" class="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

您也可以將像素數值傳給 `Chat` 上的 `anchorOffset` prop，它會覆寫 CSS 屬性：

```tsx tab=React
<Chat chat={chat} anchorOffset={48}>
```

```vue tab=Vue
<Chat :chat :anchor-offset="48">
```

無論您使用 `scroll-padding-top` 或 `anchorOffset`，請在訊息之間至少留出這麼大的間隙，讓先前的訊息保持在視野外。上述的 `gap-6` 工具類別對應預設的 24 像素位移。

若要完全停用提示錨定（例如在精簡的側邊欄聊天中），請將 `false` 傳給 `Chat` 上的 `anchorPrompts` prop。

<a name="running-web-turns"></a>
### 執行網頁輪次

`web` 連線設定在 `config/converse.php` 中：

```php
'web' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guard' => env('CONVERSE_WEB_GUARD'),
    'guests' => env('CONVERSE_WEB_GUESTS', false),
    'transport' => env('CONVERSE_WEB_TRANSPORT', 'stream'),
],
```

根據預設，Converse 會將每個網頁輪次派送到您的佇列，因此必須有[佇列工作者](/docs/{{version}}/queues#running-the-queue-worker)在執行。每個輪次最多可執行 `CONVERSE_TURN_TIMEOUT` 秒，除非您以 `run_timeout` 為每個連線覆寫。

> [!WARNING]
> 您佇列連線的 [`retry_after`](/docs/{{version}}/queues#job-expiration) 值必須大於此逾時時間。否則，當使用者傳送訊息時，Converse 會擲出例外。

當您的應用程式使用 `sync` 佇列驅動程式時，Converse 會在傳送 HTTP 回應之後執行該輪次，因此不需要佇列工作者。這在 `php artisan serve` 下無法運作，因為內建的 PHP 伺服器無法提早完成回應。在本機上，請改用 [Laravel Herd](https://herd.laravel.com)。在回應之後執行的輪次不會套用輪次逾時。

<a name="streaming-and-polling"></a>
#### 串流與輪詢

根據預設，瀏覽器會透過伺服器傳送事件串流讀取每個輪次的事件，在輪次執行期間持續佔用一個 PHP 工作者。為了避免在長時間的輪次中佔用 PHP 工作者，請使用 `CONVERSE_WEB_TRANSPORT` 改用輪詢：

```ini
CONVERSE_WEB_TRANSPORT=poll
```

改用輪詢後，瀏覽器每 2 秒檢查一次新事件，或若在連線上設定了 `poll_interval`，則按其秒數檢查一次，因此答案會以短區塊而非逐個詞元抵達。您也可以在 `routes/bot.php` 中為單一機器人以 `poll` 或 `stream` 設定傳輸方式，並傳入選用的間隔秒數：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web')
    ->poll(5);
```

Converse 會將每個使用者每分鐘跟隨討論串串流的次數限制為 10 次，讓單一訪客無法透過反覆重新開啟串流來佔用工作者。輪詢與追趕請求不受速率限制。若要調整此限制，請在 `AppServiceProvider` 的 `boot` 方法中定義 `converse-stream` [速率限制器](/docs/{{version}}/routing#rate-limiting)：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-stream', function (Request $request) {
    return $request->boolean('follow', true)
        ? Limit::perMinute(5)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('thread'))
        : Limit::none();
});
```

您的限制器會在每個串流請求上執行，因此對於 `follow` 為 `false` 的追趕請求，請傳回 `Limit::none()`。

<a name="limiting-turns"></a>
#### 限制輪次

由於每個輪次都可能呼叫您的 AI 服務提供者，Converse 會將每個使用者在其所有討論串中、每個機器人每分鐘限制為 10 個輪次。由於[訪客](#allowing-guests)可能開啟新的工作階段來重設其每個工作階段的計數器，Converse 也會將共用同一個 IP 位址的所有訪客，限制為每個機器人每分鐘 30 個輪次。被拒絕的請求（例如重複的請求或在討論串被鎖定時傳送的訊息）不計入此限制。若要自訂此限制，請在 `AppServiceProvider` 的 `boot` 方法中定義 `converse-send` [速率限制器](/docs/{{version}}/routing#rate-limiting)：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-send', function (Request $request) {
    return Limit::perMinute(30)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('bot'));
});
```

以使用者與機器人作為限制的鍵值，可讓每個機器人擁有各自的配額。如果您的 `web` 連線使用自訂的[`guard`](#identifying-web-users)，請從該守衛讀取使用者，例如 `$request->user('admin')`。傳回 `Limit::none()` 可停用輪次速率限制。由於 Converse 會在輪次產生回應之前檢查限制，`converse-send` 不支援 `after` 限制。

您也可以一起傳回多個限制。例如，結合每分鐘的限制來阻止突發流量，以及每日的限制來限制每位使用者的 AI 支出：

```php
RateLimiter::for('converse-send', function (Request $request) {
    $key = ($request->user()?->id ?: $request->ip()).'|'.$request->route('bot');

    return [
        Limit::perMinute(10)->by($key),
        Limit::perDay(200)->by($key),
    ];
});
```

當使用者超出限制時，Converse 會以 `429` 回應。聊天會將 [`errorCode`](#handling-errors) 設為 `rate_limited`，並在 `error` 中填入需要等待的秒數。`Chat` 會自動將該訊息以及等待期間傳送的任何訊息重新排入佇列，並在冷卻結束後傳送它們。`waitingUntil` 保存以 epoch 毫秒表示的結束時間戳記，而 `waitingSeconds` 會每秒倒數，讓您可以顯示即時倒數：

```tsx tab=React
{waitingSeconds !== null && <p>Sending again in {waitingSeconds}s.</p>}
```

```vue tab=Vue
<p v-if="waitingSeconds !== null">Sending again in {{ waitingSeconds }}s.</p>
```

Converse 也會將每個使用者在其所有討論串中、每個機器人的並行執行輪次上限設為 3，超過該上限時會以 `429` 與 `concurrent_turn_limit` 錯誤碼回應。您可以在 `config/converse.php` 中 `web` 連線上的 `concurrent_turns` 變更此上限：

```php
'web' => [
    'driver' => 'web',
    // ...
    'concurrent_turns' => 5,
],
```

將 `concurrent_turns` 設為 `0` 可允許無限的並行輪次。請勿將 Laravel 的 `throttle` 中介層加入 `web` 連線的 `middleware` 陣列，因為它也會限制串流、取消與檔案下載請求。

<a name="paginating-messages"></a>
### 分頁訊息

在 [Inertia](https://inertiajs.com) 應用程式中，`Converse::chat` 會將最新的 50 則訊息載入為 Inertia 的捲動 prop。使用 `perPage` 變更每頁大小：

```php
'chat' => Converse::chat('assistant')->perPage(20),
```

若要在使用者向上捲動時載入較舊的訊息，請將 `infiniteScrollProps` 展開到 Inertia 的 `InfiniteScroll` 元件上，並只將訊息包在它裡面：

```tsx tab=React
import { InfiniteScroll } from "@inertiajs/react";

<Chat chat={chat}>
    {({ messages, infiniteScrollProps }) => (
        <InfiniteScroll {...infiniteScrollProps!}>
            {messages.map((message) => (
                <article key={message.key}>{message.content}</article>
            ))}
        </InfiniteScroll>
    )}
</Chat>
```

```vue tab=Vue
<script setup lang="ts">
import { InfiniteScroll } from "@inertiajs/vue3";
</script>

<template>
    <Chat :chat v-slot="{ messages, infiniteScrollProps }">
        <InfiniteScroll v-bind="infiniteScrollProps!">
            <article v-for="message in messages" :key="message.key">
                {{ message.content }}
            </article>
        </InfiniteScroll>
    </Chat>
</template>
```

在 Inertia 之外，`infiniteScrollProps` 會是 `null`，而聊天 props 只包含最新一頁的訊息。由於 `Converse::chat` 傳回的 `ChatProps` 物件實作了 `Arrayable` 與 `Jsonable`，您也可以將它傳給 Blade 檢視，或從路由以 JSON 傳回它。

<a name="starting-new-threads"></a>
### 開始新討論串

將 `new: true` 傳給 `Converse::chat` 可開始全新的討論串，而不是繼續使用者最新的討論串。若要建立「New conversation」按鈕，請加入一個 POST 路由，將 `new_conversation` 閃存到工作階段並重新導向回聊天，然後將該工作階段旗標轉傳給 `Converse::chat`：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function (Request $request) {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant', new: $request->session()->has('new_conversation')),
    ]);
})->middleware('auth')->name('chat');

Route::post('/chat/new', function () {
    return to_route('chat')->with('new_conversation', true);
})->middleware('auth')->name('chat.new');
```

由於閃存的值只持續一個請求，該重新導向會開啟一個新的討論串。一旦使用者在其中傳送訊息，重新載入頁面便會繼續該新討論串。

在 Inertia 頁面上，請將按鈕包在 Inertia 的 `Form` 元件中，並在提交時重設 `chat.messages`。否則，`InfiniteScroll` 會在相同頁面的造訪之間保留其捲動狀態，並顯示先前討論串的較舊訊息：

```tsx tab=React
import { Form } from "@inertiajs/react";

<Form action="/chat/new" method="post" options={{ reset: ["chat.messages"] }}>
    <button type="submit">New conversation</button>
</Form>
```

```vue tab=Vue
<script setup lang="ts">
import { Form } from "@inertiajs/vue3";
</script>

<template>
    <Form action="/chat/new" method="post" :options="{ reset: ['chat.messages'] }">
        <button type="submit">New conversation</button>
    </Form>
</template>
```

<a name="sending-messages-from-the-browser"></a>
### 從瀏覽器傳送訊息

除了使用 `composer`，您也可以透過程式設計方式使用聊天的 `send` 函式傳送訊息。根據預設，在輪次執行期間傳送的訊息會在瀏覽器中等待，直到該輪次結束。`queued` 會公開這些待處理的訊息，而重新載入頁面會將它們捨棄，因為它們只存在於瀏覽器記憶體中。

使用 `Chat` 上的 `queue` prop 控制輪次進行中的訊息行為：

<div class="content-list" markdown="1">

- `queue`：保留訊息直到目前的輪次結束。這是預設值。
- `drop`：捨棄訊息。
- `interrupt`：停止目前的輪次並傳送新訊息。

</div>

例如，每當使用者傳送新訊息時中斷進行中的回覆：

```tsx tab=React
<Chat chat={chat} queue="interrupt">
```

```vue tab=Vue
<Chat :chat queue="interrupt">
```

當訊息被捨棄時，`send` 會解析為 `false`。被中斷的輪次會在下一個串流事件時停止，不過您的 AI 服務提供者仍會就已產生的詞元計費。

若要讓使用者手動停止回覆，請呼叫 `cancel`。任何已經串流的部分答案會留在畫面上。

網頁聊天只會在輪次執行期間從伺服器讀取更新，因此從其他瀏覽器分頁或裝置傳送的訊息，通常會在下一次傳送或重新載入時出現。若要更早取得更新，請透過 `Chat` 上的 ref 呼叫 `sync`，例如在[廣播事件](/docs/{{version}}/broadcasting)抵達時：

```tsx tab=React
import { Chat, type ChatPayload, type ChatRef } from "@laravel/converse-react";
import { useRef } from "react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const conversation = useRef<ChatRef>(null);

    function onThreadChanged() {
        conversation.current?.sync();
    }

    return <Chat chat={chat} ref={conversation}>{/* ... */}</Chat>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat, type ChatPayload } from "@laravel/converse-vue";
import { useTemplateRef } from "vue";

defineProps<{ chat: ChatPayload }>();

const conversation = useTemplateRef("conversation");

function onThreadChanged() {
    conversation.value?.sync();
}
</script>

<template>
    <Chat ref="conversation" :chat>
        <!-- ... -->
    </Chat>
</template>
```

Converse 會在輪次開始與完成時派送 `WebTurnAccepted` 與 `WebTurnFinished`。這兩個事件都會公開 `thread` 與 `owner`，因此您可以在擁有者的私人頻道上廣播一個輕量的 ping 而不傳送任何酬載，因為 `sync` 會直接從討論串串流取得新事件：

```php
use App\Models\User;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\Event;
use Laravel\Converse\Events\WebTurnAccepted;
use Laravel\Converse\Events\WebTurnFinished;

Event::listen(function (WebTurnAccepted|WebTurnFinished $event) {
    $owner = $event->owner();

    if ($owner instanceof User) {
        Broadcast::private("App.Models.User.{$owner->id}")->as('ChatUpdated')->send();
    }
});
```

在您的頁面上使用 Laravel Echo 聆聽 `.ChatUpdated` 並呼叫 `onThreadChanged`。由於對訪客而言 `$event->owner()` 會傳回 `null`，此範例只會向已登入的使用者廣播。

在 `WebTurnAccepted` 上，對於全新討論串中的第一則訊息，`isFirstTurn()` 會傳回 `true`，這在您想要重新整理側邊欄的對話清單時很有用。

<a name="sending-files-from-the-browser"></a>
### 從瀏覽器傳送檔案

composer 可以在訊息草稿旁附加檔案。當使用者挑選或貼上檔案時呼叫 `composer.addFiles`，使用 `composer.removeFile` 移除其中一個，並讀取 `composer.files` 來渲染待處理的附件。提交 composer 會將附加的檔案隨草稿一起傳送：

```tsx tab=React
<form
    onSubmit={(event) => {
        event.preventDefault();
        composer.submit();
    }}
>
    <input
        type="file"
        multiple
        accept={composer.accept}
        onChange={(event) => {
            composer.addFiles(event.target.files ?? []);
            event.target.value = "";
        }}
    />

    {composer.files.map((file, index) => (
        <button
            key={`${file.name}-${index}`}
            type="button"
            onClick={() => composer.removeFile(file)}
        >
            Remove {file.name}
        </button>
    ))}

    <input
        value={composer.draft}
        onChange={(event) => composer.setDraft(event.target.value)}
    />

    <button type="submit">Send</button>
</form>
```

```vue tab=Vue
<script setup lang="ts">
function pickedFiles(event: Event): File[] {
    const input = event.target as HTMLInputElement;
    const files = Array.from(input.files ?? []);

    input.value = "";

    return files;
}
</script>

<template>
    <form @submit.prevent="composer.submit()">
        <input
            type="file"
            multiple
            :accept="composer.accept"
            @change="composer.addFiles(pickedFiles($event))"
        />

        <button
            v-for="(file, index) in composer.files"
            :key="`${file.name}-${index}`"
            type="button"
            @click="composer.removeFile(file)"
        >
            Remove {{ file.name }}
        </button>

        <input v-model="composer.draft" />

        <button type="submit">Send</button>
    </form>
</template>
```

每次選取後清除檔案輸入欄位，可讓使用者再次挑選同一個檔案。

`composer.accept` 會為檔案輸入欄位的 `accept` 屬性提供允許的 MIME 類型。composer 也會在檔案加入時依據您的[附件限制](#attachments)進行驗證，讓無效的檔案在上傳前就被攔截，並在 `composer.rejectedFiles` 中列出被拒絕的檔案及其原因：

```tsx tab=React
{composer.rejectedFiles.map(({ file, reason }, index) => (
    <p key={`${file.name}-${index}`}>
        {file.name}: {reason}
    </p>
))}
```

```vue tab=Vue
<p
    v-for="({ file, reason }, index) in composer.rejectedFiles"
    :key="`${file.name}-${index}`"
>
    {{ file.name }}: {{ reason }}
</p>
```

由於瀏覽器僅從檔名推斷 MIME 類型，composer 會讓文字檔與未回報 MIME 類型的檔案傳遞到伺服器，由 Converse 檢查檔案內容。

您也可以直接將檔案傳給 `send`，而訊息可以只包含檔案而沒有文字：

```ts
send("Here is the receipt.", { files: [file] });
```

附加的檔案會立即以 `file` 段落的形式出現在使用者的訊息上。其 `url` 屬性對新傳送的檔案保存瀏覽器的物件 URL（object URL），對已儲存的檔案保存簽章的下載 URL。簽章 URL 只有討論串的擁有者可以存取，且預設在一天後過期，或在 `config/converse.php` 的 `attachments` 陣列中的 `url_ttl` 秒後過期。瀏覽器會內嵌顯示圖片、音訊與影片，並下載其他檔案類型。

Converse 會將瀏覽器上傳的檔案儲存到您的附件磁碟，與[其他平台的附件](#attachments)存放在一起。處理常式透過 `$message->attachments()` 讀取它們，而[代理](#ai-agents)會將它們作為提示附件接收。由於您的佇列工作者會寫入每個檔案，而您的網頁伺服器會將它提供回瀏覽器，當它們在不同的伺服器上執行時，請設定 [S3 等物件儲存體](#database-and-cache)。

伺服器也會強制執行您的[附件限制](#attachments)，以 `422` 回應拒絕無效的上傳。`validationErrors` 會在 `files.0`、`files.1` 等之下列出每個檔案的錯誤，並在 `files` 之下列出整次上傳的錯誤（例如超過檔案數量）。由於只有一般訊息可以攜帶檔案，將檔案附加到[核准回應](#approving-tools-in-the-browser)或斜線指令也會以 `422` 回應驗證失敗。

瀏覽器會以 multipart 請求提交含檔案的訊息。PHP 會丟棄大於 `upload_max_filesize` 的檔案，而 PHP 的 `post_max_size` 與您網頁伺服器的請求主體限制（例如 Nginx 的 `client_max_body_size`）會以 `413` 拒絕過大的請求。請確保這些伺服器限制至少與您在 `config/converse.php` 中允許的最大檔案與訊息大小一樣大。

<a name="approving-tools-in-the-browser"></a>
### 在瀏覽器中核准工具

當代理暫停以等待[工具核准](#tool-approvals)時，其訊息狀態會變為 `awaiting_approval`，而 `message.approvals` 會列出每個等待中的工具呼叫。請在該訊息上渲染待處理的核准，並將 **Approve** 與 **Reject** 按鈕連接到 `approve` 與 `reject`：

```tsx tab=React
<Chat chat={chat}>
    {({ messages, can, approve, reject, streaming }) =>
        messages.map((message) => (
            <article key={message.key}>
                <p>{message.content}</p>

                {can.approve &&
                    message.approvals.map((approval) => (
                        <div key={approval.id}>
                            <p>{approval.tool}</p>
                            {approval.reason && <p>{approval.reason}</p>}

                            <button disabled={streaming} onClick={() => approve(approval.id)}>
                                Approve
                            </button>

                            <button disabled={streaming} onClick={() => reject(approval.id)}>
                                Reject
                            </button>
                        </div>
                    ))}
            </article>
        ))
    }
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, can, approve, reject, streaming }">
    <article v-for="message in messages" :key="message.key">
        <p>{{ message.content }}</p>

        <template v-if="can.approve">
            <div v-for="approval in message.approvals" :key="approval.id">
                <p>{{ approval.tool }}</p>
                <p v-if="approval.reason">{{ approval.reason }}</p>

                <button :disabled="streaming" @click="approve(approval.id)">Approve</button>
                <button :disabled="streaming" @click="reject(approval.id)">Reject</button>
            </div>
        </template>
    </article>
</Chat>
```

由於處理常式機器人絕不會暫停以等待工具核准，對處理常式機器人而言 `can.approve` 會是 `false`。

聊天的 `pendingApprovals` 值也會公開最新等待中訊息的核准，因此您可以在訊息紀錄之外渲染核准提示，例如在訊息表單上方。

當一個輪次同時因多個工具呼叫而暫停時，`approve` 與 `reject` 會將每個決定收集到以核准 ID 為鍵的 `decisions` 中，並在每個工具呼叫都有答案後一起傳送所有決定。使用 `decisions` 來顯示使用者已經回答的項目：

```tsx tab=React
{decisions[approval.id] && <p>Waiting for the other approvals...</p>}
```

```vue tab=Vue
<p v-if="decisions[approval.id]">Waiting for the other approvals...</p>
```

若要一次呼叫就提交每個決定，請將核准 ID 的對應表傳給 `respond`：

```ts
await respond({
    "call-1": { action: "approve" },
    "call-2": { action: "reject" },
});
```

Converse 會在網頁輪次因核准而暫停時派送 `WebApprovalRequested`，並在瀏覽器提交其決定時派送 `WebApprovalResolved`。兩個事件都會公開 `thread` 與 `approvals`，而 `WebApprovalResolved` 提供 `decisionFor` 來檢視特定核准的決定。

<a name="reacting-to-the-chat"></a>
### 對聊天訊息回應

`Chat` 上的 `onToolResult` 回呼會在工具呼叫傳回結果時立即觸發。當代理的工具修改了應用程式資料時，請使用 `onToolResult` 重新整理受影響的 Inertia props：

```tsx tab=React
<Chat chat={chat} onToolResult={() => router.reload({ only: ["todos"] })}>
```

```vue tab=Vue
<Chat :chat :on-tool-result="() => router.reload({ only: ['todos'] })">
```

此回呼會收到工具呼叫段落，其中包含 `toolName`、`input`、`output`、`errorText` 與 `state`，其值為 `complete`、`error` 或 `denied`。對於需要[核准](#approving-tools-in-the-browser)的工具，`onToolResult` 會在使用者處理完核准之後執行。

`onFinish` 回呼會在每個輪次結束時收到機器人的訊息。由於因核准而暫停也會結束目前的輪次，`message.status` 可能是 `awaiting_approval`：

```tsx tab=React
<Chat chat={chat} onFinish={(message) => console.log(message.content)}>
```

```vue tab=Vue
<Chat :chat :on-finish="(message) => console.log(message.content)">
```

這兩個回呼也會在聊天讀取從其他分頁或裝置傳送的輪次後為它們觸發，例如在呼叫 [`sync`](#sending-messages-from-the-browser) 之後。如果某個分頁在那些事件被[修剪](#pruning-threads)之後重新連線，聊天會從已儲存的訊息紀錄追上進度，而不會呼叫這兩個回呼。

對於較低層級的整合，`onEvent` 會在每個原始 AG-UI 事件串流進來時接收它。

<a name="handling-errors"></a>
### 處理錯誤

當請求失敗時，使用者的訊息會留在畫面上，而 `error` 保存錯誤訊息。呼叫 `retry` 可重新傳送失敗的請求，或呼叫 `clearError` 將它關閉。由於處理常式機器人不會重播失敗的輪次，請在渲染重試按鈕之前檢查 `can.retry`：

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, error, can, retry, clearError }) => (
        <>
            {/* ... */}

            {error && (
                <div>
                    <p>{error}</p>

                    {can.retry && <button onClick={() => retry()}>Retry</button>}

                    <button onClick={() => clearError()}>Dismiss</button>
                </div>
            )}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, error, can, retry, clearError }">
    <!-- ... -->

    <div v-if="error">
        <p>{{ error }}</p>

        <button v-if="can.retry" @click="retry()">Retry</button>

        <button @click="clearError()">Dismiss</button>
    </div>
</Chat>
```

除了 `error` 之外，`errorCode` 提供機器可讀的代碼，例如當使用者回應已不再待處理的核准時會是 `approval_mismatch`。當伺服器以 `422` 拒絕請求時（例如上傳超過您的[附件限制](#attachments)），`validationErrors` 會保存以欄位名稱為鍵的錯誤。呼叫 `clearError` 會重設這三個值。

若要在每次請求失敗時執行副作用，請將 `onError` 回呼傳給 `Chat`：

```tsx tab=React
<Chat chat={chat} onError={(error) => console.error(error)}>
```

```vue tab=Vue
<Chat :chat :on-error="(error) => console.error(error)">
```

<a name="identifying-web-users"></a>
### 識別網頁使用者

根據預設，Converse 會將每個網頁聊天與登入您應用程式預設身分驗證守衛的使用者關聯。若要使用其他守衛（例如管理面板守衛），請在 `config/converse.php` 中 `web` 連線上設定 `guard`，並以相符的中介層（例如 `auth:admin`）保護您的聊天頁面路由：

```php
'guard' => 'admin',
```

如果網頁聊天應限定於 `User` 模型以外的對象（例如 `TeamMember`），請在 `AppServiceProvider` 的 `boot` 方法中以 `Converse::resolveUsersUsing` 註冊閉包。該閉包會接收傳入的 `Request` 與 web 連線的名稱：

```php
use App\Models\TeamMember;
use Illuminate\Http\Request;
use Laravel\Converse\Facades\Converse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Converse::resolveUsersUsing(function (Request $request, string $connection): ?TeamMember {
        return $request->user()?->currentTeamMember;
    });
}
```

您的解析器必須傳回 Eloquent 模型或具有 `id` 屬性的物件，而且它只應傳回目前請求被授權以其身分聊天的參與者。一旦註冊了解析器，Converse 會忽略連線的 `guard` 選項，因此請在閉包內從您需要的任何守衛讀取使用者，例如 `$request->user('admin')`。

您的解析器也會在[終端機聊天](#chatting-from-the-terminal)使用 `--user` 時執行。在該情況下，Converse 會傳入終端機連線名稱，以及一個其 `user` 方法傳回從該守衛載入之使用者的請求。

在 `web` 連線上，每個機器人事件的 `user` 方法會傳回由解析後模型的鍵與 `name` 屬性建構的 `Laravel\Converse\User`。若要自訂這些欄位，請在您的 `User` 模型或解析器傳回的模型上定義 `toConverseUser`：

```php
use Laravel\Converse\User as ConverseUser;

/**
 * Get the Converse representation of the user.
 */
public function toConverseUser(): ConverseUser
{
    return new ConverseUser(
        id: (string) $this->getKey(),
        name: $this->name,
        username: $this->email,
    );
}
```

<a name="allowing-guests"></a>
### 允許訪客

根據預設，Converse 會封鎖未登入訪客的網頁聊天請求。若要在 `web` 連線上允許訪客，請在 `config/converse.php` 中將 `guests` 設為 `true`，或在 `.env` 中設定 `CONVERSE_WEB_GUESTS=true`：

```php
'guests' => true,
```

由於訪客聊天會為任何訪客執行您的代理，Converse 會自動套用 [`converse-send` 速率限制器](#limiting-turns)，限制為每個工作階段每分鐘 10 個輪次，以及每個 IP 位址每分鐘 30 個輪次。您可以在 `converse-send` 中收緊這些限制，或降低連線上的 `concurrent_turns`。

請從您的聊天頁面路由移除 `auth` 與 `verified` 中介層，讓訪客可以載入該頁面。Converse 會將每個訪客的討論串限定在其工作階段內，而每個機器人事件的 `user` 方法會傳回匿名使用者。

若要在不開放整個連線的情況下為單一機器人允許訪客，請在 `routes/bot.php` 中呼叫 `allowGuests`。它的優先順序高於連線的 `guests` 選項：

```php
use App\Ai\Agents\SalesAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('sales', SalesAgent::class)
    ->connection('web')
    ->allowGuests();
```

即使連線允許訪客，傳入 `false` 仍可封鎖特定機器人的訪客：

```php
use App\Ai\Agents\BillingAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('billing', BillingAgent::class)
    ->connection('web')
    ->allowGuests(false);
```

由於每個 web 連線會註冊各自的路由與選項，您也可以定義一個限制更嚴格的專用 `guest` 連線（例如並行輪次較少），而讓已登入的使用者留在 `web`：

```php
'guest' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guests' => true,
    'concurrent_turns' => 1,
],
```

在 `routes/bot.php` 中將您的機器人註冊到這兩個連線，並在公開頁面上將 `connection: 'guest'` 傳給 `Converse::chat`：

```php
Converse::agent('sales', SalesAgent::class)
    ->connection('web', 'guest');
```

```php
'chat' => Converse::chat('sales', connection: 'guest'),
```

<a name="building-your-own-chat"></a>
### 建立您自己的聊天介面

`Chat` 元件是渲染網頁聊天的建議方式。在底層，它包裝了 React 中的 `useChat` hook 與 Vue 中的 composable，它們在不渲染標記的情況下公開相同的聊天狀態與動作。當您想要完全控制元件結構，自行串接 composer 與[訊息紀錄捲動](#scrolling-the-transcript)時，請直接呼叫 `useChat`：

```tsx tab=React
import { useChat, type ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const { messages, send, status } = useChat(chat);

    // ...
}
```

```vue tab=Vue
<script setup lang="ts">
import { useChat, type ChatPayload } from "@laravel/converse-vue";

const props = defineProps<{ chat: ChatPayload }>();

const { messages, send, status } = useChat(() => props.chat);
</script>
```

在 Vue 中，請將聊天酬載作為 getter 傳入，讓部分 Inertia 重新載入與較舊的訊息分頁能反應式地更新訊息紀錄。若要探索 `useChat` 接受的所有選項，請查看 [React 套件 README](https://github.com/laravel/converse/tree/1.x/packages/react#readme) 或 [Vue 套件 README](https://github.com/laravel/converse/tree/1.x/packages/vue#readme)。

<a name="custom-drivers"></a>
## 自訂驅動程式

若要整合其他聊天平台，請在 `AppServiceProvider` 的 `boot` 方法中以 `Converse::extend` 註冊自訂驅動程式：

```php
use App\Bots\Drivers\DiscordDriver;
use Laravel\Converse\Facades\Converse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Converse::extend('discord', fn ($app, array $config) => new DiscordDriver($config));
}
```

接著，在 `config/converse.php` 中設定使用該驅動程式的連線：

```php
'connections' => [
    'discord' => [
        'driver' => 'discord',
        'bot_token' => env('DISCORD_BOT_TOKEN'),
    ],
],
```

請繼承 `Laravel\Converse\Drivers\Driver`，並實作 `events`（將傳入的 Webhook 酬載轉為機器人事件）與 `sendMessage`。若要接收 Webhook，還需實作 `ReceivesWebhooks`，並在 `verify` 中驗證請求的真實性：

```php
<?php

namespace App\Bots\Drivers;

use Illuminate\Http\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Contracts\Drivers\ReceivesWebhooks;
use Laravel\Converse\Drivers\Driver;
use Laravel\Converse\Markdown;
use Laravel\Converse\SentMessage;
use Laravel\Converse\Thread;

class DiscordDriver extends Driver implements ReceivesWebhooks
{
    /**
     * Determine if the incoming webhook is authentic.
     */
    public function verify(Request $request): bool
    {
        // ...
    }

    /**
     * Convert the webhook payload into bot events.
     */
    public function events(array $payload): iterable
    {
        // ...
    }

    /**
     * Send a message to the given thread.
     */
    public function sendMessage(Thread $thread, Card|Markdown|string $content): SentMessage
    {
        // ...
    }
}
```

驅動程式的連線設定可在 `$this->config` 上取得。

在 `events` 中，為每則傳入的訊息產生一個機器人事件。使用 `withId` 附加平台上的訊息 ID、使用 `withEventId` 附加事件 ID，讓 Converse 可以去除重複的 Webhook；並為機器人自己傳送的訊息在 `User` 上傳入 `isSelf: true`，讓 Converse 忽略它們：

```php
use DateTimeImmutable;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

/**
 * Convert the webhook payload into bot events.
 */
public function events(array $payload): iterable
{
    $author = $payload['author'];

    yield Message::make(
        new Thread($this->connection(), $payload['channel_id']),
        $payload['content'],
        new User($author['id'], name: $author['username'], isSelf: $author['id'] === $this->config['bot_id']),
        new DateTimeImmutable($payload['timestamp']),
    )->withId($payload['id'])->withEventId($payload['event_id']);
}
```

請為您的平台支援的每項功能，實作 `Laravel\Converse\Contracts\Drivers` 中對應的介面。每個介面會啟用其對應的[功能](#capabilities)，例如 `SupportsEditMessages` 會啟用 `Capability::EditMessage`。另有兩個介面可自訂 Webhook 與代理行為：

<div class="content-list" markdown="1">

- `SupportsCreateInlineResponses`：從 `createInlineResponse` 為需要立即 HTTP 回應的 Webhook（例如平台驗證挑戰）傳回回應。
- `SuppliesAgentHistory`：告知 Converse 代理已從其他來源（例如已儲存的對話）取得訊息歷史記錄，因此 Converse 不會註冊 `ListMessages` 工具。

</div>

您也可以實作 `ProvidesSetup`，讓 `php artisan converse:setup` 能以互動方式設定您的平台。其 `setup` 方法會收到 `Laravel\Converse\Setup` 輔助函式，並可使用 [Laravel Prompts](/docs/{{version}}/prompts) 來收集認證資料：

```php
use Laravel\Converse\Setup;

use function Laravel\Prompts\password;

/**
 * Connect the platform to the bot.
 */
public function setup(Setup $setup): void
{
    $token = password('Bot token', required: true);

    $setup->writeEnvironment([
        'bot_token' => $token,
        'webhook_secret' => $setup->webhookSecret(),
    ]);

    // Register $setup->webhookUrl() with the platform using $token...
}
```

`$setup->webhookUrl()` 會提示您輸入應用程式的公開 URL，並傳回機器人的 Webhook URL。`$setup->webhookSecret()` 會傳回已設定的密鑰，或產生新的隨機密鑰。`$setup->writeEnvironment()` 會以連線與鍵名（例如 `DISCORD_BOT_TOKEN`）將每個變更的值寫入 `.env`，並更新執行時期的設定陣列，不過目前的驅動程式執行個體會保留其原始的 `$this->config`。

<a name="pruning-threads"></a>
## 修剪討論串

Converse 會將討論串與網頁聊天事件保留 `CONVERSE_STORAGE_RETENTION` 天，預設為 60 天。任何沒有作用中訂閱且在該天數內沒有活動的討論串，都會連同其訊息與儲存的附件一起被視為可修剪。Converse 不會修剪由 AI SDK 儲存的個別對話。

`Thread` 與 `ThreadEvent` 都是[可修剪的 Eloquent 模型](/docs/{{version}}/eloquent#pruning-models)。由於 `model:prune` 只會探索 `app/Models` 下的模型，請在 `routes/console.php` 中排程修剪時明確傳入 Converse 的模型。如果您的應用程式不使用[網頁聊天](#web-chat)，請只傳入 `Thread::class`：

```php
use Illuminate\Support\Facades\Schedule;
use Laravel\Converse\Models\Thread;
use Laravel\Converse\Models\ThreadEvent;

Schedule::command('model:prune', [
    '--model' => [ThreadEvent::class, Thread::class],
])->daily();
```

<a name="testing"></a>
## 測試

在您的測試套件中，您不會希望機器人呼叫真實的 Slack 或 Telegram API。呼叫 `Converse::fake()` 可將傳出的訊息捕獲在記憶體中、使用 `Converse::incoming()` 派送傳入的事件，並對 fake 進行斷言。

由於 Converse 會將傳入的訊息保存到您的資料庫，並在您的佇列上執行輪次，請在測試中使用 `RefreshDatabase` 與 `sync` 佇列驅動程式：

```php tab=Pest
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

test('the bot replies to a mention', function () {
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
});
```

```php tab=PHPUnit
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

public function test_the_bot_replies_to_a_mention(): void
{
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
}
```

機器人必須已經註冊在該事件的連線上。字串斷言會比對任何包含指定文字的已記錄訊息，卡片會比對其備援文字，附件會比對其說明文字，若沒有說明文字則比對檔名，而暫時性訊息會被記錄為已傳送的訊息。fake 提供下列斷言：

```php
use Laravel\Converse\Enums\Emoji;

// Assert a message was sent...
$fake->assertSent('Hello, Jane!');
$fake->assertSentCount(1);
$fake->assertNothingSent();

// Assert a message was edited or deleted...
$fake->assertEdited('approved');
$fake->assertDeleted();

// Assert a reaction was added or removed...
$fake->assertReactionAdded(Emoji::Eyes);
$fake->assertReactionRemoved(Emoji::Eyes);

// Assert an attachment or a direct message was sent...
$fake->assertAttachmentSent();
$fake->assertDirectMessageSent('slack', 'U0000001');

// Assert a typing indicator status was shown...
$fake->assertStatus('Searching the docs...');

// Assert a tool approval was requested or resolved...
$fake->assertApprovalRequested();
$fake->assertApprovalRequested('SendMessage');
$fake->assertApprovalResolved(approved: true);
```

大多數斷言也都有對應的否定版本，包括 `assertNotSent`、`assertNotEdited`、`assertNotDeleted`、`assertReactionNotAdded`、`assertAttachmentNotSent` 與 `assertNoApprovalRequested`。

若要進行更精細的斷言，請將閉包傳給 `assertSent`、`assertNotSent`、`assertEdited`、`assertNotEdited`、`assertAttachmentSent`、`assertAttachmentNotSent` 或 `assertDirectMessageSent`。該閉包會收到訊息內容（可能是字串、`Markdown` 或 `Card`），以及目標 `Thread`：

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Thread;

$fake->assertSent(function (mixed $content, Thread $thread) {
    return $content instanceof Card && $thread->channel()->id() === 'C0123456789';
});
```

若要在不呼叫您的 AI 服務提供者的情況下測試代理機器人，請在傳送事件之前[模擬代理](/docs/{{version}}/ai-sdk#testing-agents)：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

SupportAgent::fake(['Hello, Jane!']);

$fake = Converse::fake();

Converse::incoming('support', Message::make(
    new Thread('slack', 'C0123456789'),
    'Hello @support',
    new User('U0000001', name: 'Jane'),
    now()->toDateTimeImmutable(),
)->withMention());

$fake->assertSent('Hello, Jane!');
```

若要測試按鈕點擊，請將 `Action` 事件傳給處理常式實作 `HandlesActions` 的機器人，例如[結合代理與處理常式範例](#combining-agents-and-handlers)中的 `SupportBot`：

```php
use Laravel\Converse\BotEvents\Action;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

Converse::incoming('support', new Action(
    new Thread('slack', 'C0123456789'),
    'approve-refund',
    new User('U0000001', name: 'Jane'),
    value: '1042',
    messageId: '1712345678.000100',
));

$fake->assertEdited('approved');
```

當代理的工具查詢使用者或下載附件時，請使用 `withUsers` 與 `withAttachmentContents` 為 fake 預先提供資料。`withUsers` 與 `withChannels` 也會提供由[排程輪次](#scheduled-turns)解析的 `@user` 與 `#channel` 目的地：

```php
use Laravel\Converse\Channel;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\User;

$fake = Converse::fake()
    ->withUsers(new User('U0000001', name: 'Jane', username: 'jane'))
    ->withChannels(new Channel('C0123456789', '#support'))
    ->withAttachmentContents('F0000001', 'Invoice contents');
```

<a name="testing-web-chats"></a>
### 測試網頁聊天

由於[網頁聊天](#web-chat)會透過 HTTP 接收訊息，請以已通過身分驗證的使用者身分對機器人的 `web` 路由發送 POST 請求來測試，並從 `Converse::chat` 讀取產生的訊息：

```php tab=Pest
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

test('the assistant answers in the web chat', function () {
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    expect($messages->firstWhere('role', 'assistant')['content'])->toBe('Hello, Jane!');
});
```

```php tab=PHPUnit
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

public function test_the_assistant_answers_in_the_web_chat(): void
{
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    $this->assertSame('Hello, Jane!', $messages->firstWhere('role', 'assistant')['content']);
}
```

使用 `sync` 佇列驅動程式時，該輪次會在 HTTP 請求傳回之前結束。
