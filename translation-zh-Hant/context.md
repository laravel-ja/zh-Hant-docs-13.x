# 情境

- [簡介](#introduction)
    - [運作方式](#how-it-works)
- [擷取情境](#capturing-context)
    - [堆疊](#stacks)
- [取得情境](#retrieving-context)
    - [判斷項目是否存在](#determining-item-existence)
- [移除情境](#removing-context)
- [隱藏情境](#hidden-context)
- [事件](#events)
    - [脫水](#dehydrating)
    - [已填入](#hydrated)

<a name="introduction"></a>
## 簡介

Laravel 的「情境」功能可讓您在應用程式內執行的請求、任務與指令中擷取、取得並分享資訊。這些擷取到的資訊也會包含在應用程式寫入的日誌中，讓您更深入瞭解日誌項目寫入前所發生的周圍程式碼執行歷史，並能追蹤整個分散式系統中的執行流程。

<a name="how-it-works"></a>
### 運作方式

理解 Laravel 情境功能的最佳方式，就是透過內建的日誌功能實際觀察其運作。開始使用時，您可以使用 `Context` 門面[將資訊加入情境](#capturing-context)。在此範例中，我們會使用[中介層](/docs/{{version}}/middleware)，在每個傳入的請求中將請求 URL 與唯一的追蹤 ID 加入情境：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AddContext
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        Context::add('url', $request->url());
        Context::add('trace_id', Str::uuid()->toString());

        return $next($request);
    }
}
```

加入情境的資訊會自動以中繼資料的形式，附加到整個請求期間所寫入的任何[日誌項目](/docs/{{version}}/logging)中。將情境以中繼資料的形式附加，可讓傳遞至個別日誌項目的資訊，與透過 `Context` 分享的資訊區分開來。例如，假設我們寫入以下日誌項目：

```php
Log::info('User authenticated.', ['auth_id' => Auth::id()]);
```

寫入的日誌將包含傳遞至日誌項目的 `auth_id`，但也會包含情境的 `url` 與 `trace_id` 作為中繼資料：

```text
User authenticated. {"auth_id":27} {"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}
```

加入情境的資訊也會提供給派送至佇列的任務使用。例如，假設我們在將某些資訊加入情境後，將 `ProcessPodcast` 任務派送至佇列：

```php
// In our middleware...
Context::add('url', $request->url());
Context::add('trace_id', Str::uuid()->toString());

// In our controller...
ProcessPodcast::dispatch($podcast);
```

當任務被派送時，目前儲存在情境中的任何資訊都會被擷取並與該任務分享。接著，在任務執行期間，擷取到的資訊會重新填入目前的情境中。因此，如果任務的 handle 方法要寫入日誌：

```php
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        Log::info('Processing podcast.', [
            'podcast_id' => $this->podcast->id,
        ]);

        // ...
    }
}
```

產生的日誌項目將包含最初派送該任務的請求期間所加入情境的資訊：

```text
Processing podcast. {"podcast_id":95} {"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}
```

雖然我們著重於 Laravel 情境與內建日誌相關的功能，但以下說明文件將展示情境如何讓您在 HTTP 請求／佇列任務的邊界之間分享資訊，甚至如何加入不會隨日誌項目寫入的[隱藏情境資料](#hidden-context)。

<a name="capturing-context"></a>
## 擷取情境

您可以使用 `Context` 門面的 `add` 方法，將資訊儲存在目前的情境中：

```php
use Illuminate\Support\Facades\Context;

Context::add('key', 'value');
```

若要一次加入多個項目，您可以傳遞關聯式陣列給 `add` 方法：

```php
Context::add([
    'first_key' => 'value',
    'second_key' => 'value',
]);
```

`add` 方法會覆寫任何具有相同鍵的現有值。如果您只想在鍵尚未存在時才將資訊加入情境，可以使用 `addIf` 方法：

```php
Context::add('key', 'first');

Context::get('key');
// "first"

Context::addIf('key', 'second');

Context::get('key');
// "first"
```

情境也提供了方便的方法來遞增或遞減指定的鍵。這兩個方法都至少接受一個引數：要追蹤的鍵。您可以提供第二個引數，指定該鍵要遞增或遞減的數量：

```php
Context::increment('records_added');
Context::increment('records_added', 5);

Context::decrement('records_added');
Context::decrement('records_added', 5);
```

<a name="conditional-context"></a>
#### 條件式情境

`when` 方法可用來依據指定條件將資料加入情境。若指定條件的求值結果為 `true`，就會叫用提供給 `when` 方法的第一個閉包；若條件的求值結果為 `false`，則會叫用第二個閉包：

```php
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Context;

Context::when(
    Auth::user()->isAdmin(),
    fn ($context) => $context->add('permissions', Auth::user()->permissions),
    fn ($context) => $context->add('permissions', []),
);
```

<a name="scoped-context"></a>
#### 限定範圍的情境

`scope` 方法提供了一種方式，可在指定的回呼執行期間暫時修改情境，並在回呼執行完成後將情境還原至原始狀態。此外，您也可以在閉包執行期間，傳入應合併至情境的額外資料（作為第二與第三個引數）。

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\Log;

Context::add('trace_id', 'abc-999');
Context::addHidden('user_id', 123);

Context::scope(
    function () {
        Context::add('action', 'adding_friend');

        $userId = Context::getHidden('user_id');

        Log::debug("Adding user [{$userId}] to friends list.");
        // Adding user [987] to friends list.  {"trace_id":"abc-999","user_name":"taylor_otwell","action":"adding_friend"}
    },
    data: ['user_name' => 'taylor_otwell'],
    hidden: ['user_id' => 987],
);

Context::all();
// [
//     'trace_id' => 'abc-999',
// ]

Context::allHidden();
// [
//     'user_id' => 123,
// ]
```

> [!WARNING]
> 若情境內的物件在限定範圍的閉包中被修改，該變更將反映在範圍之外。

<a name="stacks"></a>
### 堆疊

情境提供了建立「堆疊」的能力；堆疊是依加入順序儲存資料的清單。您可以叫用 `push` 方法來將資訊加入堆疊：

```php
use Illuminate\Support\Facades\Context;

Context::push('breadcrumbs', 'first_value');

Context::push('breadcrumbs', 'second_value', 'third_value');

Context::get('breadcrumbs');
// [
//     'first_value',
//     'second_value',
//     'third_value',
// ]
```

堆疊可用於擷取請求的歷史資訊，例如在整個應用程式中發生的事件。舉例來說，您可以建立事件監聽器，在每次執行查詢時推入堆疊，並以元組擷取查詢 SQL 與持續時間：

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\DB;

// In AppServiceProvider.php...
DB::listen(function ($event) {
    Context::push('queries', [$event->time, $event->sql]);
});
```

您可以使用 `stackContains` 與 `hiddenStackContains` 方法，判斷某個值是否在堆疊中：

```php
if (Context::stackContains('breadcrumbs', 'first_value')) {
    //
}

if (Context::hiddenStackContains('secrets', 'first_value')) {
    //
}
```

`stackContains` 與 `hiddenStackContains` 方法也接受閉包作為第二個引數，讓您能更精細地控制值的比較運算：

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;

return Context::stackContains('breadcrumbs', function ($value) {
    return Str::startsWith($value, 'query_');
});
```

<a name="retrieving-context"></a>
## 取得情境

您可以使用 `Context` 門面的 `get` 方法，從情境中取得資訊：

```php
use Illuminate\Support\Facades\Context;

$value = Context::get('key');
```

`only` 與 `except` 方法可用來取得情境中資訊的子集：

```php
$data = Context::only(['first_key', 'second_key']);

$data = Context::except(['first_key']);
```

`pull` 方法可用來從情境中取得資訊，並立即將其從情境中移除：

```php
$value = Context::pull('key');
```

如果情境資料儲存在[堆疊](#stacks)中，您可以使用 `pop` 方法將項目從堆疊彈出：

```php
Context::push('breadcrumbs', 'first_value', 'second_value');

Context::pop('breadcrumbs');
// second_value

Context::get('breadcrumbs');
// ['first_value']
```

`remember` 與 `rememberHidden` 方法可用來從情境中取得資訊；若所要求的資訊不存在，則會將情境值設為指定閉包傳回的值：

```php
$permissions = Context::remember(
    'user-permissions',
    fn () => $user->permissions,
);
```

如果您想取得情境中儲存的所有資訊，可以叫用 `all` 方法：

```php
$data = Context::all();
```

<a name="determining-item-existence"></a>
### 判斷項目是否存在

您可以使用 `has` 與 `missing` 方法，判斷情境中是否針對指定鍵儲存了任何值：

```php
use Illuminate\Support\Facades\Context;

if (Context::has('key')) {
    // ...
}

if (Context::missing('key')) {
    // ...
}
```

無論儲存的值為何，`has` 方法都會傳回 `true`。因此舉例來說，值為 `null` 的鍵會被視為存在：

```php
Context::add('key', null);

Context::has('key');
// true
```

<a name="removing-context"></a>
## 移除情境

`forget` 方法可用來從目前的情境中移除鍵及其值：

```php
use Illuminate\Support\Facades\Context;

Context::add(['first_key' => 1, 'second_key' => 2]);

Context::forget('first_key');

Context::all();

// ['second_key' => 2]
```

您可以提供陣列給 `forget` 方法，一次移除多個鍵：

```php
Context::forget(['first_key', 'second_key']);
```

<a name="hidden-context"></a>
## 隱藏情境

情境提供了儲存「隱藏」資料的能力。這些隱藏資訊不會附加至日誌，也無法透過上述的資料取得方法存取。情境提供了一組不同的方法來與隱藏的情境資訊互動：

```php
use Illuminate\Support\Facades\Context;

Context::addHidden('key', 'value');

Context::getHidden('key');
// 'value'

Context::get('key');
// null
```

這些「隱藏」方法的功能與上述非隱藏方法相對應：

```php
Context::addHidden(/* ... */);
Context::addHiddenIf(/* ... */);
Context::pushHidden(/* ... */);
Context::getHidden(/* ... */);
Context::pullHidden(/* ... */);
Context::popHidden(/* ... */);
Context::onlyHidden(/* ... */);
Context::exceptHidden(/* ... */);
Context::allHidden(/* ... */);
Context::hasHidden(/* ... */);
Context::missingHidden(/* ... */);
Context::forgetHidden(/* ... */);
```

<a name="events"></a>
## 事件

情境會派送兩個事件，讓您可以掛接至情境的填入與脫水程序。

為了說明這些事件可以如何使用，假設您在應用程式的某個中介層中，依據傳入 HTTP 請求的 `Accept-Language` 標頭設定 `app.locale` 設定值。情境的事件讓您可以在請求期間擷取這個值，並在佇列上還原它，確保在佇列上傳送的通知具有正確的 `app.locale` 值。我們可以使用情境的事件與[隱藏](#hidden-context)資料來達成這一點，以下說明文件將加以展示。

<a name="dehydrating"></a>
### 脫水

每當任務被派送至佇列時，情境中的資料會被「脫水」，並與任務的酬載一起擷取。`Context::dehydrating` 方法可讓您註冊一個閉包，該閉包會在脫水程序期間被叫用。在此閉包內，您可以變更將與該佇列任務分享的資料。

一般而言，您應該在應用程式 `AppServiceProvider` 類別的 `boot` 方法中註冊 `dehydrating` 回呼：

```php
use Illuminate\Log\Context\Repository;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Context;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Context::dehydrating(function (Repository $context) {
        $context->addHidden('locale', Config::get('app.locale'));
    });
}
```

> [!NOTE]
> 您不應在 `dehydrating` 回呼中使用 `Context` 門面，因為那會變更目前處理程序的情境。請確保只變更傳遞給該回呼的儲存庫。

<a name="hydrated"></a>
### 已填入

每當佇列任務在佇列上開始執行時，任何與該任務分享的情境都會被「填入」回目前的情境。`Context::hydrated` 方法可讓您註冊一個閉包，該閉包會在填入程序期間被叫用。

一般而言，您應該在應用程式 `AppServiceProvider` 類別的 `boot` 方法中註冊 `hydrated` 回呼：

```php
use Illuminate\Log\Context\Repository;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Context;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Context::hydrated(function (Repository $context) {
        if ($context->hasHidden('locale')) {
            Config::set('app.locale', $context->getHidden('locale'));
        }
    });
}
```

> [!NOTE]
> 您不應在 `hydrated` 回呼中使用 `Context` 門面，而應確保只變更傳遞給該回呼的儲存庫。
