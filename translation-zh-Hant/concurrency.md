# 並行

- [簡介](#introduction)
- [執行並行任務](#running-concurrent-tasks)
    - [具名結果](#named-results)
    - [任務逾時](#task-timeouts)
- [延後並行任務](#deferring-concurrent-tasks)

<a name="introduction"></a>
## 簡介

有時您可能需要執行數個彼此不相依的緩慢任務。在許多情況下，透過並行執行這些任務，可以達到顯著的效能改善。Laravel 的 `Concurrency` 門面提供了簡單且便利的 API，可用於並行執行閉包。

<a name="how-it-works"></a>
#### 運作方式

Laravel 會先序列化指定的閉包，並將其派送至一個隱藏的 Artisan CLI 指令，藉此達成並行；該指令會反序列化每個閉包，並在其各自的 PHP 處理程序中呼叫它。閉包被呼叫之後，產生的值會被序列化並傳回父處理程序。

`Concurrency` 門面支援三種驅動程式：`process`（預設）、`fork` 與 `sync`。

`fork` 驅動程式相較於預設的 `process` 驅動程式提供更好的效能，但它只能在 PHP 的 CLI 環境中使用，因為 PHP 不支援在 Web 請求期間進行 fork。使用 `fork` 驅動程式之前，您需要安裝 `spatie/fork` 套件：

```shell
composer require spatie/fork
```

`sync` 驅動程式主要在測試期間很有用，當您想要停用所有並行，並簡單地在父處理程序中依序執行指定的閉包時。

<a name="running-concurrent-tasks"></a>
## 執行並行任務

若要執行並行任務，您可以呼叫 `Concurrency` 門面的 `run` 方法。`run` 方法接受一個閉包陣列，這些閉包會在子 PHP 處理程序中同時執行：

```php
use Illuminate\Support\Facades\Concurrency;
use Illuminate\Support\Facades\DB;

[$userCount, $orderCount] = Concurrency::run([
    fn () => DB::table('users')->count(),
    fn () => DB::table('orders')->count(),
]);
```

若要使用特定的驅動程式，您可以使用 `driver` 方法：

```php
$results = Concurrency::driver('fork')->run(...);
```

或者，若要變更預設的並行驅動程式，您應該透過 `config:publish` Artisan 指令發佈 `concurrency` 設定檔，並更新該檔案中的 `default` 選項：

```shell
php artisan config:publish concurrency
```

<a name="named-results"></a>
### 具名結果

如果您想要依名稱而非依位置存取並行任務的結果，您可以提供關聯式陣列形式的閉包。每個結果都會使用與其對應閉包相同的索引鍵傳回：

```php
use Illuminate\Support\Facades\Concurrency;
use Illuminate\Support\Facades\DB;

$results = Concurrency::run([
    'users' => fn () => DB::table('users')->count(),
    'orders' => fn () => DB::table('orders')->count(),
]);

$userCount = $results['users'];
$orderCount = $results['orders'];
```

<a name="task-timeouts"></a>
### 任務逾時

使用 `process` 驅動程式（預設）時，您可以透過為 `run` 方法提供逾時值，指定並行任務在遭到終止之前允許執行的最大秒數：

```php
use Illuminate\Support\Facades\Concurrency;
use Illuminate\Support\Facades\DB;

[$userCount, $orderCount] = Concurrency::run([
    fn () => DB::table('users')->count(),
    fn () => DB::table('orders')->count(),
], timeout: 30);
```

如果您偏好更具表達力的逾時定義，也可以提供 `CarbonInterval` 執行個體：

```php
use Illuminate\Support\Facades\Concurrency;

use function Illuminate\Support\seconds;

Concurrency::run([...], timeout: seconds(30));
```

<a name="deferring-concurrent-tasks"></a>
## 延後並行任務

如果您想要並行執行一組閉包陣列，但對這些閉包傳回的結果不感興趣，您應該考慮使用 `defer` 方法。當呼叫 `defer` 方法時，指定的閉包不會立即執行。取而代之的是，Laravel 會在 HTTP 回應已傳送給使用者之後，並行執行這些閉包：

```php
use App\Services\Metrics;
use Illuminate\Support\Facades\Concurrency;

Concurrency::defer([
    fn () => Metrics::report('users'),
    fn () => Metrics::report('orders'),
]);
```
