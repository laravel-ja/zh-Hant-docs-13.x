# HTTP 用戶端

- [簡介](#introduction)
- [發出請求](#making-requests)
    - [請求資料](#request-data)
    - [標頭](#headers)
    - [身分驗證](#authentication)
    - [逾時](#timeout)
    - [重試](#retries)
    - [錯誤處理](#error-handling)
    - [Guzzle 中介層](#guzzle-middleware)
    - [Guzzle 選項](#guzzle-options)
- [並行請求](#concurrent-requests)
    - [請求集區](#request-pooling)
    - [請求批次處理](#request-batching)
- [巨集](#macros)
- [測試](#testing)
    - [模擬回應](#faking-responses)
    - [檢查請求](#inspecting-requests)
    - [防止未預期的請求](#preventing-stray-requests)
- [事件](#events)

<a name="introduction"></a>
## 簡介

Laravel 圍繞 [Guzzle HTTP 用戶端](http://docs.guzzlephp.org/en/stable/) 提供了具表達力且精簡的 API，讓您能快速發出對外的 HTTP 請求，與其他 Web 應用程式進行通訊。Laravel 對 Guzzle 的包裝器著重於最常見的使用情境，並提供絕佳的開發者體驗。

<a name="making-requests"></a>
## 發出請求

若要發出請求，您可以使用 `Http` 門面所提供的 `head`、`get`、`post`、`put`、`patch` 與 `delete` 方法。首先，讓我們看看如何對另一個 URL 發出基本的 `GET` 請求：

```php
use Illuminate\Support\Facades\Http;

$response = Http::get('http://example.com');
```

`get` 方法會傳回 `Illuminate\Http\Client\Response` 的執行個體，該執行個體提供各種可用於檢查回應的方法：

```php
$response->body() : string;
$response->json($key = null, $default = null, $flags = null) : mixed;
$response->object() : object;
$response->collect($key = null) : Illuminate\Support\Collection;
$response->resource() : resource;
$response->status() : int;
$response->successful() : bool;
$response->redirect(): bool;
$response->failed() : bool;
$response->clientError() : bool;
$response->header($header) : string;
$response->headers() : array;
```

`Illuminate\Http\Client\Response` 物件也實作了 PHP 的 `ArrayAccess` 介面，讓您可以直接在回應上存取 JSON 回應資料：

```php
return Http::get('http://example.com/users/1')['name'];
```

除了上述的回應方法之外，還可以使用下列方法來判斷回應是否具有特定的狀態碼：

```php
$response->ok() : bool;                  // 200 OK
$response->created() : bool;             // 201 Created
$response->accepted() : bool;            // 202 Accepted
$response->noContent() : bool;           // 204 No Content
$response->movedPermanently() : bool;    // 301 Moved Permanently
$response->found() : bool;               // 302 Found
$response->badRequest() : bool;          // 400 Bad Request
$response->unauthorized() : bool;        // 401 Unauthorized
$response->paymentRequired() : bool;     // 402 Payment Required
$response->forbidden() : bool;           // 403 Forbidden
$response->notFound() : bool;            // 404 Not Found
$response->requestTimeout() : bool;      // 408 Request Timeout
$response->conflict() : bool;            // 409 Conflict
$response->unprocessableEntity() : bool; // 422 Unprocessable Entity
$response->tooManyRequests() : bool;     // 429 Too Many Requests
$response->serverError() : bool;         // >= 500 Server Error
```

<a name="uri-templates"></a>
#### URI 範本

HTTP 用戶端也允許您使用 [URI 範本規格](https://www.rfc-editor.org/rfc/rfc6570) 來建構請求 URL。若要定義可透過 URI 範本展開的 URL 參數，您可以使用 `withUrlParameters` 方法：

```php
Http::withUrlParameters([
    'endpoint' => 'https://laravel.com',
    'page' => 'docs',
    'version' => '13.x',
    'topic' => 'validation',
])->get('{+endpoint}/{page}/{version}/{topic}');
```

<a name="dumping-requests"></a>
#### 傾印請求

如果您想在對外請求執行個體被傳送之前將其傾印，並終止指令碼的執行，可以在請求定義的開頭加上 `dd` 方法：

```php
return Http::dd()->get('http://example.com');
```

<a name="request-data"></a>
### 請求資料

當然，在發出 `POST`、`PUT` 與 `PATCH` 請求時，通常會隨請求傳送額外資料，因此這些方法接受資料陣列作為第二個引數。根據預設，資料會以 `application/json` 內容類型傳送：

```php
use Illuminate\Support\Facades\Http;

$response = Http::post('http://example.com/users', [
    'name' => 'Steve',
    'role' => 'Network Administrator',
]);
```

<a name="get-request-query-parameters"></a>
#### GET 請求的查詢參數

發出 `GET` 請求時，您可以直接將查詢字串附加到 URL，或將鍵／值對陣列作為第二個引數傳遞給 `get` 方法：

```php
$response = Http::get('http://example.com/users', [
    'name' => 'Taylor',
    'page' => 1,
]);
```

或者，也可以使用 `withQueryParameters` 方法：

```php
Http::retry(3, 100)->withQueryParameters([
    'name' => 'Taylor',
    'page' => 1,
])->get('http://example.com/users');
```

<a name="sending-form-url-encoded-requests"></a>
#### 傳送表單 URL 編碼的請求

如果您想使用 `application/x-www-form-urlencoded` 內容類型傳送資料，應在發出請求之前呼叫 `asForm` 方法：

```php
$response = Http::asForm()->post('http://example.com/users', [
    'name' => 'Sara',
    'role' => 'Privacy Consultant',
]);
```

<a name="sending-a-raw-request-body"></a>
#### 傳送原始請求主體

如果您想在發出請求時提供原始請求主體，可以使用 `withBody` 方法。內容類型可透過該方法的第二個引數提供：

```php
$response = Http::withBody(
    base64_encode($photo), 'image/jpeg'
)->post('http://example.com/photo');
```

<a name="multi-part-requests"></a>
#### 多部分請求

如果您想以多部分請求傳送檔案，應在發出請求之前呼叫 `attach` 方法。此方法接受檔案名稱與其內容。如有需要，您可以提供第三個引數作為檔案的檔名，而第四個引數則可用於提供與該檔案相關聯的標頭：

```php
$response = Http::attach(
    'attachment', file_get_contents('photo.jpg'), 'photo.jpg', ['Content-Type' => 'image/jpeg']
)->post('http://example.com/attachments');
```

您不必傳遞檔案的原始內容，而是可以傳遞串流資源：

```php
$photo = fopen('photo.jpg', 'r');

$response = Http::attach(
    'attachment', $photo, 'photo.jpg'
)->post('http://example.com/attachments');
```

<a name="headers"></a>
### 標頭

可以使用 `withHeaders` 方法將標頭加入請求。`withHeaders` 方法接受鍵／值對陣列：

```php
$response = Http::withHeaders([
    'X-First' => 'foo',
    'X-Second' => 'bar'
])->post('http://example.com/users', [
    'name' => 'Taylor',
]);
```

您可以使用 `accept` 方法來指定應用程式預期在回應您的請求時所收到的內容類型：

```php
$response = Http::accept('application/json')->get('http://example.com/users');
```

為了方便起見，您可以使用 `acceptJson` 方法，快速指定應用程式預期在回應您的請求時收到 `application/json` 內容類型：

```php
$response = Http::acceptJson()->get('http://example.com/users');
```

`withHeaders` 方法會將新標頭合併到請求現有的標頭中。如有需要，您可以使用 `replaceHeaders` 方法完全取代所有標頭：

```php
$response = Http::withHeaders([
    'X-Original' => 'foo',
])->replaceHeaders([
    'X-Replacement' => 'bar',
])->post('http://example.com/users', [
    'name' => 'Taylor',
]);
```

<a name="authentication"></a>
### 身分驗證

您可以分別使用 `withBasicAuth` 與 `withDigestAuth` 方法來指定基本驗證與摘要驗證的認證資訊：

```php
// Basic authentication...
$response = Http::withBasicAuth('taylor@laravel.com', 'secret')->post(/* ... */);

// Digest authentication...
$response = Http::withDigestAuth('taylor@laravel.com', 'secret')->post(/* ... */);
```

<a name="bearer-tokens"></a>
#### Bearer 權杖

如果您想快速將 Bearer 權杖加入請求的 `Authorization` 標頭，可以使用 `withToken` 方法：

```php
$response = Http::withToken('token')->post(/* ... */);
```

<a name="timeout"></a>
### 逾時

可以使用 `timeout` 方法來指定等待回應的最大秒數。根據預設，HTTP 用戶端會在 30 秒後逾時：

```php
$response = Http::timeout(3)->get(/* ... */);
```

如果超過指定的逾時時間，將會擲出 `Illuminate\Http\Client\ConnectionException` 的執行個體。

您可以使用 `connectTimeout` 方法來指定嘗試連線至伺服器時等待的最大秒數。預設值為 10 秒：

```php
$response = Http::connectTimeout(3)->get(/* ... */);
```

<a name="retries"></a>
### 重試

如果您希望 HTTP 用戶端在發生用戶端或伺服器錯誤時自動重試請求，可以使用 `retry` 方法。`retry` 方法接受請求應嘗試的最大次數，以及 Laravel 在每次嘗試之間應等待的毫秒數：

```php
$response = Http::retry(3, 100)->post(/* ... */);
```

如果您想手動計算每次嘗試之間要休眠的毫秒數，可以將閉包傳遞為 `retry` 方法的第二個引數：

```php
use Exception;

$response = Http::retry(3, function (int $attempt, Exception $exception) {
    return $attempt * 100;
})->post(/* ... */);
```

為了方便起見，您也可以將陣列作為 `retry` 方法的第一個引數。此陣列將用來決定後續每次嘗試之間要休眠的毫秒數：

```php
$response = Http::retry([100, 200])->post(/* ... */);
```

如有需要，您可以將第三個引數傳遞給 `retry` 方法。第三個引數應為可呼叫物件，用來決定是否實際進行重試。例如，您可能希望僅在初始請求遇到 `ConnectionException` 時才重試請求：

```php
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\PendingRequest;
use Throwable;

$response = Http::retry(3, 100, function (Throwable $exception, PendingRequest $request) {
    return $exception instanceof ConnectionException;
})->post(/* ... */);
```

如果某次請求嘗試失敗，您可能希望在進行新嘗試之前變更請求。您可以透過修改傳遞給 `retry` 方法之可呼叫物件的請求引數來達成。例如，如果第一次嘗試傳回身分驗證錯誤，您可能想使用新的授權權杖重試請求：

```php
use Illuminate\Http\Client\PendingRequest;
use Illuminate\Http\Client\RequestException;
use Throwable;

$response = Http::withToken($this->getToken())->retry(2, 0, function (Throwable $exception, PendingRequest $request) {
    if (! $exception instanceof RequestException || $exception->response->status() !== 401) {
        return false;
    }

    $request->withToken($this->getNewToken());

    return true;
})->post(/* ... */);
```

如果所有請求都失敗，將會擲出 `Illuminate\Http\Client\RequestException` 的執行個體。如果您想停用此行為，可以提供值為 `false` 的 `throw` 引數。停用後，在嘗試完所有重試之後，將會傳回用戶端收到的最後一個回應：

```php
$response = Http::retry(3, 100, throw: false)->post(/* ... */);
```

> [!WARNING]
> 如果所有請求都因為連線問題而失敗，即使 `throw` 引數設為 `false`，仍會擲出 `Illuminate\Http\Client\ConnectionException`。

<a name="error-handling"></a>
### 錯誤處理

與 Guzzle 的預設行為不同，Laravel 的 HTTP 用戶端包裝器不會在用戶端或伺服器錯誤時擲出例外（伺服器傳回的 `400` 與 `500` 層級回應）。您可以使用 `successful`、`clientError` 或 `serverError` 方法來判斷是否傳回了其中一種錯誤：

```php
// Determine if the status code is >= 200 and < 300...
$response->successful();

// Determine if the status code is >= 400...
$response->failed();

// Determine if the response has a 400 level status code...
$response->clientError();

// Determine if the response has a 500 level status code...
$response->serverError();

// Immediately execute the given callback if there was a client or server error...
$response->onError(callable $callback);
```

<a name="throwing-exceptions"></a>
#### 擲出例外

如果您有回應執行個體，並希望在回應狀態碼表示用戶端或伺服器錯誤時擲出 `Illuminate\Http\Client\RequestException` 的執行個體，可以使用 `throw` 或 `throwIf` 方法：

```php
use Illuminate\Http\Client\Response;

$response = Http::post(/* ... */);

// Throw an exception if a client or server error occurred...
$response->throw();

// Throw an exception if an error occurred and the given condition is true...
$response->throwIf($condition);

// Throw an exception if an error occurred and the given closure resolves to true...
$response->throwIf(fn (Response $response) => true);

// Throw an exception if an error occurred and the given condition is false...
$response->throwUnless($condition);

// Throw an exception if an error occurred and the given closure resolves to false...
$response->throwUnless(fn (Response $response) => false);

// Throw an exception if the response has a specific status code...
$response->throwIfStatus(403);

// Throw an exception unless the response has a specific status code...
$response->throwUnlessStatus(200);

// Throw an exception if a server error occurred (status >= 500)...
$response->throwIfServerError();

// Throw an exception if a client error occurred (status >= 400 and < 500)...
$response->throwIfClientError();

return $response['user']['id'];
```

`Illuminate\Http\Client\RequestException` 執行個體具有公開的 `$response` 屬性，可讓您檢查傳回的回應。

如果沒有發生錯誤，`throw` 方法會傳回回應執行個體，讓您可以將其他操作串接在 `throw` 方法之後：

```php
return Http::post(/* ... */)->throw()->json();
```

如果您想在擲出例外之前執行一些額外邏輯，可以將閉包傳遞給 `throw` 方法。閉包被叫用後，例外會自動擲出，因此您不需要從閉包內部重新擲出例外：

```php
use Illuminate\Http\Client\Response;
use Illuminate\Http\Client\RequestException;

return Http::post(/* ... */)->throw(function (Response $response, RequestException $e) {
    // ...
})->json();
```

根據預設，`RequestException` 訊息在記錄或回報時會截斷為 120 個字元。若要自訂或停用此行為，您可以在 `bootstrap/app.php` 檔案中設定應用程式的註冊行為時，使用 `truncateAt` 與 `dontTruncate` 方法：

```php
use Illuminate\Http\Client\RequestException;

->registered(function (): void {
    // Truncate request exception messages to 240 characters...
    RequestException::truncateAt(240);

    // Disable request exception message truncation...
    RequestException::dontTruncate();
})
```

或者，您可以使用 `truncateExceptionsAt` 方法，針對每個請求自訂例外訊息的截斷行為：

```php
return Http::truncateExceptionsAt(240)->post(/* ... */);
```

<a name="guzzle-middleware"></a>
### Guzzle 中介層

由於 Laravel 的 HTTP 用戶端是由 Guzzle 提供動力，您可以善用 [Guzzle 中介層](https://docs.guzzlephp.org/en/stable/handlers-and-middleware.html) 來操作對外發出的請求或檢查傳入的回應。若要操作對外發出的請求，請透過 `withRequestMiddleware` 方法註冊 Guzzle 中介層：

```php
use Illuminate\Support\Facades\Http;
use Psr\Http\Message\RequestInterface;

$response = Http::withRequestMiddleware(
    function (RequestInterface $request) {
        return $request->withHeader('X-Example', 'Value');
    }
)->get('http://example.com');
```

同樣地，您可以透過 `withResponseMiddleware` 方法註冊中介層，來檢查傳入的 HTTP 回應：

```php
use Illuminate\Support\Facades\Http;
use Psr\Http\Message\ResponseInterface;

$response = Http::withResponseMiddleware(
    function (ResponseInterface $response) {
        $header = $response->getHeader('X-Example');

        // ...

        return $response;
    }
)->get('http://example.com');
```

<a name="global-middleware"></a>
#### 全域中介層

有時，您可能想註冊一個套用於每個對外請求與傳入回應的中介層。若要達成此目的，可以使用 `globalRequestMiddleware` 與 `globalResponseMiddleware` 方法。通常，這些方法應在應用程式 `AppServiceProvider` 的 `boot` 方法中叫用：

```php
use Illuminate\Support\Facades\Http;

Http::globalRequestMiddleware(fn ($request) => $request->withHeader(
    'User-Agent', 'Example Application/1.0'
));

Http::globalResponseMiddleware(fn ($response) => $response->withHeader(
    'X-Finished-At', now()->toDateTimeString()
));
```

<a name="guzzle-options"></a>
### Guzzle 選項

您可以使用 `withOptions` 方法為對外發出的請求指定額外的 [Guzzle 請求選項](http://docs.guzzlephp.org/en/stable/request-options.html)。`withOptions` 方法接受鍵／值對陣列：

```php
$response = Http::withOptions([
    'debug' => true,
])->get('http://example.com/users');
```

<a name="global-options"></a>
#### 全域選項

若要為每個對外發出的請求設定預設選項，您可以使用 `globalOptions` 方法。通常，此方法應從應用程式 `AppServiceProvider` 的 `boot` 方法中叫用：

```php
use Illuminate\Support\Facades\Http;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Http::globalOptions([
        'allow_redirects' => false,
    ]);
}
```

<a name="concurrent-requests"></a>
## 並行請求

有時，您可能希望同時發出多個 HTTP 請求。換句話說，您希望同時派送數個請求，而不是依序發出請求。與緩慢的 HTTP API 互動時，這可以大幅改善效能。

<a name="request-pooling"></a>
### 請求集區

幸好，您可以使用 `pool` 方法來達成此目的。`pool` 方法接受一個閉包，該閉包會接收 `Illuminate\Http\Client\Pool` 執行個體，讓您能輕鬆將請求加入請求集區中以進行派送：

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$responses = Http::pool(fn (Pool $pool) => [
    $pool->get('http://localhost/first'),
    $pool->get('http://localhost/second'),
    $pool->get('http://localhost/third'),
]);

return $responses[0]->ok() &&
       $responses[1]->ok() &&
       $responses[2]->ok();
```

如您所見，可以根據加入集區的順序來存取每個回應執行個體。如果您願意，可以使用 `as` 方法為請求命名，這麼一來便能依名稱存取對應的回應：

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$responses = Http::pool(fn (Pool $pool) => [
    $pool->as('first')->get('http://localhost/first'),
    $pool->as('second')->get('http://localhost/second'),
    $pool->as('third')->get('http://localhost/third'),
]);

return $responses['first']->ok();
```

可以透過將 `concurrency` 引數提供給 `pool` 方法來控制請求集區的最大並行數。此值決定在處理請求集區時，可同時進行中的 HTTP 請求最大數量：

```php
$responses = Http::pool(fn (Pool $pool) => [
    // ...
], concurrency: 5);
```

如果集區中的請求在連線層級失敗（例如逾時或 DNS 失敗），`$responses` 陣列中對應的項目會是 `Illuminate\Http\Client\ConnectionException` 執行個體，而不是 `Response` 執行個體：

```php
foreach ($responses as $response) {
    if ($response instanceof Throwable) {
        // The request failed to connect...
    } elseif ($response->failed()) {
        // The request connected but received an error response...
    }
}
```

<a name="customizing-concurrent-requests"></a>
#### 自訂並行請求

`pool` 方法無法與其他 HTTP 用戶端方法（例如 `withHeaders` 或 `middleware` 方法）串接。如果您想對集區中的請求套用自訂標頭或中介層，應在集區中的每個請求上設定這些選項：

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$headers = [
    'X-Example' => 'example',
];

$responses = Http::pool(fn (Pool $pool) => [
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
]);
```

<a name="request-batching"></a>
### 請求批次處理

在 Laravel 中處理並行請求的另一種方式是使用 `batch` 方法。與 `pool` 方法類似，它接受一個閉包，該閉包會接收 `Illuminate\Http\Client\Batch` 執行個體，讓您能輕鬆將請求加入請求集區中以進行派送，但它還允許您定義完成回呼：

```php
use Illuminate\Http\Client\Batch;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\RequestException;
use Illuminate\Http\Client\Response;
use Illuminate\Support\Facades\Http;

$responses = Http::batch(fn (Batch $batch) => [
    $batch->get('http://localhost/first'),
    $batch->get('http://localhost/second'),
    $batch->get('http://localhost/third'),
])->before(function (Batch $batch) {
    // The batch has been created but no requests have been initialized...
})->progress(function (Batch $batch, int|string $key, Response $response) {
    // An individual request has completed successfully...
})->then(function (Batch $batch, array $results) {
    // All requests completed successfully...
})->catch(function (Batch $batch, int|string $key, Response|RequestException|ConnectionException $response) {
    // Batch request failure detected...
})->finally(function (Batch $batch, array $results) {
    // The batch has finished executing...
})->send();
```

與 `pool` 方法一樣，您可以使用 `as` 方法為請求命名：

```php
$responses = Http::batch(fn (Batch $batch) => [
    $batch->as('first')->get('http://localhost/first'),
    $batch->as('second')->get('http://localhost/second'),
    $batch->as('third')->get('http://localhost/third'),
])->send();
```

透過呼叫 `send` 方法啟動 `batch` 之後，便無法再對其加入新請求。嘗試這麼做將會擲出 `Illuminate\Http\Client\BatchInProgressException` 例外。

可以透過 `concurrency` 方法控制請求批次的最大並行數。此值決定在處理請求批次時，可同時進行中的 HTTP 請求最大數量：

```php
$responses = Http::batch(fn (Batch $batch) => [
    // ...
])->concurrency(5)->send();
```

<a name="inspecting-batches"></a>
#### 檢查批次

提供給批次完成回呼的 `Illuminate\Http\Client\Batch` 執行個體具有各種屬性與方法，可協助您與指定的請求批次互動並加以檢查：

```php
// The number of requests assigned to the batch...
$batch->totalRequests;

// The number of requests that have not been processed yet...
$batch->pendingRequests;

// The number of requests that have failed...
$batch->failedRequests;

// The number of requests that have been processed thus far...
$batch->processedRequests();

// Indicates if the batch has finished executing...
$batch->finished();

// Indicates if the batch has request failures...
$batch->hasFailures();
```
<a name="deferring-batches"></a>
#### 延後批次

叫用 `defer` 方法時，請求批次不會立即執行。相反地，Laravel 會在目前應用程式請求的 HTTP 回應已傳送給使用者之後才執行批次，讓您的應用程式保持快速且即時回應的感受：

```php
use Illuminate\Http\Client\Batch;
use Illuminate\Support\Facades\Http;

$responses = Http::batch(fn (Batch $batch) => [
    $batch->get('http://localhost/first'),
    $batch->get('http://localhost/second'),
    $batch->get('http://localhost/third'),
])->then(function (Batch $batch, array $results) {
    // All requests completed successfully...
})->defer();
```

<a name="macros"></a>
## 巨集

Laravel HTTP 用戶端允許您定義「巨集」，作為在應用程式各處與服務互動時，設定常見請求路徑與標頭的流暢且具表達力的機制。若要開始使用，您可以在應用程式 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中定義巨集：

```php
use Illuminate\Support\Facades\Http;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Http::macro('github', function () {
        return Http::withHeaders([
            'X-Example' => 'example',
        ])->baseUrl('https://github.com');
    });
}
```

設定好巨集之後，您可以從應用程式中的任何位置叫用它，以建立具有指定設定的待處理請求：

```php
$response = Http::github()->get('/');
```

<a name="testing"></a>
## 測試

許多 Laravel 服務都提供功能，協助您輕鬆且具表達力地撰寫測試，Laravel 的 HTTP 用戶端也不例外。`Http` 門面的 `fake` 方法可讓您指示 HTTP 用戶端在發出請求時傳回存根／虛擬回應。

<a name="faking-responses"></a>
### 模擬回應

例如，若要指示 HTTP 用戶端對每個請求傳回空的 `200` 狀態碼回應，您可以不帶任何引數呼叫 `fake` 方法：

```php
use Illuminate\Support\Facades\Http;

Http::fake();

$response = Http::post(/* ... */);
```

<a name="faking-specific-urls"></a>
#### 模擬特定 URL

或者，您可以將陣列傳遞給 `fake` 方法。陣列的鍵應代表您想模擬的 URL 模式，而其值則為對應的回應。`*` 字元可用作萬用字元。您可以使用 `Http` 門面的 `response` 方法，為這些端點建構存根／模擬回應：

```php
Http::fake([
    // Stub a JSON response for GitHub endpoints...
    'github.com/*' => Http::response(['foo' => 'bar'], 200, $headers),

    // Stub a string response for Google endpoints...
    'google.com/*' => Http::response('Hello World', 200, $headers),
]);
```

任何對未模擬 URL 發出的請求都會實際執行。如果您想指定一個備援 URL 模式，用來為所有未符合的 URL 提供存根，可以使用單一的 `*` 字元：

```php
Http::fake([
    // Stub a JSON response for GitHub endpoints...
    'github.com/*' => Http::response(['foo' => 'bar'], 200, ['Headers']),

    // Stub a string response for all other endpoints...
    '*' => Http::response('Hello World', 200, ['Headers']),
]);
```

為了方便起見，可以提供字串、陣列或整數作為回應，以產生簡單的字串、JSON 與空回應：

```php
Http::fake([
    'google.com/*' => 'Hello World',
    'github.com/*' => ['foo' => 'bar'],
    'chatgpt.com/*' => 200,
]);
```

再次呼叫 `fake` 不會取代您已經註冊的存根。新存根會新增在現有存根之後，而第一個符合請求 URL 的存根會提供回應。因此，如果測試模擬了某個 URL，之後又以相同的 URL 模式呼叫 `fake`，先前的存根會繼續回應。每個符合的存根在每次請求時仍會被叫用，因此即使先前的存根已提供回應，為相同 URL 註冊的 [回應序列](#faking-response-sequences) 仍會被消耗。

<a name="faking-connection-exceptions"></a>
#### 模擬例外

有時您可能需要測試應用程式的行為，模擬 HTTP 用戶端在嘗試發出請求時遇到 `Illuminate\Http\Client\ConnectionException` 的情況。您可以使用 `failedConnection` 方法，指示 HTTP 用戶端擲出連線例外：

```php
Http::fake([
    'github.com/*' => Http::failedConnection(),
]);
```

若要測試應用程式在擲出 `Illuminate\Http\Client\RequestException` 時的行為，可以使用 `failedRequest` 方法：

```php
$this->mock(GithubService::class)
    ->shouldReceive('getUser')
    ->andThrow(
        Http::failedRequest(['code' => 'not_found'], 404)
    );
```

<a name="faking-response-sequences"></a>
#### 模擬回應序列

有時您可能需要指定單一 URL 依特定順序傳回一系列模擬回應。您可以使用 `Http::sequence` 方法建構回應來達成此目的：

```php
Http::fake([
    // Stub a series of responses for GitHub endpoints...
    'github.com/*' => Http::sequence()
        ->push('Hello World', 200)
        ->push(['foo' => 'bar'], 200)
        ->pushStatus(404),
]);
```

當回應序列中的所有回應都被消耗完畢後，任何進一步的請求都會使回應序列擲出例外。如果您想指定序列為空時應傳回的預設回應，可以使用 `whenEmpty` 方法：

```php
Http::fake([
    // Stub a series of responses for GitHub endpoints...
    'github.com/*' => Http::sequence()
        ->push('Hello World', 200)
        ->push(['foo' => 'bar'], 200)
        ->whenEmpty(Http::response()),
]);
```

如果您想模擬一系列回應，但不需要指定要模擬的特定 URL 模式，可以使用 `Http::fakeSequence` 方法：

```php
Http::fakeSequence()
    ->push('Hello World', 200)
    ->whenEmpty(Http::response());
```

<a name="fake-callback"></a>
#### 模擬回呼

如果您需要更複雜的邏輯來決定要對特定端點傳回什麼回應，可以將閉包傳遞給 `fake` 方法。此閉包會接收 `Illuminate\Http\Client\Request` 的執行個體，並應傳回回應執行個體。您可以在閉包內執行任何必要的邏輯，以決定要傳回哪種類型的回應：

```php
use Illuminate\Http\Client\Request;

Http::fake(function (Request $request) {
    return Http::response('Hello World', 200);
});
```

<a name="inspecting-requests"></a>
### 檢查請求

模擬回應時，您有時可能會想檢查用戶端收到的請求，以確保應用程式傳送了正確的資料或標頭。您可以在呼叫 `Http::fake` 之後呼叫 `Http::assertSent` 方法來達成此目的。

`assertSent` 方法接受一個閉包，該閉包會接收 `Illuminate\Http\Client\Request` 執行個體，並應傳回布林值，指出請求是否符合您的預期。為了讓測試通過，必須至少有一個發出的請求符合指定的預期：

```php
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

Http::fake();

Http::withHeaders([
    'X-First' => 'foo',
])->post('http://example.com/users', [
    'name' => 'Taylor',
    'role' => 'Developer',
]);

Http::assertSent(function (Request $request) {
    return $request->hasHeader('X-First', 'foo') &&
           $request->url() == 'http://example.com/users' &&
           $request['name'] == 'Taylor' &&
           $request['role'] == 'Developer';
});
```

如有需要，您可以使用 `assertNotSent` 方法斷言特定請求未曾送出：

```php
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

Http::fake();

Http::post('http://example.com/users', [
    'name' => 'Taylor',
    'role' => 'Developer',
]);

Http::assertNotSent(function (Request $request) {
    return $request->url() === 'http://example.com/posts';
});
```

您可以使用 `assertSentCount` 方法來斷言測試期間「送出」了多少個請求：

```php
Http::fake();

Http::assertSentCount(5);
```

或者，您可以使用 `assertNothingSent` 方法來斷言測試期間沒有送出任何請求：

```php
Http::fake();

Http::assertNothingSent();
```

<a name="recording-requests-and-responses"></a>
#### 記錄請求／回應

您可以使用 `recorded` 方法收集所有請求及其對應的回應。`recorded` 方法會傳回陣列的集合，其中包含 `Illuminate\Http\Client\Request` 與 `Illuminate\Http\Client\Response` 的執行個體：

```php
Http::fake([
    'https://laravel.com' => Http::response(status: 500),
    'https://nova.laravel.com/' => Http::response(),
]);

Http::get('https://laravel.com');
Http::get('https://nova.laravel.com/');

$recorded = Http::recorded();

[$request, $response] = $recorded[0];
```

此外，`recorded` 方法接受一個閉包，該閉包會接收 `Illuminate\Http\Client\Request` 與 `Illuminate\Http\Client\Response` 的執行個體，並可用來根據您的預期篩選請求／回應配對：

```php
use Illuminate\Http\Client\Request;
use Illuminate\Http\Client\Response;

Http::fake([
    'https://laravel.com' => Http::response(status: 500),
    'https://nova.laravel.com/' => Http::response(),
]);

Http::get('https://laravel.com');
Http::get('https://nova.laravel.com/');

$recorded = Http::recorded(function (Request $request, Response $response) {
    return $request->url() !== 'https://laravel.com' &&
           $response->successful();
});
```

<a name="preventing-stray-requests"></a>
### 防止未預期的請求

如果您想確保在個別測試或整個測試套件中，透過 HTTP 用戶端送出的所有請求都已被模擬，可以呼叫 `preventStrayRequests` 方法。呼叫此方法之後，任何沒有對應模擬回應的請求都會擲出例外，而不是實際發出 HTTP 請求：

```php
use Illuminate\Support\Facades\Http;

Http::preventStrayRequests();

Http::fake([
    'github.com/*' => Http::response('ok'),
]);

// An "ok" response is returned...
Http::get('https://github.com/laravel/framework');

// An exception is thrown...
Http::get('https://laravel.com');
```

有時，您可能想防止大多數未預期的請求，同時仍允許特定請求執行。若要達成此目的，您可以將 URL 模式陣列傳遞給 `allowStrayRequests` 方法。任何符合指定模式之一的請求都會被允許，而所有其他請求將繼續擲出例外：

```php
use Illuminate\Support\Facades\Http;

Http::preventStrayRequests();

Http::allowStrayRequests([
    'http://127.0.0.1:5000/*',
]);

// This request is executed...
Http::get('http://127.0.0.1:5000/generate');

// An exception is thrown...
Http::get('https://laravel.com');
```

<a name="events"></a>
## 事件

Laravel 在傳送 HTTP 請求的過程中會觸發三個事件。`RequestSending` 事件會在請求送出之前觸發，而 `ResponseReceived` 事件則會在收到指定請求的回應之後觸發。如果未收到指定請求的回應，則會觸發 `ConnectionFailed` 事件。

`RequestSending` 與 `ConnectionFailed` 事件都包含公開的 `$request` 屬性，您可以用來檢查 `Illuminate\Http\Client\Request` 執行個體。同樣地，`ResponseReceived` 事件包含 `$request` 屬性以及 `$response` 屬性，可用來檢查 `Illuminate\Http\Client\Response` 執行個體。您可以在應用程式中為這些事件建立 [事件監聽器](/docs/{{version}}/events)：

```php
use Illuminate\Http\Client\Events\RequestSending;

class LogRequest
{
    /**
     * Handle the event.
     */
    public function handle(RequestSending $event): void
    {
        // $event->request ...
    }
}
```
