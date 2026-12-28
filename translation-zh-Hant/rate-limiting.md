# 速率限制

- [簡介](#introduction)
    - [快取設定](#cache-configuration)
- [基本用法](#basic-usage)
    - [手動遞增嘗試次數](#manually-incrementing-attempts)
    - [清除嘗試次數](#clearing-attempts)

<a name="introduction"></a>
## 簡介

Laravel 內含簡單易用的速率限制抽象機制，搭配您的應用程式 [快取](cache)，提供了一種簡單的方式來限制任何動作在指定時間範圍內的執行次數。

> [!NOTE]
> 如果您想限制傳入的 HTTP 請求速率，請參閱[速率限制器中間層的說明文件](/docs/{{version}}/routing#rate-limiting)。

<a name="cache-configuration"></a>
### 快取設定

一般而言，速率限制器會使用您的應用程式 `cache` 設定檔中 `default` 索引鍵所定義的預設應用程式快取。不過，您可以藉由在應用程式 `cache` 設定檔中定義 `limiter` 索引鍵，來指定速率限制器應使用哪一個快取驅動程式：

```php
'default' => env('CACHE_STORE', 'database'),

'limiter' => 'redis', // [tl! add]
```

<a name="basic-usage"></a>
## 基本用法

您可以使用 `Illuminate\Support\Facades\RateLimiter` 門面與速率限制器互動。速率限制器所提供最簡單的方法為 `attempt` 方法，它會針對指定的回呼，在指定的秒數內進行速率限制。

當回呼已無可用的嘗試次數時，`attempt` 方法會傳回 `false`；否則，`attempt` 方法會傳回回呼的結果或 `true`。`attempt` 方法接受的第一個引數是速率限制器的「索引鍵」，它可以是您選擇的任何字串，用來代表正在進行速率限制的動作：

```php
use Illuminate\Support\Facades\RateLimiter;

$executed = RateLimiter::attempt(
    'send-message:'.$user->id,
    $perMinute = 5,
    function() {
        // Send message...
    }
);

if (! $executed) {
    return 'Too many messages sent!';
}
```

如有需要，您可以為 `attempt` 方法提供第四個引數，即「衰減率」，也就是可用嘗試次數重設之前所經過的秒數。例如，我們可以修改上述範例，允許每兩分鐘嘗試五次：

```php
$executed = RateLimiter::attempt(
    'send-message:'.$user->id,
    $perTwoMinutes = 5,
    function() {
        // Send message...
    },
    $decayRate = 120,
);
```

<a name="manually-incrementing-attempts"></a>
### 手動遞增嘗試次數

如果您想要手動與速率限制器互動，還有其他各種方法可用。例如，您可以呼叫 `tooManyAttempts` 方法，判斷指定的速率限制器索引鍵是否已超過每分鐘允許的最大嘗試次數：

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::tooManyAttempts('send-message:'.$user->id, $perMinute = 5)) {
    return 'Too many attempts!';
}

RateLimiter::increment('send-message:'.$user->id);

// Send message...
```

當您對可能同時收到許多請求的端點進行速率限制時，您可能會想檢查 `increment` 方法傳回的值，而不是將 `tooManyAttempts` 與 `increment` 當作兩個獨立操作來使用。使用 `redis`、`memcached` 或 `database` 快取存放區時，這個值會以原子方式遞增，確保每個並行請求都取得唯一的計數：

```php
use Illuminate\Support\Facades\RateLimiter;

$perMinute = 5;

if (RateLimiter::increment('send-message:'.$user->id) > $perMinute) {
    return 'Too many attempts!';
}

// Send message...
```

或者，您可以使用 `remaining` 方法來取得指定索引鍵剩餘的嘗試次數。如果指定的索引鍵還有剩餘的重試次數，您可以呼叫 `increment` 方法來遞增嘗試總數：

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::remaining('send-message:'.$user->id, $perMinute = 5)) {
    RateLimiter::increment('send-message:'.$user->id);

    // Send message...
}
```

如果您想將特定速率限制器索引鍵的值一次遞增超過 1，您可以將所需的數量傳給 `increment` 方法：

```php
RateLimiter::increment('send-message:'.$user->id, amount: 5);
```

<a name="determining-limiter-availability"></a>
#### 判斷限制器的可用性

當索引鍵已無剩餘嘗試次數時，`availableIn` 方法會傳回還需多少秒才會有更多可用的嘗試次數：

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::tooManyAttempts('send-message:'.$user->id, $perMinute = 5)) {
    $seconds = RateLimiter::availableIn('send-message:'.$user->id);

    return 'You may try again in '.$seconds.' seconds.';
}

RateLimiter::increment('send-message:'.$user->id);

// Send message...
```

<a name="clearing-attempts"></a>
### 清除嘗試次數

您可以使用 `clear` 方法來重設指定速率限制器索引鍵的嘗試次數。例如，您可以在收件者讀取特定訊息時重設嘗試次數：

```php
use App\Models\Message;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Mark the message as read.
 */
public function read(Message $message): Message
{
    $message->markAsRead();

    RateLimiter::clear('send-message:'.$message->user_id);

    return $message;
}
```
