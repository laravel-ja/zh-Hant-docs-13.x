# 錯誤處理

- [簡介](#introduction)
- [設定](#configuration)
- [處理例外](#handling-exceptions)
    - [回報例外](#reporting-exceptions)
    - [例外日誌層級](#exception-log-levels)
    - [依類型忽略例外](#ignoring-exceptions-by-type)
    - [渲染例外](#rendering-exceptions)
    - [可回報與可渲染的例外](#renderable-exceptions)
- [節流回報的例外](#throttling-reported-exceptions)
- [HTTP 例外](#http-exceptions)
    - [自訂 HTTP 錯誤頁面](#custom-http-error-pages)

<a name="introduction"></a>
## 簡介

當您開始新的 Laravel 專案時，錯誤與例外的處理已經為您設定完成；不過，您隨時可以使用應用程式 `bootstrap/app.php` 中的 `withExceptions` 方法，來管理應用程式回報與渲染例外的方式。

傳遞給 `withExceptions` 閉包的 `$exceptions` 物件是 `Illuminate\Foundation\Configuration\Exceptions` 的執行個體，負責管理您應用程式中的例外處理。我們將在本說明文件中深入探討這個物件。

<a name="configuration"></a>
## 設定

`config/app.php` 設定檔中的 `debug` 選項會決定實際上向使用者顯示多少關於錯誤的資訊。根據預設，此選項會設定為遵循 `APP_DEBUG` 環境變數的值，而該環境變數儲存在您的 `.env` 檔案中。

在本機開發期間，您應該將 `APP_DEBUG` 環境變數設定為 `true`。

> [!WARNING]
> 在您的正式環境中，`APP_DEBUG` 的值應該一律為 `false`。如果在正式環境中將該值設定為 `true`，您將冒著把敏感的設定值暴露給應用程式終端使用者的風險。

<a name="handling-exceptions"></a>
## 處理例外

<a name="reporting-exceptions"></a>
### 回報例外

在 Laravel 中，例外回報用於記錄例外，或將它們傳送到外部服務，例如 [Laravel Nightwatch](https://nightwatch.laravel.com)、[Sentry](https://github.com/getsentry/sentry-laravel) 或 [Flare](https://flareapp.io)。根據預設，例外會依照您的 [日誌](/docs/{{version}}/logging) 設定來記錄。不過，您可以自由選擇以任何方式記錄例外。

如果您需要以不同方式回報不同類型的例外，您可以使用應用程式 `bootstrap/app.php` 中的 `report` 例外方法，註冊一個閉包；當指定類型的例外需要被回報時，就會執行該閉包。Laravel 會藉由檢查閉包的型別提示，來判斷該閉包回報的是哪種類型的例外：

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    });
})
```

當您使用 `report` 方法註冊自訂的例外回報回呼時，Laravel 仍會使用應用程式的預設日誌設定來記錄該例外。如果您希望停止將例外傳播到預設的日誌堆疊，您可以在定義回報回呼時使用 `stop` 方法，或從回呼傳回 `false`：

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    })->stop();

    $exceptions->report(function (InvalidOrderException $e) {
        return false;
    });
})
```

> [!NOTE]
> 若要自訂特定例外的回報方式，您也可以使用[可回報的例外](/docs/{{version}}/errors#renderable-exceptions)。

<a name="global-log-context"></a>
#### 全域日誌情境

如果可用的話，Laravel 會自動將目前使用者的 ID 新增到每則例外的日誌訊息中，作為情境資料。您可以使用應用程式 `bootstrap/app.php` 檔案中的 `context` 例外方法，定義您自己的全域情境資料。這些資訊會包含在您應用程式所撰寫的每則例外日誌訊息中：

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->context(fn () => [
        'foo' => 'bar',
    ]);
})
```

<a name="exception-log-context"></a>
#### 例外日誌情境

雖然為每則日誌訊息新增情境資料可能很有用，但有時候某個例外可能具有獨特的情境，您會希望將其包含在日誌中。藉由在應用程式的其中一個例外上定義 `context` 方法，您可以指定任何與該例外相關、且應新增到該例外日誌項目的資料：

```php
<?php

namespace App\Exceptions;

use Exception;

class InvalidOrderException extends Exception
{
    // ...

    /**
     * Get the exception's context information.
     *
     * @return array<string, mixed>
     */
    public function context(): array
    {
        return ['order_id' => $this->orderId];
    }
}
```

<a name="the-report-helper"></a>
#### `report` 輔助函式

有時候您可能需要回報例外，但仍繼續處理目前的請求。`report` 輔助函式可讓您快速回報例外，而不向使用者渲染錯誤頁面：

```php
public function isValid(string $value): bool
{
    try {
        // Validate the value...
    } catch (Throwable $e) {
        report($e);

        return false;
    }
}
```

<a name="deduplicating-reported-exceptions"></a>
#### 去除重複回報的例外

如果您在整個應用程式中使用 `report` 函式，您偶爾可能會多次回報同一個例外，導致日誌中出現重複的項目。

如果您想確保單一例外執行個體只會被回報一次，您可以在應用程式 `bootstrap/app.php` 檔案中叫用 `dontReportDuplicates` 例外方法：

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportDuplicates();
})
```

現在，當使用相同的例外執行個體呼叫 `report` 輔助函式時，只有第一次呼叫會被回報：

```php
$original = new RuntimeException('Whoops!');

report($original); // reported

try {
    throw $original;
} catch (Throwable $caught) {
    report($caught); // ignored
}

report($original); // ignored
report($caught); // ignored
```

<a name="exception-log-levels"></a>
### 例外日誌層級

當訊息寫入應用程式的 [日誌](/docs/{{version}}/logging) 時，訊息會以指定的[日誌層級](/docs/{{version}}/logging#log-levels)寫入，該層級表示所記錄訊息的嚴重性或重要性。

如上述，即使您使用 `report` 方法註冊自訂的例外回報回呼，Laravel 仍會使用應用程式的預設日誌設定來記錄該例外；不過，由於日誌層級有時會影響訊息記錄到哪些通道，您可能會想設定特定例外記錄時所使用的日誌層級。

為此，您可以使用應用程式 `bootstrap/app.php` 檔案中的 `level` 例外方法。此方法接收例外類型作為第一個引數，並接收日誌層級作為第二個引數：

```php
use PDOException;
use Psr\Log\LogLevel;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->level(PDOException::class, LogLevel::CRITICAL);
})
```

<a name="ignoring-exceptions-by-type"></a>
### 依類型忽略例外

在建立您的應用程式時，會有某些類型的例外是您永遠不想回報的。若要忽略這些例外，您可以使用應用程式 `bootstrap/app.php` 檔案中的 `dontReport` 例外方法。提供給此方法的任何類別都永遠不會被回報；不過，它們仍可能擁有自訂的渲染邏輯：

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReport([
        InvalidOrderException::class,
    ]);
})
```

或者，您也可以直接用 `Illuminate\Contracts\Debug\ShouldntReport` 介面來「標記」例外類別。當例外被標記為此介面時，Laravel 的例外處理常式就永遠不會回報它：

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Contracts\Debug\ShouldntReport;

class PodcastProcessingException extends Exception implements ShouldntReport
{
    //
}
```

如果您需要更進一步控制特定類型的例外何時被忽略，您可以為 `dontReportWhen` 方法提供閉包：

```php
use App\Exceptions\InvalidOrderException;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportWhen(function (Throwable $e) {
        return $e instanceof PodcastProcessingException &&
               $e->reason() === 'Subscription expired';
    });
})
```

在內部，Laravel 已經為您忽略了某些類型的錯誤，例如由 404 HTTP 錯誤、因來源不符而產生的 403 HTTP 回應，或因無效的 CSRF 權杖而產生的 419 HTTP 回應所導致的例外。如果您想指示 Laravel 停止忽略特定類型的例外，您可以使用應用程式 `bootstrap/app.php` 檔案中的 `stopIgnoring` 例外方法：

```php
use Symfony\Component\HttpKernel\Exception\HttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->stopIgnoring(HttpException::class);
})
```

<a name="rendering-exceptions"></a>
### 渲染例外

根據預設，Laravel 例外處理常式會為您將例外轉換成 HTTP 回應。不過，您可以自由為指定類型的例外註冊自訂的渲染閉包。您可以藉由使用應用程式 `bootstrap/app.php` 檔案中的 `render` 例外方法來完成這件事。

傳遞給 `render` 方法的閉包應傳回 `Illuminate\Http\Response` 的執行個體，該執行個體可以透過 `response` 輔助函式產生。Laravel 會藉由檢查閉包的型別提示，來判斷該閉包渲染的是哪種類型的例外：

```php
use App\Exceptions\InvalidOrderException;
use Illuminate\Http\Request;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InvalidOrderException $e, Request $request) {
        return response()->view('errors.invalid-order', status: 500);
    });
})
```

您也可以使用 `render` 方法來覆寫 Laravel 或 Symfony 內建例外（例如 `NotFoundHttpException`）的渲染行為。如果提供給 `render` 方法的閉包沒有傳回值，則會使用 Laravel 預設的例外渲染：

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (NotFoundHttpException $e, Request $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message' => 'Record not found.'
            ], 404);
        }
    });
})
```

<a name="rendering-exceptions-as-json"></a>
#### 將例外渲染為 JSON

在渲染例外時，Laravel 會根據請求的 `Accept` 標頭，自動判斷該例外應渲染為 HTML 還是 JSON 回應。如果您想自訂 Laravel 判斷是否要渲染 HTML 或 JSON 例外回應的方式，您可以使用 `shouldRenderJsonWhen` 方法：

```php
use Illuminate\Http\Request;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->shouldRenderJsonWhen(function (Request $request, Throwable $e) {
        if ($request->is('admin/*')) {
            return true;
        }

        return $request->expectsJson();
    });
})
```

<a name="customizing-the-exception-response"></a>
#### 自訂例外回應

在少數情況下，您可能需要自訂 Laravel 例外處理常式所渲染的整個 HTTP 回應。為此，您可以使用 `respond` 方法註冊一個回應自訂閉包：

```php
use Symfony\Component\HttpFoundation\Response;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->respond(function (Response $response) {
        if ($response->getStatusCode() === 419) {
            return back()->with([
                'message' => 'The page expired, please try again.',
            ]);
        }

        return $response;
    });
})
```

<a name="renderable-exceptions"></a>
### 可回報與可渲染的例外

除了在應用程式的 `bootstrap/app.php` 檔案中定義自訂的回報與渲染行為之外，您也可以直接在應用程式的例外上定義 `report` 與 `render` 方法。當這些方法存在時，框架會自動呼叫它們：

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class InvalidOrderException extends Exception
{
    /**
     * Report the exception.
     */
    public function report(): void
    {
        // ...
    }

    /**
     * Render the exception as an HTTP response.
     */
    public function render(Request $request): Response
    {
        return response(/* ... */);
    }
}
```

如果您的例外繼承自已經可渲染的例外（例如 Laravel 或 Symfony 的內建例外），您可以從該例外的 `render` 方法傳回 `false`，以渲染該例外的預設 HTTP 回應：

```php
/**
 * Render the exception as an HTTP response.
 */
public function render(Request $request): Response|bool
{
    if (/** Determine if the exception needs custom rendering */) {

        return response(/* ... */);
    }

    return false;
}
```

如果您的例外包含自訂的回報邏輯，而該邏輯只在符合特定條件時才需要執行，您可能需要指示 Laravel 有時使用預設的例外處理設定來回報該例外。為此，您可以從該例外的 `report` 方法傳回 `false`：

```php
/**
 * Report the exception.
 */
public function report(): bool
{
    if (/** Determine if the exception needs custom reporting */) {

        // ...

        return true;
    }

    return false;
}
```

> [!NOTE]
> 您可以為 `report` 方法的任何必要相依性加上型別提示，Laravel 的[服務容器](/docs/{{version}}/container)會自動將它們注入到該方法中。

<a name="throttling-reported-exceptions"></a>
### 節流回報的例外

如果您的應用程式回報非常大量的例外，您可能想節流實際上會記錄或傳送到應用程式外部錯誤追蹤服務的例外數量。

若要採用隨機取樣比例來處理例外，您可以使用應用程式 `bootstrap/app.php` 檔案中的 `throttle` 例外方法。`throttle` 方法接收一個應傳回 `Lottery` 執行個體的閉包：

```php
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return Lottery::odds(1, 1000);
    });
})
```

也可以根據例外類型有條件地進行取樣。如果您只想對特定例外類別的執行個體進行取樣，您可以只為該類別傳回 `Lottery` 執行個體：

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof ApiMonitoringException) {
            return Lottery::odds(1, 1000);
        }
    });
})
```

您也可以藉由傳回 `Limit` 執行個體而非 `Lottery`，來對記錄或傳送到外部錯誤追蹤服務的例外進行速率限制。如果您想防範突然爆發的例外淹沒您的日誌，例如當應用程式使用的第三方服務停止運作時，這會很有用：

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300);
        }
    });
})
```

根據預設，限制會使用例外的類別作為速率限制索引鍵。您可以藉由在 `Limit` 上使用 `by` 方法指定自己的索引鍵，來自訂這項設定：

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300)->by($e->getMessage());
        }
    });
})
```

當然，您可以為不同的例外混合傳回 `Lottery` 與 `Limit` 執行個體：

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return match (true) {
            $e instanceof BroadcastException => Limit::perMinute(300),
            $e instanceof ApiMonitoringException => Lottery::odds(1, 1000),
            default => Limit::none(),
        };
    });
})
```

<a name="http-exceptions"></a>
## HTTP 例外

有些例外描述來自伺服器的 HTTP 錯誤碼。例如，這可能是「找不到頁面」錯誤（404）、「未授權錯誤」（401），甚至是開發人員產生的 500 錯誤。為了從應用程式的任何位置產生這樣的回應，您可以使用 `abort` 輔助函式：

```php
abort(404);
```

<a name="custom-http-error-pages"></a>
### 自訂 HTTP 錯誤頁面

Laravel 讓您輕鬆為各種 HTTP 狀態碼顯示自訂的錯誤頁面。例如，若要自訂 404 HTTP 狀態碼的錯誤頁面，請建立 `resources/views/errors/404.blade.php` 視圖範本。應用程式產生的所有 404 錯誤都會渲染此視圖。此目錄中的視圖應以其所對應的 HTTP 狀態碼來命名。由 `abort` 函式引發的 `Symfony\Component\HttpKernel\Exception\HttpException` 執行個體，會以 `$exception` 變數傳遞給視圖：

```blade
<h2>{{ $exception->getMessage() }}</h2>
```

您可以使用 `vendor:publish` Artisan 指令來發佈 Laravel 的預設錯誤頁面範本。範本發佈之後，您便可以隨自己的喜好自訂它們：

```shell
php artisan vendor:publish --tag=laravel-errors
```

<a name="fallback-http-error-pages"></a>
#### 備援 HTTP 錯誤頁面

您也可以為特定系列的 HTTP 狀態碼定義「備援」錯誤頁面。如果沒有與所發生之特定 HTTP 狀態碼相對應的頁面，就會渲染此頁面。為此，請在應用程式的 `resources/views/errors` 目錄中定義 `4xx.blade.php` 範本與 `5xx.blade.php` 範本。

在定義備援錯誤頁面時，備援頁面不會影響 `401`、`402`、`403`、`404`、`419`、`429`、`500` 與 `503` 錯誤回應，因為 Laravel 對這些狀態碼有內部的專用頁面。若要自訂這些狀態碼所渲染的頁面，您應該為每一個狀態碼個別定義自訂的錯誤頁面。
