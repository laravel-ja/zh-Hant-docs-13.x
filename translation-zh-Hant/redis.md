# Redis

- [簡介](#introduction)
- [設定](#configuration)
    - [叢集](#clusters)
    - [Predis](#predis)
    - [PhpRedis](#phpredis)
- [與 Redis 互動](#interacting-with-redis)
    - [交易](#transactions)
    - [管線化指令](#pipelining-commands)
- [發布 / 訂閱](#pubsub)

<a name="introduction"></a>
## 簡介

[Redis](https://redis.io) 是一個開放原始碼的進階鍵值儲存區。由於鍵可以包含[字串](https://redis.io/docs/latest/develop/data-types/strings/)、[雜湊](https://redis.io/docs/latest/develop/data-types/hashes/)、[清單](https://redis.io/docs/latest/develop/data-types/lists/)、[集合](https://redis.io/docs/latest/develop/data-types/sets/)與[有序集合](https://redis.io/docs/latest/develop/data-types/sorted-sets/)，它通常被稱為資料結構伺服器。

在 Laravel 中使用 Redis 之前，我們建議您透過 PECL 安裝並使用 [PhpRedis](https://github.com/phpredis/phpredis) PHP 擴充功能。與「使用者空間」的 PHP 套件相比，此擴充功能的安裝較為複雜，但對於大量使用 Redis 的應用程式，可能帶來更好的效能。如果您使用 [Laravel Sail](/docs/{{version}}/sail)，此擴充功能已安裝在您的應用程式的 Docker 容器中。

如果您無法安裝 PhpRedis 擴充功能，可以透過 Composer 安裝 `predis/predis` 套件。Predis 是一個完全以 PHP 撰寫的 Redis 用戶端，不需要任何額外的擴充功能：

```shell
composer require predis/predis
```

<a name="configuration"></a>
## 設定

您可以透過 `config/database.php` 設定檔設定應用程式的 Redis 設定。在此檔案中，您會看到一個 `redis` 陣列，其中包含您的應用程式所使用的 Redis 伺服器：

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
    ],

    'default' => [
        'url' => env('REDIS_URL'),
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'username' => env('REDIS_USERNAME'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('REDIS_DB', '0'),
    ],

    'cache' => [
        'url' => env('REDIS_URL'),
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'username' => env('REDIS_USERNAME'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('REDIS_CACHE_DB', '1'),
    ],

],
```

您的設定檔中定義的每個 Redis 伺服器都必須有名稱、主機與連接埠，除非您定義單一 URL 來代表 Redis 連線：

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
    ],

    'default' => [
        'url' => 'tcp://127.0.0.1:6379?database=0',
    ],

    'cache' => [
        'url' => 'tls://user:password@127.0.0.1:6380?database=1',
    ],

],
```

<a name="key-prefixes"></a>
#### 鍵前綴

Laravel 會使用 Redis 設定的 `prefix` 選項，為儲存在 Redis 中的每個鍵加上前綴。根據預設，此前綴衍生自您應用程式的名稱。如果同一應用程式的多個執行個體共用一部 Redis 伺服器，例如裝載在同一部機器上的正式環境與預備環境，它們會使用相同的前綴，並讀取彼此的資料。例如，某個執行個體的佇列工作者可能會處理另一個執行個體所派送的任務。

為了避免這種情況，請使用 `REDIS_PREFIX` 環境變數為每個執行個體指定唯一的前綴，或使用 `REDIS_DB` 與 `REDIS_CACHE_DB` 環境變數，將每個執行個體指向各自的 Redis 資料庫：

```ini
REDIS_PREFIX=laravel-staging-database-
```

如果您的應用程式使用 [Horizon](/docs/{{version}}/horizon)，Horizon 會將其自身的資料儲存在另一個前綴下，您可以使用 `HORIZON_PREFIX` 環境變數進行設定。

> [!WARNING]
> 變更現有應用程式的前綴，會導致存放在先前前綴下的任何已排入佇列的任務與快取值遭到忽略。

<a name="configuring-the-connection-scheme"></a>
#### 設定連線配置

根據預設，Redis 用戶端在連線到您的 Redis 伺服器時會使用 `tcp` 配置；不過，您可以透過在 Redis 伺服器設定陣列中指定 `scheme` 設定選項，來使用 TLS / SSL 加密：

```php
'default' => [
    'scheme' => 'tls',
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
],
```

<a name="clusters"></a>
### 叢集

如果您的應用程式使用 Redis 伺服器叢集，您應該在 Redis 設定的 `clusters` 鍵中定義這些叢集。此設定鍵預設不存在，因此您需要在應用程式的 `config/database.php` 設定檔中建立它：

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
    ],

    'clusters' => [
        'default' => [
            [
                'url' => env('REDIS_URL'),
                'host' => env('REDIS_HOST', '127.0.0.1'),
                'username' => env('REDIS_USERNAME'),
                'password' => env('REDIS_PASSWORD'),
                'port' => env('REDIS_PORT', '6379'),
                'database' => env('REDIS_DB', '0'),
            ],
        ],
    ],

    // ...
],
```

根據預設，Laravel 會使用原生 Redis 叢集，因為 `options.cluster` 設定值會設為 `redis`。Redis 叢集是絕佳的預設選項，因為它可以妥善處理容錯移轉。

Laravel 在使用 Predis 時也支援用戶端分片。不過，用戶端分片無法處理容錯移轉；因此，它主要適用於暫時性的快取資料，而這些資料可以從另一個主要資料存放區取得。

如果您想改用用戶端分片，而不是原生 Redis 叢集，可以移除應用程式 `config/database.php` 設定檔中的 `options.cluster` 設定值：

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'clusters' => [
        // ...
    ],

    // ...
],
```

<a name="predis"></a>
### Predis

如果您希望應用程式透過 Predis 套件與 Redis 互動，請確認 `REDIS_CLIENT` 環境變數的值為 `predis`：

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'predis'),

    // ...
],
```

除了預設設定選項之外，Predis 還支援可為每個 Redis 伺服器定義的其他[連線參數](https://github.com/nrk/predis/wiki/Connection-Parameters)。若要使用這些額外的設定選項，請將它們加入應用程式 `config/database.php` 設定檔中的 Redis 伺服器設定：

```php
'default' => [
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
    'read_write_timeout' => 60,
],
```

<a name="phpredis"></a>
### PhpRedis

根據預設，Laravel 會使用 PhpRedis 擴充功能與 Redis 通訊。Laravel 用來與 Redis 通訊的用戶端由 `redis.client` 設定選項的值決定，該值通常反映 `REDIS_CLIENT` 環境變數的值：

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    // ...
],
```

除了預設設定選項之外，PhpRedis 還支援下列其他連線參數：`name`、`persistent`、`persistent_id`、`prefix`、`read_timeout`、`retry_interval`、`max_retries`、`backoff_algorithm`、`backoff_base`、`backoff_cap`、`timeout` 與 `context`。您可以將其中任何選項加入 `config/database.php` 設定檔中的 Redis 伺服器設定：

```php
'default' => [
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
    'read_timeout' => 60,
    'context' => [
        // 'auth' => ['username', 'secret'],
        // 'stream' => ['verify_peer' => false],
    ],
],
```

<a name="retry-and-backoff-configuration"></a>
#### 重試與退避設定

`retry_interval`、`max_retries`、`backoff_algorithm`、`backoff_base` 與 `backoff_cap` 選項可用來設定 PhpRedis 用戶端應如何嘗試重新連線到 Redis 伺服器。支援下列退避演算法：`default`、`decorrelated_jitter`、`equal_jitter`、`exponential`、`uniform` 與 `constant`：

```php
'default' => [
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
    'max_retries' => env('REDIS_MAX_RETRIES', 3),
    'backoff_algorithm' => env('REDIS_BACKOFF_ALGORITHM', 'decorrelated_jitter'),
    'backoff_base' => env('REDIS_BACKOFF_BASE', 100),
    'backoff_cap' => env('REDIS_BACKOFF_CAP', 1000),
],
```

Laravel 會在暫時性連線失敗後自動重試安全的讀取指令一次。您可以使用 `command_retries` 選項，設定所有 Redis 指令的重試次數：

```php
'default' => [
    // ...
    'command_retries' => env('REDIS_COMMAND_RETRIES', 0),
],
```

Predis 3.4.0 及更新版本透過 `Retry` 類別支援內建的重試與退避設定。您可以使用 `max_retries` 選項設定重試次數，並使用 `retry` 選項設定退避策略。`retry` 選項應該是一個以其中一種策略類別為鍵的陣列：`NoBackoff`、`EqualBackoff` 或 `ExponentialBackoff`：

```php
use Predis\Retry\Strategy\ExponentialBackoff;

'default' => [
    'url' => env('REDIS_URL'),
    // ...
    'retry' => [
        ExponentialBackoff::class => [
            env('REDIS_BACKOFF_BASE', 100),
            env('REDIS_BACKOFF_CAP', 1000),
            true, // Enable jitter...
        ],
    ],
    'max_retries' => env('REDIS_MAX_RETRIES', 3),
],
```

在 Redis 叢集中使用 Predis 時，您可以在叢集設定的 `parameters` 選項中定義重試設定：

```php
use Predis\Retry\Strategy\NoBackoff;

'clusters' => [
    'default' => [
        // ...
    ],
],

'options' => [
    'cluster' => env('REDIS_CLUSTER', 'redis'),
    'parameters' => [
        'retry' => [
            NoBackoff::class => [],
        ],
        'max_retries' => env('REDIS_MAX_RETRIES', 3),
    ],
],
```

<a name="unix-socket-connections"></a>
#### Unix 通訊端連線

Redis 連線也可以設定為使用 Unix 通訊端，而不是 TCP。對於與應用程式位於同一部伺服器上的 Redis 執行個體，這可以消除 TCP 的額外負擔，從而提升效能。若要將 Redis 設定為使用 Unix 通訊端，請將 `REDIS_HOST` 環境變數設為 Redis 通訊端的路徑，並將 `REDIS_PORT` 環境變數設為 `0`：

```env
REDIS_HOST=/run/redis/redis.sock
REDIS_PORT=0
```

<a name="phpredis-serialization"></a>
#### PhpRedis 序列化與壓縮

PhpRedis 擴充功能也可以設定為使用多種序列化器與壓縮演算法。這些演算法可透過 Redis 設定的 `options` 陣列進行設定：

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
        'serializer' => Redis::SERIALIZER_MSGPACK,
        'compression' => Redis::COMPRESSION_LZ4,
    ],

    // ...
],
```

目前支援的序列化器包括：`Redis::SERIALIZER_NONE`（預設）、`Redis::SERIALIZER_PHP`、`Redis::SERIALIZER_JSON`、`Redis::SERIALIZER_IGBINARY` 與 `Redis::SERIALIZER_MSGPACK`。

目前支援的壓縮演算法包括：`Redis::COMPRESSION_NONE`（預設）、`Redis::COMPRESSION_LZF`、`Redis::COMPRESSION_ZSTD` 與 `Redis::COMPRESSION_LZ4`。

<a name="interacting-with-redis"></a>
## 與 Redis 互動

您可以透過在 `Redis` [門面](/docs/{{version}}/facades)上呼叫各種方法來與 Redis 互動。`Redis` 門面支援動態方法，也就是您可以在門面上呼叫任何 [Redis 指令](https://redis.io/commands)，而該指令會直接傳遞給 Redis。在此範例中，我們將在 `Redis` 門面上呼叫 `get` 方法，藉此呼叫 Redis 的 `GET` 指令：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Redis;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function show(string $id): View
    {
        return view('user.profile', [
            'user' => Redis::get('user:profile:'.$id)
        ]);
    }
}
```

如上所述，您可以在 `Redis` 門面上呼叫任何 Redis 指令。Laravel 使用魔術方法將指令傳遞到 Redis 伺服器。如果 Redis 指令需要引數，您應該將這些引數傳遞給門面上對應的方法：

```php
use Illuminate\Support\Facades\Redis;

Redis::set('name', 'Taylor');

$values = Redis::lrange('names', 5, 10);
```

或者，您可以使用 `Redis` 門面的 `command` 方法將指令傳遞到伺服器，該方法接受指令名稱作為第一個引數，並接受值的陣列作為第二個引數：

```php
$values = Redis::command('lrange', ['name', 5, 10]);
```

<a name="using-multiple-redis-connections"></a>
#### 使用多個 Redis 連線

應用程式的 `config/database.php` 設定檔可讓您定義多個 Redis 連線／伺服器。您可以透過 `Redis` 門面的 `connection` 方法取得指定 Redis 連線：

```php
$redis = Redis::connection('connection-name');
```

若要取得預設 Redis 連線的執行個體，您可以呼叫 `connection` 方法而不傳入任何其他引數：

```php
$redis = Redis::connection();
```

<a name="transactions"></a>
### 交易

`Redis` 門面的 `transaction` 方法為 Redis 原生的 `MULTI` 與 `EXEC` 指令提供了便利的包裝。`transaction` 方法接受閉包作為其唯一引數。此閉包會收到 Redis 連線執行個體，並可向此執行個體發出任何指令。在閉包內發出的所有 Redis 指令，都會在單一原子交易中執行：

```php
use Redis;
use Illuminate\Support\Facades;

Facades\Redis::transaction(function (Redis $redis) {
    $redis->incr('user_visits', 1);
    $redis->incr('total_visits', 1);
});
```

> [!WARNING]
> 定義 Redis 交易時，您無法從 Redis 連線擷取任何值。請記住，您的交易會作為單一的原子操作執行，而且在整個閉包完成其指令的執行之前，該操作不會執行。

#### Lua 指令碼

`eval` 方法提供了另一種在單一原子操作中執行多個 Redis 指令的方式。不過，`eval` 方法的優點是可以在該操作期間與 Redis 鍵值互動並檢視它們。Redis 指令碼是以 [Lua 程式語言](https://www.lua.org)撰寫。

`eval` 方法一開始可能有點嚇人，但我們會探討一個基本範例來打破僵局。`eval` 方法預期接受數個引數。首先，您應該將 Lua 指令碼（以字串形式）傳遞給該方法。其次，您應該傳遞該指令碼所互動的鍵數量（以整數形式）。第三，您應該傳遞這些鍵的名稱。最後，您可以傳遞指令碼內需要存取的任何其他額外引數。

在此範例中，我們會遞增一個計數器、檢視其新值，並在第一個計數器的值大於五時遞增第二個計數器。最後，我們將傳回第一個計數器的值：

```php
$value = Redis::eval(<<<'LUA'
    local counter = redis.call("incr", KEYS[1])

    if counter > 5 then
        redis.call("incr", KEYS[2])
    end

    return counter
LUA, 2, 'first-counter', 'second-counter');
```

> [!NOTE]
> 請參閱 [Redis 說明文件](https://redis.io/commands/eval)以取得有關 Redis 指令碼的更多資訊。

<a name="pipelining-commands"></a>
### 管線化指令

有時您可能需要執行數十個 Redis 指令。與其為每個指令對 Redis 伺服器進行一次網路往返，您可以使用 `pipeline` 方法。`pipeline` 方法接受一個引數：一個會收到 Redis 執行個體的閉包。您可以向此 Redis 執行個體發出所有指令，而它們會同時傳送到 Redis 伺服器，以減少對伺服器的網路往返。這些指令仍會依照發出的順序執行：

```php
use Redis;
use Illuminate\Support\Facades;

Facades\Redis::pipeline(function (Redis $pipe) {
    for ($i = 0; $i < 1000; $i++) {
        $pipe->set("key:$i", $i);
    }
});
```

<a name="pubsub"></a>
## 發布 / 訂閱

Laravel 為 Redis 的 `publish` 與 `subscribe` 指令提供了便利的介面。這些 Redis 指令可讓您監聽指定「頻道」上的訊息。您可以從另一個應用程式，甚至使用另一種程式語言，將訊息發布到該頻道，從而輕鬆地在應用程式與處理程序之間進行通訊。

首先，讓我們使用 `subscribe` 方法設定頻道監聽器。我們會將此方法呼叫放在 [Artisan 指令](/docs/{{version}}/artisan)中，因為呼叫 `subscribe` 方法會啟動一個長時間執行的處理程序：

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Redis;

class RedisSubscribe extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'redis:subscribe';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Subscribe to a Redis channel';

    /**
     * Execute the console command.
     */
    public function handle(): void
    {
        Redis::subscribe(['test-channel'], function (string $message) {
            echo $message;
        });
    }
}
```

現在，我們可以使用 `publish` 方法將訊息發布到頻道：

```php
use Illuminate\Support\Facades\Redis;

Route::get('/publish', function () {
    // ...

    Redis::publish('test-channel', json_encode([
        'name' => 'Adam Wathan'
    ]));
});
```

<a name="wildcard-subscriptions"></a>
#### 萬用字元訂閱

使用 `psubscribe` 方法，您可以訂閱萬用字元頻道，這在擷取所有頻道上的所有訊息時可能很有用。頻道名稱會作為第二個引數傳遞給提供的閉包：

```php
Redis::psubscribe(['*'], function (string $message, string $channel) {
    echo $message;
});

Redis::psubscribe(['users.*'], function (string $message, string $channel) {
    echo $message;
});
```
