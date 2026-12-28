# Laravel Horizon

- [簡介](#introduction)
- [安裝](#installation)
    - [設定](#configuration)
    - [儀表板授權](#dashboard-authorization)
    - [任務最大嘗試次數](#max-job-attempts)
    - [任務逾時](#job-timeout)
    - [任務退避](#job-backoff)
    - [其他工作者選項](#other-worker-options)
    - [靜音任務](#silenced-jobs)
- [平衡策略](#balancing-strategies)
    - [自動平衡](#auto-balancing)
    - [簡單平衡](#simple-balancing)
    - [不進行平衡](#no-balancing)
- [升級 Horizon](#upgrading-horizon)
- [執行 Horizon](#running-horizon)
    - [部署 Horizon](#deploying-horizon)
- [標籤](#tags)
- [通知](#notifications)
- [指標](#metrics)
- [刪除失敗的任務](#deleting-failed-jobs)
- [從佇列清除任務](#clearing-jobs-from-queues)

<a name="introduction"></a>
## 簡介

> [!NOTE]
> 在深入瞭解 Laravel Horizon 之前，您應該先熟悉 Laravel 的基礎[佇列服務](/docs/{{version}}/queues)。Horizon 為 Laravel 的佇列增添了額外的功能，如果您尚未熟悉 Laravel 提供的基本佇列功能，這些功能可能會讓您感到困惑。

[Laravel Horizon](https://github.com/laravel/horizon) 為您由 Laravel 驅動的 [Redis 佇列](/docs/{{version}}/queues) 提供美觀的儀表板與程式碼驅動的設定。Horizon 讓您可以輕鬆監控佇列系統的關鍵指標，例如任務輸送量、執行時間與任務失敗。

使用 Horizon 時，您所有的佇列工作者設定都儲存在單一且簡單的設定檔中。透過將應用程式的工作者設定定義在受版本控制的檔案中，您可以在部署應用程式時輕鬆擴充或修改應用程式的佇列工作者。

<img src="https://laravel.com/img/docs/horizon-example.png">

<a name="installation"></a>
## 安裝

> [!WARNING]
> Laravel Horizon 要求您使用 [Redis](https://redis.io) 來驅動您的佇列。因此，您應該確保應用程式 `config/queue.php` 設定檔中的佇列連線已設為 `redis`。Horizon 目前與 Redis Cluster 不相容。

您可以使用 Composer 套件管理器將 Horizon 安裝到您的專案中：

```shell
composer require laravel/horizon
```

安裝 Horizon 之後，請使用 `horizon:install` Artisan 指令發布其資源：

```shell
php artisan horizon:install
```

<a name="configuration"></a>
### 設定

發布 Horizon 的資源之後，其主要設定檔會位於 `config/horizon.php`。這個設定檔可讓您為應用程式設定佇列工作者選項。每個設定選項都包含其用途的說明，因此請務必徹底瀏覽這個檔案。

> [!WARNING]
> Horizon 在內部使用名為 `horizon` 的 Redis 連線。這個 Redis 連線名稱是保留的，不應在 `database.php` 設定檔中指派給其他 Redis 連線，也不應作為 `horizon.php` 設定檔中 `use` 選項的值。

<a name="content-security-policy-csp-nonce"></a>
#### 內容安全政策（CSP）Nonce

如果您想要將 [nonce 屬性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) 用於 Horizon 視圖中所使用的 script 與 style 標籤，作為您的[內容安全政策](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)的一部分，您可以使用 `Horizon::cspNonce` 方法來指定要使用的 nonce。這個方法通常應該在中介層內叫用，以便為每個請求指派新的 nonce：

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Horizon\Horizon;
use Symfony\Component\HttpFoundation\Response;

public function handle(Request $request, Closure $next): Response
{
    Horizon::cspNonce('csp-nonce');

    return $next($request);
}
```

您可以將這個中介層加入到應用程式 `config/horizon.php` 設定檔中的 `middleware` 選項：

```php
'middleware' => [
    'web',
    App\Http\Middleware\AddHorizonCspNonce::class,
],
```

<a name="environments"></a>
#### 環境

安裝之後，您應該先熟悉的主要 Horizon 設定選項是 `environments` 設定選項。這個設定選項是您的應用程式執行所在環境的陣列，並定義每個環境的工作者處理程序選項。依預設，這個項目包含 `production` 與 `local` 環境。不過，您可以依需要自由新增更多環境：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            'maxProcesses' => 10,
            'balanceMaxShift' => 1,
            'balanceCooldown' => 3,
        ],
    ],

    'local' => [
        'supervisor-1' => [
            'maxProcesses' => 3,
        ],
    ],
],
```

您也可以定義萬用字元環境（`*`），在找不到其他相符的環境時就會使用它：

```php
'environments' => [
    // ...

    '*' => [
        'supervisor-1' => [
            'maxProcesses' => 3,
        ],
    ],
],
```

當您啟動 Horizon 時，它會針對您的應用程式執行所在的環境，使用該環境的工作者處理程序設定選項。通常，環境是由 `APP_ENV` [環境變數](/docs/{{version}}/configuration#determining-the-current-environment) 的值決定。例如，預設的 `local` Horizon 環境設定為啟動三個工作者處理程序，並自動平衡指派給每個佇列的工作者處理程序數量。預設的 `production` 環境設定為最多啟動 10 個工作者處理程序，並自動平衡指派給每個佇列的工作者處理程序數量。

> [!WARNING]
> 您應該確保 `horizon` 設定檔中的 `environments` 部分，為您計劃執行 Horizon 的每個[環境](/docs/{{version}}/configuration#environment-configuration) 都包含一個項目。

<a name="supervisors"></a>
#### Supervisor

如您在 Horizon 預設設定檔中所見，每個環境可以包含一個或多個「Supervisor」。依預設，設定檔將這個 Supervisor 定義為 `supervisor-1`；不過，您可以自由地將 Supervisor 命名為任何名稱。每個 Supervisor 本質上負責「監督」一組工作者處理程序，並負責平衡各佇列之間的工作者處理程序。

如果您想要定義應該在特定環境中執行的新工作者處理程序群組，您可以為該環境新增額外的 Supervisor。如果您想為應用程式所使用的特定佇列定義不同的平衡策略或工作者處理程序數量，您可能會選擇這麼做。

<a name="maintenance-mode"></a>
#### 維護模式

當您的應用程式處於[維護模式](/docs/{{version}}/configuration#maintenance-mode)時，除非 Horizon 設定檔中的 Supervisor 的 `force` 選項定義為 `true`，否則 Horizon 不會處理已排入佇列的任務：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'force' => true,
        ],
    ],
],
```

<a name="default-values"></a>
#### 預設值

在 Horizon 的預設設定檔中，您會注意到一個 `defaults` 設定選項。這個設定選項會指定應用程式 [Supervisor](#supervisors) 的預設值。Supervisor 的預設設定值會合併到每個環境的 Supervisor 設定中，讓您在定義 Supervisor 時避免不必要的重複。

<a name="dashboard-authorization"></a>
### 儀表板授權

Horizon 儀表板可以透過 `/horizon` 路由存取。依預設，您只能在 `local` 環境中存取這個儀表板。不過，在您的 `app/Providers/HorizonServiceProvider.php` 檔案中，有一個[授權閘道](/docs/{{version}}/authorization#gates)的定義。這個授權閘道控制 **非 local** 環境中對 Horizon 的存取。您可以依需要自由修改這個閘道，以限制對 Horizon 安裝的存取：

```php
/**
 * Register the Horizon gate.
 *
 * This gate determines who can access Horizon in non-local environments.
 */
protected function gate(): void
{
    Gate::define('viewHorizon', function (User $user) {
        return in_array($user->email, [
            'taylor@laravel.com',
        ]);
    });
}
```

<a name="alternative-authentication-strategies"></a>
#### 替代身分驗證策略

請記住，Laravel 會自動將已驗證的使用者注入到閘道閉包中。如果您的應用程式透過其他方式（例如 IP 限制）提供 Horizon 的安全性，那麼您的 Horizon 使用者可能不需要「登入」。因此，您需要將上述的 `function (User $user)` 閉包簽章變更為 `function (User $user = null)`，以強制 Laravel 不要求身分驗證。

<a name="max-job-attempts"></a>
### 任務最大嘗試次數

> [!NOTE]
> 在調整這些選項之前，請確保您熟悉 Laravel 預設的[佇列服務](/docs/{{version}}/queues#max-job-attempts-and-timeout) 以及「嘗試」的概念。

您可以在 Supervisor 的設定中定義任務可消耗的最大嘗試次數：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'tries' => 10,
        ],
    ],
],
```

> [!NOTE]
> 這個選項類似於使用 Artisan 指令處理佇列時的 `--tries` 選項。

當使用 `WithoutOverlapping` 或 `RateLimited` 等中介層時，調整 `tries` 選項至關重要，因為它們會消耗嘗試次數。若要處理這種情況，請在 Supervisor 層級調整 `tries` 設定值，或在任務類別上定義 `$tries` 屬性。

如果您沒有設定 `tries` 選項，Horizon 預設為單次嘗試，除非任務類別定義了 `$tries`，而它的優先順序高於 Horizon 設定。

將 `tries` 或 `$tries` 設為 0 可允許無限次嘗試，這在嘗試次數不確定時非常理想。為了避免無止盡的失敗，您可以透過在任務類別上設定 `$maxExceptions` 屬性，來限制允許的例外數量。

<a name="job-timeout"></a>
### 任務逾時

同樣地，您可以在 Supervisor 層級設定 `timeout` 值，指定工作者處理程序在強制終止前可以執行任務的秒數。一旦終止，任務會根據您的佇列設定被重試或標記為失敗：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'timeout' => 60,
        ],
    ],
],
```

> [!WARNING]
> 使用 `auto` 平衡策略時，Horizon 會在縮減規模期間將進行中的工作者視為「懸置」，並在 Horizon 逾時之後強制終止它們。請務必確保 Horizon 逾時大於任何任務層級的逾時，否則任務可能會在執行中途被終止。此外，`timeout` 值應該始終比 `config/queue.php` 設定檔中定義的 `retry_after` 值至少短幾秒鐘。否則，您的任務可能會被處理兩次。

<a name="job-backoff"></a>
### 任務退避

您可以在 Supervisor 層級定義 `backoff` 值，指定 Horizon 在重試遇到未處理例外的任務之前應該等待多久：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'backoff' => 10,
        ],
    ],
],
```

您也可以透過為 `backoff` 值使用陣列來設定「指數」退避。在這個範例中，第一次重試的延遲為 1 秒，第二次重試為 5 秒，第三次重試為 10 秒，如果還有更多剩餘嘗試，之後每次重試皆為 10 秒：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'backoff' => [1, 5, 10],
        ],
    ],
],
```

<a name="other-worker-options"></a>
### 其他工作者選項

除了 `tries`、`timeout` 與 `backoff` 之外，每個 Supervisor 還接受其他幾個選項，用來控制其工作者處理程序的行為以及何時自動重新啟動。對於長時間執行的處理程序，定期重新啟動工作者是良好的做法，因為它有助於防範記憶體洩漏：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'memory' => 128,
            'maxJobs' => 1000,
            'maxTime' => 3600,
            'sleep' => 3,
            'rest' => 0,
            'nice' => 0,
        ],
    ],
],
```

<div class="content-list" markdown="1">

- `memory` 定義單一工作者處理程序在重新啟動之前可消耗的最大記憶體量（以 MB 為單位）。依預設，這個值為 `128`。
- `maxJobs` 定義工作者在重新啟動之前應處理的任務數量。值為 `0` 表示不應根據已處理的任務數量重新啟動工作者。依預設，這個值為 `0`。
- `maxTime` 定義工作者在重新啟動之前應執行的秒數。值為 `0` 表示不應根據時間重新啟動工作者。依預設，這個值為 `0`。
- `sleep` 定義當沒有可用的任務時，工作者在再次輪詢佇列以取得新任務之前應等待的秒數。依預設，這個值為 `3`。
- `rest` 定義處理每個任務之間暫停的秒數。依預設，這個值為 `0`。
- `nice` 定義工作者處理程序的「niceness」（排程優先順序）。較高的值會給予處理程序較低的優先順序。依預設，這個值為 `0`。

</div>

<a name="silenced-jobs"></a>
### 靜音任務

有時候，您可能不想檢視應用程式或第三方套件派送的某些任務。您可以將這些任務靜音，而不是讓它們在您的「已完成任務」清單中佔用空間。若要開始使用，請將任務的類別名稱加入到應用程式 `horizon` 設定檔中的 `silenced` 設定選項：

```php
'silenced' => [
    App\Jobs\ProcessPodcast::class,
],
```

除了靜音個別任務類別之外，Horizon 也支援根據[標籤](#tags)來靜音任務。如果您想要隱藏共用相同標籤的多個任務，這會很有用：

```php
'silenced_tags' => [
    'notifications'
],
```

或者，您想要靜音的任務可以實作 `Laravel\Horizon\Contracts\Silenced` 介面。如果任務實作了這個介面，即使它不在 `silenced` 設定陣列中，也會自動被靜音：

```php
use Laravel\Horizon\Contracts\Silenced;

class ProcessPodcast implements ShouldQueue, Silenced
{
    use Queueable;

    // ...
}
```

<a name="balancing-strategies"></a>
## 平衡策略

每個 Supervisor 可以處理一個或多個佇列，但與 Laravel 預設的佇列系統不同，Horizon 讓您可以從三種工作者平衡策略中選擇：`auto`、`simple` 與 `false`。

<a name="auto-balancing"></a>
### 自動平衡

`auto` 策略是預設策略，會根據佇列目前的工作負載來調整每個佇列的工作者處理程序數量。例如，如果您的 `notifications` 佇列有 1,000 個待處理任務，而您的 `default` 佇列是空的，Horizon 就會為 `notifications` 佇列配置更多工作者，直到該佇列清空為止。

使用 `auto` 策略時，您也可以設定 `minProcesses` 與 `maxProcesses` 設定選項：

<div class="content-list" markdown="1">

- `minProcesses` 定義每個佇列的工作者處理程序最小數量。這個值必須大於或等於 1。
- `maxProcesses` 定義 Horizon 在所有佇列之間可擴充到的工作者處理程序總數上限。這個值通常應該大於佇列數量乘以 `minProcesses` 值。若要防止 Supervisor 產生任何處理程序，您可以將這個值設為 0。

</div>

例如，您可以設定 Horizon 讓每個佇列至少維持一個處理程序，並擴充到總共 10 個工作者處理程序：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            'connection' => 'redis',
            'queue' => ['default', 'notifications'],
            'balance' => 'auto',
            'autoScalingStrategy' => 'time',
            'minProcesses' => 1,
            'maxProcesses' => 10,
            'balanceMaxShift' => 1,
            'balanceCooldown' => 3,
        ],
    ],
],
```

`autoScalingStrategy` 設定選項決定 Horizon 如何將更多工作者處理程序指派給佇列。您可以從三種策略中選擇：

<div class="content-list" markdown="1">

- `time` 策略會根據清空佇列所需的估計總時間來指派工作者。
- `size` 策略會根據佇列上的任務總數來指派工作者。
- `log` 策略會根據佇列上任務數量的對數來指派工作者。這可以防止明顯較大的佇列獲得不成比例的過多工作者。

</div>

`balanceMaxShift` 與 `balanceCooldown` 設定值決定 Horizon 擴充以滿足工作者需求的快慢。在上述範例中，每三秒最多會建立或銷毀一個新處理程序。您可以根據應用程式的需求自由調整這些值。

<a name="auto-queue-priorities"></a>
#### 佇列優先順序與自動平衡

使用 `auto` 平衡策略時，Horizon 不會強制執行佇列之間的嚴格優先順序。Supervisor 設定中佇列的順序不會影響工作者處理程序的指派方式。相反地，Horizon 依賴所選的 `autoScalingStrategy`，根據佇列負載動態配置工作者處理程序。

例如，在下列設定中，high 佇列雖然在清單中排在第一位，但並不會優先於 default 佇列：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['high', 'default'],
            'minProcesses' => 1,
            'maxProcesses' => 10,
        ],
    ],
],
```

如果您需要在佇列之間強制執行相對的優先順序，您可以定義多個 Supervisor 並明確配置處理資源：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default'],
            'minProcesses' => 1,
            'maxProcesses' => 10,
        ],
        'supervisor-2' => [
            // ...
            'queue' => ['images'],
            'minProcesses' => 1,
            'maxProcesses' => 1,
        ],
    ],
],
```

在這個範例中，預設的 `queue` 可以擴充到 10 個處理程序，而 `images` 佇列則限制為一個處理程序。這個設定可確保您的佇列可以獨立擴充。

> [!NOTE]
> 派送耗用大量資源的任務時，有時最好將它們指派到專用的佇列，並限制 `maxProcesses` 值。否則，這些任務可能會消耗過多 CPU 資源並使系統超載。

<a name="simple-balancing"></a>
### 簡單平衡

`simple` 策略會將工作者處理程序平均分配到指定的佇列。使用這個策略時，Horizon 不會自動擴充工作者處理程序的數量。而是使用固定數量的處理程序：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default', 'notifications'],
            'balance' => 'simple',
            'processes' => 10,
        ],
    ],
],
```

在上述範例中，Horizon 會指派 5 個處理程序給每個佇列，將總數 10 平均分配。

如果您想要個別控制指派給每個佇列的工作者處理程序數量，您可以定義多個 Supervisor：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default'],
            'balance' => 'simple',
            'processes' => 10,
        ],
        'supervisor-notifications' => [
            // ...
            'queue' => ['notifications'],
            'balance' => 'simple',
            'processes' => 2,
        ],
    ],
],
```

使用這個設定，Horizon 會指派 10 個處理程序給 `default` 佇列，並指派 2 個處理程序給 `notifications` 佇列。

<a name="no-balancing"></a>
### 不進行平衡

當 `balance` 選項設為 `false` 時，Horizon 會嚴格按照佇列列出的順序來處理佇列，類似於 Laravel 預設的佇列系統。不過，如果任務開始累積，它仍然會擴充工作者處理程序的數量：

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default', 'notifications'],
            'balance' => false,
            'minProcesses' => 1,
            'maxProcesses' => 10,
        ],
    ],
],
```

在上述範例中，`default` 佇列中的任務一律優先於 `notifications` 佇列中的任務。例如，如果 `default` 中有 1,000 個任務，而 `notifications` 中只有 10 個，Horizon 會先完整處理所有 `default` 任務，再處理任何 `notifications` 任務。

您可以使用 `minProcesses` 與 `maxProcesses` 選項來控制 Horizon 擴充工作者處理程序的能力：

<div class="content-list" markdown="1">

- `minProcesses` 定義工作者處理程序的總數下限。這個值必須大於或等於 1。
- `maxProcesses` 定義 Horizon 可擴充到的工作者處理程序總數上限。

</div>

<a name="upgrading-horizon"></a>
## 升級 Horizon

當升級到 Horizon 的新主要版本時，請務必仔細檢閱[升級指南](https://github.com/laravel/horizon/blob/master/UPGRADE.md)。

<a name="running-horizon"></a>
## 執行 Horizon

一旦您在應用程式的 `config/horizon.php` 設定檔中設定好 Supervisor 與工作者，您就可以使用 `horizon` Artisan 指令啟動 Horizon。這個單一指令會為目前的環境啟動所有已設定的工作者處理程序：

```shell
php artisan horizon
```

您可以使用 `horizon:pause` 與 `horizon:continue` Artisan 指令暫停 Horizon 處理程序，並指示它繼續處理任務：

```shell
php artisan horizon:pause

php artisan horizon:continue
```

您也可以使用 `horizon:pause-supervisor` 與 `horizon:continue-supervisor` Artisan 指令暫停與繼續特定的 Horizon [Supervisor](#supervisors)：

```shell
php artisan horizon:pause-supervisor supervisor-1

php artisan horizon:continue-supervisor supervisor-1
```

您可以使用 `horizon:status` Artisan 指令檢查 Horizon 處理程序的目前狀態：

```shell
php artisan horizon:status
```

您可以使用 `horizon:supervisor-status` Artisan 指令檢查特定 Horizon [Supervisor](#supervisors) 的目前狀態：

```shell
php artisan horizon:supervisor-status supervisor-1
```

您可以使用 `horizon:terminate` Artisan 指令優雅地終止 Horizon 處理程序。目前正在處理的任何任務都將完成，然後 Horizon 就會停止執行：

```shell
php artisan horizon:terminate
```

<a name="automatically-restarting-horizon"></a>
#### 自動重新啟動 Horizon

在本機開發期間，您可以執行 `horizon:listen` 指令。使用 `horizon:listen` 指令時，當您想要重新載入更新後的程式碼時，就不必手動重新啟動 Horizon。在使用此功能之前，您應該確保本機開發環境中已安裝 [Node](https://nodejs.org)。此外，您應該在專案中安裝 [Chokidar](https://github.com/paulmillr/chokidar) 檔案監視程式庫：

```shell
npm install --save-dev chokidar
```

安裝 Chokidar 之後，您可以使用 `horizon:listen` 指令啟動 Horizon：

```shell
php artisan horizon:listen
```

在 Docker 或 Vagrant 中執行時，您應該使用 `--poll` 選項：

```shell
php artisan horizon:listen --poll
```

您可以使用應用程式 `config/horizon.php` 設定檔中的 `watch` 設定選項來設定應該監視的目錄與檔案：

```php
'watch' => [
    'app',
    'bootstrap',
    'config',
    'database',
    'public/**/*.php',
    'resources/**/*.php',
    'routes',
    'composer.lock',
    '.env',
],
```

<a name="deploying-horizon"></a>
### 部署 Horizon

當您準備好將 Horizon 部署到應用程式的實際伺服器時，您應該設定一個處理程序監視器，監控 `php artisan horizon` 指令，並在它意外結束時重新啟動它。別擔心，我們會在下方討論如何安裝處理程序監視器。

在應用程式的部署過程中，您應該指示 Horizon 處理程序終止，以便它會由您的處理程序監視器重新啟動並接收您的程式碼變更：

```shell
php artisan horizon:terminate
```

<a name="installing-supervisor"></a>
#### 安裝 Supervisor

Supervisor 是 Linux 作業系統的處理程序監視器，如果您的 `horizon` 處理程序停止執行，它會自動重新啟動該處理程序。若要在 Ubuntu 上安裝 Supervisor，您可以使用下列指令。如果您不是使用 Ubuntu，您很可能可以使用作業系統的套件管理器來安裝 Supervisor：

```shell
sudo apt-get install supervisor
```

> [!NOTE]
> 如果自行設定 Supervisor 讓您覺得負擔沉重，不妨考慮使用 [Laravel Cloud](https://cloud.laravel.com)，它可以為您的 Laravel 應用程式管理背景處理程序。

<a name="supervisor-configuration"></a>
#### Supervisor 設定

Supervisor 設定檔通常儲存在伺服器的 `/etc/supervisor/conf.d` 目錄中。在這個目錄內，您可以建立任意數量的設定檔，指示 supervisor 應該如何監控您的處理程序。例如，讓我們建立一個 `horizon.conf` 檔案來啟動並監控 `horizon` 處理程序：

```ini
[program:horizon]
process_name=%(program_name)s
command=php /home/forge/example.com/artisan horizon
autostart=true
autorestart=true
user=forge
redirect_stderr=true
stdout_logfile=/home/forge/example.com/horizon.log
stopwaitsecs=3600
```

定義 Supervisor 設定時，您應該確保 `stopwaitsecs` 的值大於執行時間最長的任務所消耗的秒數。否則，Supervisor 可能會在任務處理完成之前將其終止。

> [!NOTE]
> 雖然上述範例適用於以 Ubuntu 為基礎的伺服器，但 Supervisor 設定檔的位置與副檔名可能因其他伺服器作業系統而有所不同。請參閱伺服器的說明文件以取得更多資訊。

<a name="starting-supervisor"></a>
#### 啟動 Supervisor

建立設定檔之後，您可以使用下列指令更新 Supervisor 設定並啟動受監控的處理程序：

```shell
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start horizon
```

> [!NOTE]
> 如需執行 Supervisor 的更多資訊，請參閱 [Supervisor 說明文件](http://supervisord.org/index.html)。

<a name="tags"></a>
## 標籤

Horizon 讓您可以為任務指派「標籤」，包括 Mailable、廣播事件、通知與已排入佇列的事件監聽器。事實上，Horizon 會根據附加到任務的 Eloquent 模型，智慧地自動為大多數任務加上標籤。例如，請看下列任務：

```php
<?php

namespace App\Jobs;

use App\Models\Video;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class RenderVideo implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Video $video,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        // ...
    }
}
```

如果這個任務排入佇列時帶著一個 `id` 屬性為 `1` 的 `App\Models\Video` 執行個體，它會自動收到標籤 `App\Models\Video:1`。這是因為 Horizon 會搜尋任務的屬性中是否有任何 Eloquent 模型。如果找到 Eloquent 模型，Horizon 會使用模型的類別名稱與主鍵，智慧地為任務加上標籤：

```php
use App\Jobs\RenderVideo;
use App\Models\Video;

$video = Video::find(1);

RenderVideo::dispatch($video);
```

<a name="manually-tagging-jobs"></a>
#### 手動為任務加上標籤

如果您想要手動為您的其中一個可排入佇列的物件定義標籤，您可以在類別上定義 `tags` 方法：

```php
class RenderVideo implements ShouldQueue
{
    /**
     * Get the tags that should be assigned to the job.
     *
     * @return array<int, string>
     */
    public function tags(): array
    {
        return ['render', 'video:'.$this->video->id];
    }
}
```

<a name="manually-tagging-event-listeners"></a>
#### 手動為事件監聽器加上標籤

當擷取已排入佇列的事件監聽器的標籤時，Horizon 會自動將事件執行個體傳遞給 `tags` 方法，讓您可以將事件資料加入標籤中：

```php
class SendRenderNotifications implements ShouldQueue
{
    /**
     * Get the tags that should be assigned to the listener.
     *
     * @return array<int, string>
     */
    public function tags(VideoRendered $event): array
    {
        return ['video:'.$event->video->id];
    }
}
```

<a name="notifications"></a>
## 通知

> [!NOTE]
> 當設定 Horizon 傳送 Slack 或 SMS 通知時，您應該檢閱[相關通知管道的先決條件](/docs/{{version}}/notifications)。

如果您想要在您的某個佇列有長時間等待時收到通知，您可以使用 `Horizon::routeMailNotificationsTo`、`Horizon::routeSlackNotificationsTo` 與 `Horizon::routeSmsNotificationsTo` 方法。您可以從應用程式 `App\Providers\HorizonServiceProvider` 的 `boot` 方法呼叫這些方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    parent::boot();

    Horizon::routeSmsNotificationsTo('15556667777');
    Horizon::routeMailNotificationsTo('example@example.com');
    Horizon::routeSlackNotificationsTo('slack-webhook-url', '#channel');
}
```

<a name="configuring-notification-wait-time-thresholds"></a>
#### 設定通知等待時間臨界值

您可以在應用程式的 `config/horizon.php` 設定檔中設定多少秒算作「長時間等待」。這個檔案中的 `waits` 設定選項讓您可以控制每個連線／佇列組合的長時間等待臨界值。任何未定義的連線／佇列組合，其長時間等待臨界值預設為 60 秒：

```php
'waits' => [
    'redis:critical' => 30,
    'redis:default' => 60,
    'redis:batch' => 120,
],
```

將佇列的臨界值設為 `0` 會停用該佇列的長時間等待通知。

<a name="metrics"></a>
## 指標

Horizon 包含一個指標儀表板，提供有關任務與佇列等待時間及輸送量的資訊。為了填入這個儀表板，您應該在應用程式的 `routes/console.php` 檔案中設定 Horizon 的 `snapshot` Artisan 指令每五分鐘執行一次：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('horizon:snapshot')->everyFiveMinutes();
```

您可以使用應用程式 `config/horizon.php` 設定檔中的 `metrics.trim_snapshots` 選項，設定 Horizon 為其指標圖表保留多少個快照。由於這個選項限制的是快照數量而非快照的存留時間，因此保留期間取決於 `horizon:snapshot` 指令執行的頻率：

```php
'metrics' => [
    'trim_snapshots' => [
        'job' => 24,
        'queue' => 24,
    ],
],
```

如果您想要刪除所有指標資料，可以叫用 `horizon:clear-metrics` Artisan 指令：

```shell
php artisan horizon:clear-metrics
```

<a name="deleting-failed-jobs"></a>
## 刪除失敗的任務

如果您想要刪除失敗的任務，您可以使用 `horizon:forget` 指令。`horizon:forget` 指令接受失敗任務的 ID 或 UUID 作為其唯一引數：

```shell
php artisan horizon:forget 5
```

如果您想要刪除所有失敗的任務，您可以為 `horizon:forget` 指令提供 `--all` 選項：

```shell
php artisan horizon:forget --all
```

<a name="clearing-jobs-from-queues"></a>
## 從佇列清除任務

如果您想要從應用程式的預設佇列中刪除所有任務，您可以使用 `horizon:clear` Artisan 指令：

```shell
php artisan horizon:clear
```

您可以提供 `queue` 選項來從特定佇列刪除任務：

```shell
php artisan horizon:clear --queue=emails
```
