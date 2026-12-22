# HTTP 回應

- [建立回應](#creating-responses)
    - [將標頭附加至回應](#attaching-headers-to-responses)
    - [將 Cookie 附加至回應](#attaching-cookies-to-responses)
    - [Cookie 與加密](#cookies-and-encryption)
- [重新導向](#redirects)
    - [重新導向至具名路由](#redirecting-named-routes)
    - [重新導向至控制器動作](#redirecting-controller-actions)
    - [重新導向至外部網域](#redirecting-external-domains)
    - [重新導向並閃存工作階段資料](#redirecting-with-flashed-session-data)
- [其他回應類型](#other-response-types)
    - [視圖回應](#view-responses)
    - [JSON 回應](#json-responses)
    - [Markdown 回應](#markdown-responses)
    - [檔案下載](#file-downloads)
    - [檔案回應](#file-responses)
- [串流回應](#streamed-responses)
    - [取用串流回應](#consuming-streamed-responses)
    - [串流 JSON 回應](#streamed-json-responses)
    - [事件串流（SSE）](#event-streams)
    - [串流下載](#streamed-downloads)
- [回應巨集](#response-macros)

<a name="creating-responses"></a>
## 建立回應

<a name="strings-arrays"></a>
#### 字串與陣列

所有路由與控制器都應該傳回回應，以便送回使用者的瀏覽器。Laravel 提供了幾種不同的方式來傳回回應。最基本的回應是從路由或控制器傳回字串。框架會自動將字串轉換為完整的 HTTP 回應：

```php
Route::get('/', function () {
    return 'Hello World';
});
```

除了從路由與控制器傳回字串之外，您也可以傳回陣列。框架會自動將陣列轉換為 JSON 回應：

```php
Route::get('/', function () {
    return [1, 2, 3];
});
```

> [!NOTE]
> 您是否知道也可以從路由或控制器傳回 [Eloquent 集合](/docs/{{version}}/eloquent-collections)？它們會自動轉換為 JSON。試試看吧！

<a name="response-objects"></a>
#### 回應物件

通常，您不會只從路由動作傳回簡單的字串或陣列。相反地，您會傳回完整的 `Illuminate\Http\Response` 執行個體或[視圖](/docs/{{version}}/views)。

傳回完整的 `Response` 執行個體可讓您自訂回應的 HTTP 狀態碼與標頭。`Response` 執行個體繼承自 `Symfony\Component\HttpFoundation\Response` 類別，該類別提供各種方法來建構 HTTP 回應：

```php
Route::get('/home', function () {
    return response('Hello World', 200)
        ->header('Content-Type', 'text/plain');
});
```

<a name="eloquent-models-and-collections"></a>
#### Eloquent 模型與集合

您也可以直接從路由與控制器傳回 [Eloquent ORM](/docs/{{version}}/eloquent) 模型與集合。這麼做時，Laravel 會自動將模型與集合轉換為 JSON 回應，同時尊重模型的[隱藏屬性](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json)：

```php
use App\Models\User;

Route::get('/user/{user}', function (User $user) {
    return $user;
});
```

<a name="attaching-headers-to-responses"></a>
### 將標頭附加至回應

請記住，大多數回應方法都是可串接的，讓您能夠以流暢的方式建構回應執行個體。例如，您可以使用 `header` 方法，在將回應傳回給使用者之前，為回應加入一系列標頭：

```php
return response($content)
    ->header('Content-Type', $type)
    ->header('X-Header-One', 'Header Value')
    ->header('X-Header-Two', 'Header Value');
```

或者，您可以使用 `withHeaders` 方法，指定要加入回應的標頭陣列：

```php
return response($content)
    ->withHeaders([
        'Content-Type' => $type,
        'X-Header-One' => 'Header Value',
        'X-Header-Two' => 'Header Value',
    ]);
```

您可以使用 `withoutHeader` 方法，從傳出的回應中移除特定的標頭：

```php
return response($content)->withoutHeader('X-Debug');

return response($content)->withoutHeader(['X-Debug', 'X-Powered-By']);
```

<a name="cache-control-middleware"></a>
#### 快取控制中介層

Laravel 包含一個 `cache.headers` 中介層，可用於快速為一組路由設定 `Cache-Control` 標頭。指令應以對應的快取控制指令的「蛇形命名法」（snake case）等價形式提供，並以分號分隔。若在指令清單中指定 `etag`，回應內容的 xxh128 雜湊會自動設定為 ETag 識別碼：

```php
Route::middleware('cache.headers:public;max_age=30;s_maxage=300;stale_while_revalidate=600;etag')->group(function () {
    Route::get('/privacy', function () {
        // ...
    });

    Route::get('/terms', function () {
        // ...
    });
});
```

<a name="attaching-cookies-to-responses"></a>
### 將 Cookie 附加至回應

您可以使用 `cookie` 方法，將 Cookie 附加到傳出的 `Illuminate\Http\Response` 執行個體。您應該將名稱、值，以及該 Cookie 應視為有效的分鐘數，傳遞給此方法：

```php
return response('Hello World')->cookie(
    'name', 'value', $minutes
);
```

`cookie` 方法也接受一些較少使用的其他引數。一般而言，這些引數的目的與意義，與提供給 PHP 原生 [setcookie](https://secure.php.net/manual/en/function.setcookie.php) 方法的引數相同：

```php
return response('Hello World')->cookie(
    'name', 'value', $minutes, $path, $domain, $secure, $httpOnly
);
```

如果您想要確保 Cookie 會隨傳出的回應一起傳送，但您尚未擁有該回應的執行個體，您可以使用 `Cookie` 門面來為 Cookie「排入佇列」，以便在回應傳送時將其附加。`queue` 方法接受建立 Cookie 執行個體所需的引數。這些 Cookie 會在傳出的回應傳送給瀏覽器之前附加到該回應：

```php
use Illuminate\Support\Facades\Cookie;

Cookie::queue('name', 'value', $minutes);
```

<a name="generating-cookie-instances"></a>
#### 產生 Cookie 執行個體

如果您想要產生一個稍後可附加到回應執行個體的 `Symfony\Component\HttpFoundation\Cookie` 執行個體，您可以使用全域的 `cookie` 輔助函式。除非將此 Cookie 附加到回應執行個體，否則它不會傳回給用戶端：

```php
$cookie = cookie('name', 'value', $minutes);

return response('Hello World')->cookie($cookie);
```

<a name="expiring-cookies-early"></a>
#### 提早讓 Cookie 過期

您可以透過傳出回應的 `withoutCookie` 或 `withoutCookies` 方法，讓 Cookie 過期以將其移除：

```php
return response('Hello World')->withoutCookie('name');

return response('Hello World')->withoutCookies([
    'name',
    'email',
    'preferences',
]);
```

如果您尚未擁有傳出回應的執行個體，您可以使用 `Cookie` 門面的 `expire` 方法來讓 Cookie 過期：

```php
Cookie::expire('name');
```

<a name="cookies-and-encryption"></a>
### Cookie 與加密

根據預設，得益於 `Illuminate\Cookie\Middleware\EncryptCookies` 中介層，Laravel 產生的所有 Cookie 都會加密並簽章，因此用戶端無法修改或讀取它們。如果您想要停用應用程式所產生部分 Cookie 的加密，您可以在應用程式的 `bootstrap/app.php` 檔案中使用 `encryptCookies` 方法：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->encryptCookies(except: [
        'cookie_name',
    ]);
})
```

> [!NOTE]
> 一般而言，絕不應停用 Cookie 加密，因為這會使您的 Cookie 面臨用戶端資料外洩與遭竄改的潛在風險。

<a name="redirects"></a>
## 重新導向

重新導向回應是 `Illuminate\Http\RedirectResponse` 類別的執行個體，並包含將使用者重新導向至另一個 URL 所需的適當標頭。有幾種方式可以產生 `RedirectResponse` 執行個體。最簡單的方法是使用全域的 `redirect` 輔助函式：

```php
Route::get('/dashboard', function () {
    return redirect('/home/dashboard');
});
```

有時您可能希望將使用者重新導向回他們先前的位置，例如提交的表單無效時。您可以使用全域的 `back` 輔助函式來達成。由於此功能使用[工作階段](/docs/{{version}}/session)，請確保呼叫 `back` 函式的路由使用 `web` 中介層群組：

```php
Route::post('/user/profile', function () {
    // Validate the request...

    return back()->withInput();
});
```

<a name="redirecting-named-routes"></a>
### 重新導向至具名路由

當您呼叫 `redirect` 輔助函式而不傳遞任何參數時，會傳回 `Illuminate\Routing\Redirector` 的執行個體，讓您可以在 `Redirector` 執行個體上呼叫任何方法。例如，若要產生指向具名路由的 `RedirectResponse`，您可以使用 `route` 方法：

```php
return redirect()->route('login');
```

如果您的路由有參數，您可以將它們作為第二個引數傳遞給 `route` 方法：

```php
// For a route with the following URI: /profile/{id}

return redirect()->route('profile', ['id' => 1]);
```

<a name="populating-parameters-via-eloquent-models"></a>
#### 透過 Eloquent 模型填入參數

如果您要重新導向至具有「ID」參數的路由，而該參數由 Eloquent 模型填入，您可以傳遞模型本身。ID 會自動擷取出來：

```php
// For a route with the following URI: /profile/{id}

return redirect()->route('profile', [$user]);
```

如果您想要自訂放入路由參數中的值，您可以在路由參數定義（`/profile/{id:slug}`）中指定欄位，或者覆寫 Eloquent 模型上的 `getRouteKey` 方法：

```php
/**
 * Get the value of the model's route key.
 */
public function getRouteKey(): mixed
{
    return $this->slug;
}
```

<a name="redirecting-controller-actions"></a>
### 重新導向至控制器動作

您也可以產生指向[控制器動作](/docs/{{version}}/controllers)的重新導向。若要這麼做，請將控制器與動作名稱傳遞給 `action` 方法：

```php
use App\Http\Controllers\UserController;

return redirect()->action([UserController::class, 'index']);
```

如果您的控制器路由需要參數，您可以將它們作為第二個引數傳遞給 `action` 方法：

```php
return redirect()->action(
    [UserController::class, 'profile'], ['id' => 1]
);
```

<a name="redirecting-external-domains"></a>
### 重新導向至外部網域

有時您可能需要重新導向至應用程式之外的網域。您可以呼叫 `away` 方法來達成，該方法會建立 `RedirectResponse`，而不進行任何額外的 URL 編碼、驗證或確認：

```php
return redirect()->away('https://www.google.com');
```

<a name="redirecting-with-flashed-session-data"></a>
### 重新導向並閃存工作階段資料

重新導向至新的 URL 與[將資料閃存到工作階段](/docs/{{version}}/session#flash-data)通常會同時進行。通常，這是在您成功執行動作後，將成功訊息閃存到工作階段時所做的。為方便起見，您可以在單一且流暢的方法鏈中建立 `RedirectResponse` 執行個體並將資料閃存到工作階段：

```php
Route::post('/user/profile', function () {
    // ...

    return redirect('/dashboard')->with('status', 'Profile updated!');
});
```

使用者被重新導向後，您可以顯示來自[工作階段](/docs/{{version}}/session)的閃存訊息。例如，使用 [Blade 語法](/docs/{{version}}/blade)：

```blade
@if (session('status'))
    <div class="alert alert-success">
        {{ session('status') }}
    </div>
@endif
```

<a name="redirecting-with-input"></a>
#### 重新導向並附上輸入

您可以使用 `RedirectResponse` 執行個體提供的 `withInput` 方法，在將使用者重新導向至新位置之前，將目前請求的輸入資料閃存到工作階段。這通常是在使用者遇到驗證錯誤時所做的處理。輸入閃存到工作階段後，您可以在下一個請求期間輕鬆地[擷取它](/docs/{{version}}/requests#retrieving-old-input)，以重新填入表單：

```php
return back()->withInput();
```

<a name="other-response-types"></a>
## 其他回應類型

`response` 輔助函式可用於產生其他類型的回應執行個體。當呼叫 `response` 輔助函式而不傳遞任何引數時，會傳回 `Illuminate\Contracts\Routing\ResponseFactory` [契約](/docs/{{version}}/contracts)的實作。此契約提供幾個有助於產生回應的方法。

<a name="view-responses"></a>
### 視圖回應

如果您需要控制回應的狀態與標頭，同時也需要傳回[視圖](/docs/{{version}}/views)作為回應的內容，您應該使用 `view` 方法：

```php
return response()
    ->view('hello', $data, 200)
    ->header('Content-Type', $type);
```

當然，如果您不需要傳遞自訂的 HTTP 狀態碼或自訂標頭，您可以使用全域的 `view` 輔助函式。

<a name="json-responses"></a>
### JSON 回應

`json` 方法會自動將 `Content-Type` 標頭設定為 `application/json`，並使用 PHP 的 `json_encode` 函式將指定的陣列轉換為 JSON：

```php
return response()->json([
    'name' => 'Abigail',
    'state' => 'CA',
]);
```

如果您想要建立 JSONP 回應，您可以將 `json` 方法與 `withCallback` 方法搭配使用：

```php
return response()
    ->json(['name' => 'Abigail', 'state' => 'CA'])
    ->withCallback($request->input('callback'));
```

<a name="markdown-responses"></a>
### Markdown 回應

`markdown` 方法可用於傳回 Markdown 內容，並將 `Content-Type` 標頭設定為 `text/markdown`：

```php
return response()->markdown("# Hello\n\nWorld");
```

您可以將自訂的 HTTP 狀態碼與額外標頭的陣列作為第二與第三個引數傳遞：

```php
return response()->markdown('# Not Found', 404, ['X-Custom-Header' => 'Value']);
```

<a name="file-downloads"></a>
### 檔案下載

`download` 方法可用於產生回應，強制使用者的瀏覽器下載指定路徑的檔案。`download` 方法接受檔案名稱作為方法的第二個引數，這會決定下載檔案的使用者所看到的名稱。最後，您可以將 HTTP 標頭的陣列作為第三個引數傳遞給該方法：

```php
return response()->download($pathToFile);

return response()->download($pathToFile, $name, $headers);
```

> [!WARNING]
> 管理檔案下載的 Symfony HttpFoundation 要求被下載的檔案必須具有 ASCII 檔名。

<a name="file-responses"></a>
### 檔案回應

`file` 方法可用於直接在使用者的瀏覽器中顯示檔案（例如圖片或 PDF），而不是啟動下載。此方法接受檔案的絕對路徑作為第一個引數，以及標頭的陣列作為第二個引數：

```php
return response()->file($pathToFile);

return response()->file($pathToFile, $headers);
```

<a name="streamed-responses"></a>
## 串流回應

透過在資料產生時將其串流至用戶端，您可以大幅減少記憶體使用量並提升效能，尤其是對於非常大型的回應。串流回應讓用戶端能在伺服器完成傳送資料之前就開始處理資料：

```php
Route::get('/stream', function () {
    return response()->stream(function (): void {
        foreach (['developer', 'admin'] as $string) {
            echo $string;
            ob_flush();
            flush();
            sleep(2); // Simulate delay between chunks...
        }
    }, 200, ['X-Accel-Buffering' => 'no']);
});
```

為方便起見，如果您提供給 `stream` 方法的閉包傳回 [Generator](https://www.php.net/manual/en/language.generators.overview.php)，Laravel 會在產生器傳回的字串之間自動清除輸出緩衝區，並停用 Nginx 的輸出緩衝：

```php
Route::post('/chat', function () {
    return response()->stream(function (): Generator {
        $stream = OpenAI::client()->chat()->createStreamed(...);

        foreach ($stream as $response) {
            yield $response->choices[0];
        }
    });
});
```

<a name="consuming-streamed-responses"></a>
### 取用串流回應

串流回應可以使用 Laravel 的 `stream` npm 套件來取用，該套件提供便利的 API 來與 Laravel 回應串流及事件串流互動。若要開始使用，請安裝 `@laravel/stream-react`、`@laravel/stream-vue` 或 `@laravel/stream-svelte` 套件：

```shell tab=React
npm install @laravel/stream-react
```

```shell tab=Vue
npm install @laravel/stream-vue
```

```shell tab=Svelte
npm install @laravel/stream-svelte
```

接著，可以使用 `useStream` 來取用事件串流。在提供您的串流 URL 後，當內容從您的 Laravel 應用程式傳回時，該 hook 會以串接的回應自動更新 `data`：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, isFetching, isStreaming, send } = useStream("chat");

    const sendMessage = () => {
        send({
            message: `Current timestamp: ${Date.now()}`,
        });
    };

    return (
        <div>
            <div>{data}</div>
            {isFetching && <div>Connecting...</div>}
            {isStreaming && <div>Generating...</div>}
            <button onClick={sendMessage}>Send Message</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data, isFetching, isStreaming, send } = useStream("chat");

const sendMessage = () => {
    send({
        message: `Current timestamp: ${Date.now()}`,
    });
};
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <div v-if="isFetching">Connecting...</div>
        <div v-if="isStreaming">Generating...</div>
        <button @click="sendMessage">Send Message</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat");

const sendMessage = () => {
    stream.send({
        message: `Current timestamp: ${Date.now()}`,
    });
};
</script>

<div>
    <div>{$stream.data}</div>
    {#if $stream.isFetching}
        <div>Connecting...</div>
    {/if}
    {#if $stream.isStreaming}
        <div>Generating...</div>
    {/if}
    <button onclick={sendMessage}>Send Message</button>
</div>
```

透過 `send` 將資料傳回串流時，會在傳送新資料之前取消對串流的作用中連線。所有請求都會以 JSON `POST` 請求傳送。

> [!WARNING]
> 由於 `useStream` hook 會向您的應用程式發出 `POST` 請求，因此需要有效的 CSRF 權杖。提供 CSRF 權杖最簡單的方式，是[在應用程式版面配置的 head 中透過 meta 標籤加入它](/docs/{{version}}/csrf#csrf-x-csrf-token)。

提供給 `useStream` 的第二個引數是一個選項物件，您可以用來自訂串流的取用行為。此物件的預設值如下所示：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data } = useStream("chat", {
        id: undefined,
        initialInput: undefined,
        headers: undefined,
        csrfToken: undefined,
        onResponse: (response: Response) => void,
        onData: (data: string) => void,
        onCancel: () => void,
        onFinish: () => void,
        onError: (error: Error) => void,
    });

    return <div>{data}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data } = useStream("chat", {
    id: undefined,
    initialInput: undefined,
    headers: undefined,
    csrfToken: undefined,
    onResponse: (response: Response) => void,
    onData: (data: string) => void,
    onCancel: () => void,
    onFinish: () => void,
    onError: (error: Error) => void,
});
</script>

<template>
    <div>{{ data }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat", {
    id: undefined,
    initialInput: undefined,
    headers: undefined,
    csrfToken: undefined,
    onResponse: (response) => {},
    onData: (data) => {},
    onCancel: () => {},
    onFinish: () => {},
    onError: (error) => {},
});
</script>

<div>{$stream.data}</div>
```

`onResponse` 會在串流成功傳回初始回應之後觸發，並將原始的 [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) 傳遞給回呼。`onData` 會在收到每個區塊時呼叫，並將目前的區塊傳遞給回呼。`onFinish` 會在串流完成時，以及在 fetch / read 循環期間擲出錯誤時呼叫。

根據預設，初始化時不會向串流發出請求。您可以使用 `initialInput` 選項，將初始酬載傳遞給串流：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data } = useStream("chat", {
        initialInput: {
            message: "Introduce yourself.",
        },
    });

    return <div>{data}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data } = useStream("chat", {
    initialInput: {
        message: "Introduce yourself.",
    },
});
</script>

<template>
    <div>{{ data }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat", {
    initialInput: {
        message: "Introduce yourself.",
    },
});
</script>

<div>{$stream.data}</div>
```

若要手動取消串流，您可以使用該 hook 傳回的 `cancel` 方法：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, cancel } = useStream("chat");

    return (
        <div>
            <div>{data}</div>
            <button onClick={cancel}>Cancel</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data, cancel } = useStream("chat");
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <button @click="cancel">Cancel</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat");
</script>

<div>
    <div>{$stream.data}</div>
    <button onclick={() => stream.cancel()}>Cancel</button>
</div>
```

每次使用 `useStream` hook 時，都會產生隨機的 `id` 來識別串流。此 ID 會透過 `X-STREAM-ID` 標頭隨每個請求傳回伺服器。當從多個元件取用相同的串流時，您可以提供自己的 `id` 來讀取和寫入該串流：

```tsx tab=React
// App.tsx
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, id } = useStream("chat");

    return (
        <div>
            <div>{data}</div>
            <StreamStatus id={id} />
        </div>
    );
}

// StreamStatus.tsx
import { useStream } from "@laravel/stream-react";

function StreamStatus({ id }) {
    const { isFetching, isStreaming } = useStream("chat", { id });

    return (
        <div>
            {isFetching && <div>Connecting...</div>}
            {isStreaming && <div>Generating...</div>}
        </div>
    );
}
```

```vue tab=Vue
<!-- App.vue -->
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";
import StreamStatus from "./StreamStatus.vue";

const { data, id } = useStream("chat");
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <StreamStatus :id="id" />
    </div>
</template>

<!-- StreamStatus.vue -->
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const props = defineProps<{
    id: string;
}>();

const { isFetching, isStreaming } = useStream("chat", { id: props.id });
</script>

<template>
    <div>
        <div v-if="isFetching">Connecting...</div>
        <div v-if="isStreaming">Generating...</div>
    </div>
</template>
```

```svelte tab=Svelte
<!-- App.svelte -->
<script>
import { useStream } from "@laravel/stream-svelte";
import StreamStatus from "./StreamStatus.svelte";

const stream = useStream("chat");
</script>

<div>
    <div>{$stream.data}</div>
    <StreamStatus id={stream.id} />
</div>

<!-- StreamStatus.svelte -->
<script>
import { useStream } from "@laravel/stream-svelte";

let { id } = $props();

const stream = useStream("chat", { id });
</script>

<div>
    {#if $stream.isFetching}
        <div>Connecting...</div>
    {/if}
    {#if $stream.isStreaming}
        <div>Generating...</div>
    {/if}
</div>
```

<a name="streamed-json-responses"></a>
### 串流 JSON 回應

如果您需要逐步串流 JSON 資料，您可以使用 `streamJson` 方法。此方法特別適用於需要以 JavaScript 能夠輕鬆解析的格式，逐步傳送給瀏覽器的大型資料集：

```php
use App\Models\User;

Route::get('/users.json', function () {
    return response()->streamJson([
        'users' => User::cursor(),
    ]);
});
```

`useJsonStream` hook 與 [useStream hook](#consuming-streamed-responses) 相同，不同之處在於它會在串流完成後，嘗試將資料解析為 JSON：

```tsx tab=React
import { useJsonStream } from "@laravel/stream-react";

type User = {
    id: number;
    name: string;
    email: string;
};

function App() {
    const { data, send } = useJsonStream<{ users: User[] }>("users");

    const loadUsers = () => {
        send({
            query: "taylor",
        });
    };

    return (
        <div>
            <ul>
                {data?.users.map((user) => (
                    <li>
                        {user.id}: {user.name}
                    </li>
                ))}
            </ul>
            <button onClick={loadUsers}>Load Users</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useJsonStream } from "@laravel/stream-vue";

type User = {
    id: number;
    name: string;
    email: string;
};

const { data, send } = useJsonStream<{ users: User[] }>("users");

const loadUsers = () => {
    send({
        query: "taylor",
    });
};
</script>

<template>
    <div>
        <ul>
            <li v-for="user in data?.users" :key="user.id">
                {{ user.id }}: {{ user.name }}
            </li>
        </ul>
        <button @click="loadUsers">Load Users</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useJsonStream } from "@laravel/stream-svelte";

const stream = useJsonStream("users");

const loadUsers = () => {
    stream.send({
        query: "taylor",
    });
};
</script>

<div>
    <ul>
        {#if $stream.data?.users}
            {#each $stream.data.users as user (user.id)}
                <li>{user.id}: {user.name}</li>
            {/each}
        {/if}
    </ul>
    <button onclick={loadUsers}>Load Users</button>
</div>
```

<a name="event-streams"></a>
### 事件串流（SSE）

`eventStream` 方法可用於傳回伺服器傳送事件（SSE）串流回應，其內容類型為 `text/event-stream`。`eventStream` 方法接受一個閉包，該閉包應在回應可用時將回應[讓出](https://www.php.net/manual/en/language.generators.overview.php)到串流中：

```php
Route::get('/chat', function () {
    return response()->eventStream(function () {
        $stream = OpenAI::client()->chat()->createStreamed(...);

        foreach ($stream as $response) {
            yield $response->choices[0];
        }
    });
});
```

如果您想要自訂事件的名稱，您可以讓出 `StreamedEvent` 類別的執行個體：

```php
use Illuminate\Http\StreamedEvent;

yield new StreamedEvent(
    event: 'update',
    data: $response->choices[0],
);
```

<a name="consuming-event-streams"></a>
#### 取用事件串流

事件串流可以使用 Laravel 的 `stream` npm 套件來取用，該套件提供便利的 API 來與 Laravel 事件串流互動。若要開始使用，請安裝 `@laravel/stream-react`、`@laravel/stream-vue` 或 `@laravel/stream-svelte` 套件：

```shell tab=React
npm install @laravel/stream-react
```

```shell tab=Vue
npm install @laravel/stream-vue
```

```shell tab=Svelte
npm install @laravel/stream-svelte
```

接著，可以使用 `useEventStream` 來取用事件串流。在提供您的串流 URL 後，當訊息從您的 Laravel 應用程式傳回時，該 hook 會以串接的回應自動更新 `message`：

```jsx tab=React
import { useEventStream } from "@laravel/stream-react";

function App() {
  const { message } = useEventStream("/chat");

  return <div>{message}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useEventStream } from "@laravel/stream-vue";

const { message } = useEventStream("/chat");
</script>

<template>
  <div>{{ message }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useEventStream } from "@laravel/stream-svelte";

const eventStream = useEventStream("/chat");
</script>

<div>{$eventStream.message}</div>
```

提供給 `useEventStream` 的第二個引數是一個選項物件，您可以用來自訂串流的取用行為。此物件的預設值如下所示：

```jsx tab=React
import { useEventStream } from "@laravel/stream-react";

function App() {
  const { message } = useEventStream("/stream", {
    eventName: "update",
    onMessage: (message) => {
      //
    },
    onError: (error) => {
      //
    },
    onComplete: () => {
      //
    },
    endSignal: "</stream>",
    glue: " ",
  });

  return <div>{message}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useEventStream } from "@laravel/stream-vue";

const { message } = useEventStream("/chat", {
  eventName: "update",
  onMessage: (message) => {
    // ...
  },
  onError: (error) => {
    // ...
  },
  onComplete: () => {
    // ...
  },
  endSignal: "</stream>",
  glue: " ",
});
</script>
```

```svelte tab=Svelte
<script>
import { useEventStream } from "@laravel/stream-svelte";

const eventStream = useEventStream("/chat", {
    eventName: "update",
    onMessage: (event) => {
        //
    },
    onError: (error) => {
        //
    },
    onComplete: () => {
        //
    },
    endSignal: "</stream>",
    glue: " ",
    replace: false,
});
</script>
```

事件串流也可以由應用程式的前端透過 [EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource) 物件手動取用。當串流完成時，`eventStream` 方法會自動將 `</stream>` 更新傳送到事件串流：

```js
const source = new EventSource('/chat');

source.addEventListener('update', (event) => {
    if (event.data === '</stream>') {
        source.close();

        return;
    }

    console.log(event.data);
});
```

若要自訂傳送到事件串流的最終事件，您可以將 `StreamedEvent` 執行個體提供給 `eventStream` 方法的 `endStreamWith` 引數：

```php
return response()->eventStream(function () {
    // ...
}, endStreamWith: new StreamedEvent(event: 'update', data: '</stream>'));
```

<a name="streamed-downloads"></a>
### 串流下載

有時您可能希望將指定操作的字串回應轉換為可下載的回應，而不必將操作的內容寫入磁碟。在這種情況下，您可以使用 `streamDownload` 方法。此方法接受回呼、檔案名稱，以及選用的標頭陣列作為引數：

```php
use App\Services\GitHub;

return response()->streamDownload(function () {
    echo GitHub::api('repo')
        ->contents()
        ->readme('laravel', 'laravel')['contents'];
}, 'laravel-readme.md');
```

<a name="response-macros"></a>
## 回應巨集

如果您想要定義可在各種路由與控制器中重複使用的自訂回應，您可以使用 `Response` 門面上的 `macro` 方法。通常，您應該從應用程式的某個[服務提供者](/docs/{{version}}/providers)（例如 `App\Providers\AppServiceProvider` 服務提供者）的 `boot` 方法中呼叫此方法：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Response;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Response::macro('caps', function (string $value) {
            return Response::make(strtoupper($value));
        });
    }
}
```

`macro` 函式接受名稱作為第一個引數，並接受閉包作為第二個引數。當從 `ResponseFactory` 實作或 `response` 輔助函式呼叫巨集名稱時，巨集的閉包將會執行：

```php
return response()->caps('foo');
```
