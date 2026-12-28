# Laravel Cashier (Paddle)

- [簡介](#introduction)
- [升級 Cashier](#upgrading-cashier)
- [安裝](#installation)
    - [Paddle Sandbox](#paddle-sandbox)
- [設定](#configuration)
    - [可計費模型](#billable-model)
    - [API 金鑰](#api-keys)
    - [Paddle JS](#paddle-js)
    - [貨幣設定](#currency-configuration)
    - [覆寫預設模型](#overriding-default-models)
- [快速入門](#quickstart)
    - [銷售產品](#quickstart-selling-products)
    - [銷售訂閱](#quickstart-selling-subscriptions)
- [結帳工作階段](#checkout-sessions)
    - [覆蓋式 Checkout](#overlay-checkout)
    - [內嵌式 Checkout](#inline-checkout)
    - [訪客 Checkout](#guest-checkouts)
- [價格預覽](#price-previews)
    - [客戶價格預覽](#customer-price-previews)
    - [折扣](#price-discounts)
- [客戶](#customers)
    - [客戶預設值](#customer-defaults)
    - [取得客戶](#retrieving-customers)
    - [建立客戶](#creating-customers)
- [訂閱](#subscriptions)
    - [建立訂閱](#creating-subscriptions)
    - [檢查訂閱狀態](#checking-subscription-status)
    - [訂閱單次收費](#subscription-single-charges)
    - [更新付款資訊](#updating-payment-information)
    - [變更方案](#changing-plans)
    - [訂閱數量](#subscription-quantity)
    - [含多個產品的訂閱](#subscriptions-with-multiple-products)
    - [多個訂閱](#multiple-subscriptions)
    - [暫停訂閱](#pausing-subscriptions)
    - [取消訂閱](#canceling-subscriptions)
- [訂閱試用](#subscription-trials)
    - [預先提供付款方式](#with-payment-method-up-front)
    - [不預先提供付款方式](#without-payment-method-up-front)
    - [延長或啟用試用](#extend-or-activate-a-trial)
- [處理 Paddle Webhook](#handling-paddle-webhooks)
    - [定義 Webhook 事件處理常式](#defining-webhook-event-handlers)
    - [驗證 Webhook 簽章](#verifying-webhook-signatures)
- [單次收費](#single-charges)
    - [為產品收費](#charging-for-products)
    - [退還交易](#refunding-transactions)
    - [折抵交易](#crediting-transactions)
- [交易](#transactions)
    - [過去與即將到來的付款](#past-and-upcoming-payments)
- [測試](#testing)

<a name="introduction"></a>
## 簡介

> [!WARNING]
> 本說明文件適用於 Cashier Paddle 2.x 與 Paddle Billing 的整合。如果您仍在使用 Paddle Classic，則應使用 [Cashier Paddle 1.x](https://github.com/laravel/cashier-paddle/tree/1.x)。

[Laravel Cashier Paddle](https://github.com/laravel/cashier-paddle) 為 [Paddle 的](https://paddle.com)訂閱計費服務提供了表達力強且流暢的介面。它幾乎處理了所有您最不想撰寫的樣板訂閱計費程式碼。除了基本的訂閱管理之外，Cashier 還能處理：更換訂閱、訂閱「數量」、暫停訂閱、取消寬限期等。

在深入探究 Cashier Paddle 之前，我們建議您也檢閱 Paddle 的[概念指南](https://developer.paddle.com/concepts/overview)和 [API 說明文件](https://developer.paddle.com/api-reference/overview)。

<a name="upgrading-cashier"></a>
## 升級 Cashier

升級到新版 Cashier 時，請務必仔細閱讀[升級指南](https://github.com/laravel/cashier-paddle/blob/master/UPGRADE.md)。

<a name="installation"></a>
## 安裝

首先，使用 Composer 套件管理器安裝 Paddle 的 Cashier 套件：

```shell
composer require laravel/cashier-paddle
```

接著，您應該使用 `vendor:publish` Artisan 指令發佈 Cashier 遷移檔案：

```shell
php artisan vendor:publish --tag="cashier-migrations"
```

然後，您應該執行應用程式的資料庫遷移。Cashier 遷移會建立新的 `customers` 資料表。此外，也會建立新的 `subscriptions` 和 `subscription_items` 資料表，以儲存您客戶的所有訂閱。最後，將建立新的 `transactions` 資料表，以儲存與您客戶相關的所有 Paddle 交易：

```shell
php artisan migrate
```

> [!WARNING]
> 為確保 Cashier 正確處理所有 Paddle 事件，請記得[設定 Cashier 的 webhook 處理](#handling-paddle-webhooks)。

<a name="paddle-sandbox"></a>
### Paddle Sandbox

在本地與預備環境開發期間，您應該[註冊 Paddle Sandbox 帳戶](https://sandbox-login.paddle.com/signup)。此帳戶會為您提供沙箱環境，讓您測試與開發應用程式而不需要進行實際付款。您可以使用 Paddle 的[測試卡號](https://developer.paddle.com/concepts/payment-methods/credit-debit-card#test-payment-method)來模擬各種付款情境。

使用 Paddle Sandbox 環境時，您應該在應用程式的 `.env` 檔案中將 `PADDLE_SANDBOX` 環境變數設定為 `true`：

```ini
PADDLE_SANDBOX=true
```

完成應用程式開發後，您可以[申請 Paddle 廠商帳戶](https://paddle.com)。在應用程式上線至正式環境之前，Paddle 需要核准您應用程式的網域。

<a name="configuration"></a>
## 設定

<a name="billable-model"></a>
### 可計費模型

在使用 Cashier 之前，您必須將 `Billable` trait 新增至使用者模型定義中。此 trait 提供各種方法，讓您執行常見的計費任務，例如建立訂閱與更新付款方式資訊：

```php
use Laravel\Paddle\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

如果您有不是使用者的可計費實體，也可以將該 trait 新增至這些類別：

```php
use Illuminate\Database\Eloquent\Model;
use Laravel\Paddle\Billable;

class Team extends Model
{
    use Billable;
}
```

<a name="api-keys"></a>
### API 金鑰

接著，您應該在應用程式的 `.env` 檔案中設定 Paddle 金鑰。您可以從 Paddle 控制面板取得 Paddle API 金鑰：

```ini
PADDLE_CLIENT_SIDE_TOKEN=your-paddle-client-side-token
PADDLE_API_KEY=your-paddle-api-key
PADDLE_RETAIN_KEY=your-paddle-retain-key
PADDLE_WEBHOOK_SECRET="your-paddle-webhook-secret"
PADDLE_SANDBOX=true
```

當您使用 [Paddle 的 Sandbox 環境](#paddle-sandbox)時，應將 `PADDLE_SANDBOX` 環境變數設定為 `true`。如果您要將應用程式部署至正式環境，並使用 Paddle 的正式廠商環境，則應將 `PADDLE_SANDBOX` 變數設定為 `false`。

`PADDLE_RETAIN_KEY` 是選用的，只有在您將 Paddle 與 [Retain](https://developer.paddle.com/concepts/retain/overview) 搭配使用時才應設定。

<a name="paddle-js"></a>
### Paddle JS

Paddle 依賴其專屬的 JavaScript 程式庫來起始 Paddle 結帳小工具。您可以將 `@paddleJS` Blade 指令放在應用程式版面配置的結尾 `</head>` 標籤之前，以載入該 JavaScript 程式庫：

```blade
<head>
    ...

    @paddleJS
</head>
```

<a name="currency-configuration"></a>
### 貨幣設定

您可以指定地區設定，以便在發票上格式化金額值以供顯示。在內部，Cashier 會使用 [PHP 的 `NumberFormatter` 類別](https://www.php.net/manual/en/class.numberformatter.php)來設定貨幣地區設定：

```ini
CASHIER_CURRENCY_LOCALE=nl_BE
```

> [!WARNING]
> 若要使用 `en` 以外的地區設定，請確保您的伺服器已安裝並設定 `ext-intl` PHP 擴充功能。

<a name="overriding-default-models"></a>
### 覆寫預設模型

您可以自由地定義自己的模型並繼承對應的 Cashier 模型，以延伸 Cashier 內部使用的模型：

```php
use Laravel\Paddle\Subscription as CashierSubscription;

class Subscription extends CashierSubscription
{
    // ...
}
```

定義模型後，您可以透過 `Laravel\Paddle\Cashier` 類別指示 Cashier 使用您的自訂模型。通常，您應該在應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中告知 Cashier 您的自訂模型：

```php
use App\Models\Cashier\Subscription;
use App\Models\Cashier\Transaction;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::useSubscriptionModel(Subscription::class);
    Cashier::useTransactionModel(Transaction::class);
}
```

<a name="quickstart"></a>
## 快速入門

<a name="quickstart-selling-products"></a>
### 銷售產品

> [!NOTE]
> 在使用 Paddle Checkout 之前，您應該在 Paddle 控制面板中定義具有固定價格的產品。此外，您應該[設定 Paddle 的 webhook 處理](#handling-paddle-webhooks)。

透過您的應用程式提供產品與訂閱計費可能令人望而生畏。不過，多虧了 Cashier 和 [Paddle 的 Checkout Overlay](https://developer.paddle.com/concepts/sell/overlay-checkout)，您可以輕鬆建立現代化且穩健的付款整合。

若要向客戶收取非週期性、單次收費產品的費用，我們將使用 Cashier 透過 Paddle 的 Checkout Overlay 向客戶收費，客戶會在該處提供付款詳細資料並確認購買。透過 Checkout Overlay 完成付款後，客戶將被重新導向至您應用程式中自選的成功 URL：

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $request->user()->checkout('pri_deluxe_album')
        ->returnTo(route('dashboard'));

    return view('buy', ['checkout' => $checkout]);
})->name('checkout');
```

如您在上方範例中所見，我們會使用 Cashier 提供的 `checkout` 方法建立結帳物件，向客戶呈現指定「價格識別碼」的 Paddle Checkout Overlay。使用 Paddle 時，「價格」指的是[針對特定產品定義的價格](https://developer.paddle.com/build/products/create-products-prices)。

如有需要，`checkout` 方法會自動在 Paddle 中建立客戶，並將該 Paddle 客戶記錄連結到您應用程式資料庫中對應的使用者。完成結帳工作階段後，客戶將被重新導向至專用的成功頁面，您可以在該頁面向客戶顯示資訊訊息。

在 `buy` 視圖中，我們會包含一個按鈕來顯示 Checkout Overlay。`paddle-button` Blade 元件隨 Cashier Paddle 提供；不過，您也可以[手動渲染覆蓋式 Checkout](#manually-rendering-an-overlay-checkout)：

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Buy Product
</x-paddle-button>
```

<a name="providing-meta-data-to-paddle-checkout"></a>
#### 向 Paddle Checkout 提供中繼資料

銷售產品時，通常會透過您應用程式自訂的 `Cart` 和 `Order` 模型來追蹤已完成的訂單和已購買的產品。將客戶重新導向至 Paddle 的 Checkout Overlay 以完成購買時，您可能需要提供現有的訂單識別碼，以便在客戶被重新導向回您的應用程式時，將完成的購買與對應的訂單關聯起來。

為達成此目的，您可以提供自訂資料陣列給 `checkout` 方法。讓我們想像一下，當使用者開始結帳流程時，會在應用程式中建立一個待處理的 `Order`。請記住，此範例中的 `Cart` 和 `Order` 模型僅供說明之用，並非由 Cashier 提供。您可以根據自己應用程式的需求自由實作這些概念：

```php
use App\Models\Cart;
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/cart/{cart}/checkout', function (Request $request, Cart $cart) {
    $order = Order::create([
        'cart_id' => $cart->id,
        'price_ids' => $cart->price_ids,
        'status' => 'incomplete',
    ]);

    $checkout = $request->user()->checkout($order->price_ids)
        ->customData(['order_id' => $order->id]);

    return view('billing', ['checkout' => $checkout]);
})->name('checkout');
```

如您在上方範例中所見，當使用者開始結帳流程時，我們會將購物車／訂單所有相關的 Paddle 價格識別碼提供給 `checkout` 方法。當然，當客戶新增項目時，您的應用程式負責將這些項目與「購物車」或訂單建立關聯。我們也會透過 `customData` 方法將訂單的 ID 提供給 Paddle Checkout Overlay。

當然，當客戶完成結帳流程後，您可能會想將訂單標記為「完成」。為達成此目的，您可以監聽由 Paddle 派送並由 Cashier 透過事件引發的 webhook，以將訂單資訊儲存在您的資料庫中。

若要開始，請監聽 Cashier 派送的 `TransactionCompleted` 事件。通常，您應該在應用程式的 `AppServiceProvider` 的 `boot` 方法中註冊事件監聽器：

```php
use App\Listeners\CompleteOrder;
use Illuminate\Support\Facades\Event;
use Laravel\Paddle\Events\TransactionCompleted;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(TransactionCompleted::class, CompleteOrder::class);
}
```

在此範例中，`CompleteOrder` 監聽器可能如下所示：

```php
namespace App\Listeners;

use App\Models\Order;
use Laravel\Paddle\Cashier;
use Laravel\Paddle\Events\TransactionCompleted;

class CompleteOrder
{
    /**
     * Handle the incoming Cashier webhook event.
     */
    public function handle(TransactionCompleted $event): void
    {
        $orderId = $event->payload['data']['custom_data']['order_id'] ?? null;

        $order = Order::findOrFail($orderId);

        $order->update(['status' => 'completed']);
    }
}
```

請參閱 Paddle 的說明文件，以進一步瞭解 [`transaction.completed` 事件所包含的資料](https://developer.paddle.com/webhooks/transactions/transaction-completed)。

<a name="quickstart-selling-subscriptions"></a>
### 銷售訂閱

> [!NOTE]
> 在使用 Paddle Checkout 之前，您應該在 Paddle 控制面板中定義具有固定價格的產品。此外，您應該[設定 Paddle 的 webhook 處理](#handling-paddle-webhooks)。

透過您的應用程式提供產品與訂閱計費可能令人望而生畏。不過，多虧了 Cashier 和 [Paddle 的 Checkout Overlay](https://developer.paddle.com/concepts/sell/overlay-checkout)，您可以輕鬆建立現代化且穩健的付款整合。

為了解如何使用 Cashier 和 Paddle 的 Checkout Overlay 銷售訂閱，讓我們考慮一個簡單情境：一個訂閱服務提供基本月繳（`price_basic_monthly`）和年繳（`price_basic_yearly`）方案。這兩個價格可以在我們的 Paddle 控制面板中分組在「Basic」產品（`pro_basic`）之下。此外，我們的訂閱服務可能會提供「Expert」方案，識別碼為 `pro_expert`。

首先，讓我們了解客戶如何訂閱我們的服務。當然，您可以想像客戶在應用程式的定價頁面上點擊 Basic 方案的「訂閱」按鈕。此按鈕會為他們選擇的方案叫用 Paddle Checkout Overlay。若要開始，讓我們透過 `checkout` 方法起始結帳工作階段：

```php
use Illuminate\Http\Request;

Route::get('/subscribe', function (Request $request) {
    $checkout = $request->user()->checkout('price_basic_monthly')
        ->returnTo(route('dashboard'));

    return view('subscribe', ['checkout' => $checkout]);
})->name('subscribe');
```

在 `subscribe` 視圖中，我們會包含一個按鈕來顯示 Checkout Overlay。`paddle-button` Blade 元件隨 Cashier Paddle 提供；不過，您也可以[手動渲染覆蓋式 Checkout](#manually-rendering-an-overlay-checkout)：

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

現在，當點擊「訂閱」按鈕時，客戶將能夠輸入付款詳細資料並起始訂閱。若要得知他們的訂閱實際上是何時開始的（因為某些付款方式需要幾秒鐘處理），您還應該[設定 Cashier 的 webhook 處理](#handling-paddle-webhooks)。

現在客戶可以開始訂閱了，我們需要限制應用程式的某些部分，使只有已訂閱的使用者能夠存取。當然，我們始終可以透過 Cashier 的 `Billable` trait 提供的 `subscribed` 方法來判斷使用者目前的訂閱狀態：

```blade
@if ($user->subscribed())
    <p>You are subscribed.</p>
@endif
```

我們甚至可以輕鬆判斷使用者是否訂閱了特定產品或價格：

```blade
@if ($user->subscribedToProduct('pro_basic'))
    <p>You are subscribed to our Basic product.</p>
@endif

@if ($user->subscribedToPrice('price_basic_monthly'))
    <p>You are subscribed to our monthly Basic plan.</p>
@endif
```

<a name="quickstart-building-a-subscribed-middleware"></a>
#### 建立已訂閱中介層

為方便起見，您可能希望建立一個[中介層](/docs/{{version}}/middleware)，用來判斷傳入的請求是否來自已訂閱的使用者。定義此中介層後，您可以輕鬆將其指派給路由，以防止未訂閱的使用者存取該路由：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class Subscribed
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        if (! $request->user()?->subscribed()) {
            // Redirect user to billing page and ask them to subscribe...
            return redirect('/subscribe');
        }

        return $next($request);
    }
}
```

定義中介層後，您可以將其指派給路由：

```php
use App\Http\Middleware\Subscribed;

Route::get('/dashboard', function () {
    // ...
})->middleware([Subscribed::class]);
```

<a name="quickstart-allowing-customers-to-manage-their-billing-plan"></a>
#### 讓客戶管理其計費方案

當然，客戶可能想將訂閱方案變更為其他產品或「層級」。在我們上面的範例中，我們會希望允許客戶將方案從月繳訂閱變更為年繳訂閱。為此，您需要實作類似按鈕的東西，以導向至下方的路由：

```php
use Illuminate\Http\Request;

Route::put('/subscription/{price}/swap', function (Request $request, $price) {
    $user->subscription()->swap($price); // With "$price" being "price_basic_yearly" for this example.

    return redirect()->route('dashboard');
})->name('subscription.swap');
```

除了更換方案之外，您還需要允許客戶取消訂閱。與更換方案類似，請提供一個導向至下列路由的按鈕：

```php
use Illuminate\Http\Request;

Route::put('/subscription/cancel', function (Request $request, $price) {
    $user->subscription()->cancel();

    return redirect()->route('dashboard');
})->name('subscription.cancel');
```

現在，您的訂閱將在其計費週期結束時被取消。

> [!NOTE]
> 只要您已設定 Cashier 的 webhook 處理，Cashier 就會透過檢查來自 Paddle 的傳入 webhook，自動讓您應用程式中與 Cashier 相關的資料庫資料表保持同步。因此，例如當您透過 Paddle 控制面板取消客戶的訂閱時，Cashier 會收到對應的 webhook，並在您應用程式的資料庫中將該訂閱標記為「已取消」。

<a name="checkout-sessions"></a>
## 結帳工作階段

大多數向客戶收費的操作都是透過 Paddle 的 [Checkout Overlay 小工具](https://developer.paddle.com/build/checkout/build-overlay-checkout)使用「結帳」來執行，或是利用[內嵌式結帳](https://developer.paddle.com/build/checkout/build-branded-inline-checkout)。

在使用 Paddle 處理結帳付款之前，您應該在 Paddle 結帳設定控制面板中定義您應用程式的[預設付款連結](https://developer.paddle.com/build/transactions/default-payment-link#set-default-link)。

<a name="overlay-checkout"></a>
### 覆蓋式 Checkout

在顯示 Checkout Overlay 小工具之前，您必須使用 Cashier 產生結帳工作階段。結帳工作階段會告知結帳小工具應執行哪項計費操作：

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

Cashier 包含一個 `paddle-button` [Blade 元件](/docs/{{version}}/blade#components)。您可以將結帳工作階段作為「prop」傳遞給此元件。接著，當點擊此按鈕時，就會顯示 Paddle 的結帳小工具：

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

根據預設，這會使用 Paddle 的預設樣式顯示小工具。您可以將 [Paddle 支援的屬性](https://developer.paddle.com/paddlejs/html-data-attributes)（例如 `data-theme='light'` 屬性）新增至元件來自訂小工具：

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4" data-theme="light">
    Subscribe
</x-paddle-button>
```

Paddle 結帳小工具是非同步的。一旦使用者在小工具內建立訂閱，Paddle 就會傳送 webhook 給您的應用程式，以便您正確更新應用程式資料庫中的訂閱狀態。因此，適當地[設定 webhook](#handling-paddle-webhooks) 以因應來自 Paddle 的狀態變更是很重要的。

> [!WARNING]
> 訂閱狀態變更後，接收對應 webhook 的延遲通常極小，但您應該在應用程式中考量這一點，因為使用者的訂閱在完成結帳後可能不會立即可用。

<a name="manually-rendering-an-overlay-checkout"></a>
#### 手動渲染覆蓋式 Checkout

您也可以不使用 Laravel 內建的 Blade 元件，手動渲染覆蓋式 Checkout。若要開始，請[如先前範例所示](#overlay-checkout)產生結帳工作階段：

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

接著，您可以使用 Paddle.js 初始化結帳。在此範例中，我們會建立一個指派了 `paddle_button` 類別的連結。Paddle.js 會偵測此類別，並在點擊連結時顯示覆蓋式結帳：

```blade
<?php
$items = $checkout->getItems();
$customer = $checkout->getCustomer();
$custom = $checkout->getCustomData();
?>

<a
    href='#!'
    class='paddle_button'
    data-items='{!! json_encode($items) !!}'
    @if ($customer) data-customer-id='{{ $customer->paddle_id }}' @endif
    @if ($custom) data-custom-data='{{ json_encode($custom) }}' @endif
    @if ($returnUrl = $checkout->getReturnUrl()) data-success-url='{{ $returnUrl }}' @endif
>
    Buy Product
</a>
```

<a name="inline-checkout"></a>
### 內嵌式 Checkout

如果您不想使用 Paddle 的「覆蓋式」結帳小工具，Paddle 也提供以內嵌方式顯示小工具的選項。雖然此做法不允許您調整結帳的任何 HTML 欄位，但它允許您將小工具嵌入應用程式中。

為了讓您輕鬆開始使用內嵌式結帳，Cashier 包含一個 `paddle-checkout` Blade 元件。若要開始，您應該[產生結帳工作階段](#overlay-checkout)：

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

接著，您可以將結帳工作階段傳遞給元件的 `checkout` 屬性：

```blade
<x-paddle-checkout :checkout="$checkout" class="w-full" />
```

若要調整內嵌式結帳元件的高度，您可以將 `height` 屬性傳遞給 Blade 元件：

```blade
<x-paddle-checkout :checkout="$checkout" class="w-full" height="500" />
```

請參閱 Paddle 的[內嵌式 Checkout 指南](https://developer.paddle.com/build/checkout/build-branded-inline-checkout)和[可用的結帳設定](https://developer.paddle.com/build/checkout/set-up-checkout-default-settings)，以進一步瞭解內嵌式結帳的自訂選項。

<a name="manually-rendering-an-inline-checkout"></a>
#### 手動渲染內嵌式 Checkout

您也可以不使用 Laravel 內建的 Blade 元件，手動渲染內嵌式 Checkout。若要開始，請[如先前範例所示](#inline-checkout)產生結帳工作階段：

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

接著，您可以使用 Paddle.js 初始化結帳。在此範例中，我們將使用 [Alpine.js](https://github.com/alpinejs/alpine) 示範；不過，您可以自由修改此範例以符合您自己的前端技術堆疊：

```blade
<?php
$options = $checkout->options();

$options['settings']['frameTarget'] = 'paddle-checkout';
$options['settings']['frameInitialHeight'] = 366;
?>

<div class="paddle-checkout" x-data="{}" x-init="
    Paddle.Checkout.open(@json($options));
">
</div>
```

<a name="guest-checkouts"></a>
### 訪客 Checkout

有時候，您可能需要為不需要應用程式帳戶的使用者建立結帳工作階段。若要這樣做，您可以使用 `guest` 方法：

```php
use Illuminate\Http\Request;
use Laravel\Paddle\Checkout;

Route::get('/buy', function (Request $request) {
    $checkout = Checkout::guest(['pri_34567'])
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

接著，您可以將結帳工作階段提供給 [Paddle 按鈕](#overlay-checkout)或[內嵌式結帳](#inline-checkout) Blade 元件。

<a name="price-previews"></a>
## 價格預覽

Paddle 允許您依貨幣自訂價格，實質上允許您為不同國家設定不同價格。Cashier Paddle 允許您使用 `previewPrices` 方法取得所有這些價格。此方法接受您想取得價格的價格 ID：

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456']);
```

貨幣將根據請求的 IP 位址來決定；不過，您可以選擇性提供特定國家來取得價格：

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456'], ['address' => [
    'country_code' => 'BE',
    'postal_code' => '1234',
]]);
```

取得價格後，您可以依您想要的方式顯示它們：

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->total() }}</li>
    @endforeach
</ul>
```

您也可以分別顯示小計價格與稅金金額：

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->subtotal() }} (+ {{ $price->tax() }} tax)</li>
    @endforeach
</ul>
```

如需更多資訊，請[查看 Paddle 關於價格預覽的 API 說明文件](https://developer.paddle.com/api-reference/pricing-preview/preview-prices)。

<a name="customer-price-previews"></a>
### 客戶價格預覽

如果使用者已經是客戶，而您想顯示適用於該客戶的價格，您可以直接從客戶執行個體取得價格：

```php
use App\Models\User;

$prices = User::find(1)->previewPrices(['pri_123', 'pri_456']);
```

在內部，Cashier 會使用使用者的客戶 ID 來取得其貨幣的價格。因此，例如居住於美國的使用者會看到以美元計價的價格，而居住於比利時的使用者會看到以歐元計價的價格。如果找不到相符的貨幣，將使用產品的預設貨幣。您可以在 Paddle 控制面板中自訂產品或訂閱方案的所有價格。

<a name="price-discounts"></a>
### 折扣

您也可以選擇顯示折扣後的價格。呼叫 `previewPrices` 方法時，您會透過 `discount_id` 選項提供折扣 ID：

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456'], [
    'discount_id' => 'dsc_123'
]);
```

然後，顯示計算後的價格：

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->total() }}</li>
    @endforeach
</ul>
```

<a name="customers"></a>
## 客戶

<a name="customer-defaults"></a>
### 客戶預設值

Cashier 允許您在建立結帳工作階段時為客戶定義一些實用的預設值。設定這些預設值可讓您預先填入客戶的電子郵件地址和姓名，以便他們能立即進入結帳小工具的付款部分。您可以透過覆寫可計費模型上的下列方法來設定這些預設值：

```php
/**
 * Get the customer's name to associate with Paddle.
 */
public function paddleName(): string|null
{
    return $this->name;
}

/**
 * Get the customer's email address to associate with Paddle.
 */
public function paddleEmail(): string|null
{
    return $this->email;
}
```

這些預設值將用於 Cashier 中每個會產生[結帳工作階段](#checkout-sessions)的操作。

<a name="retrieving-customers"></a>
### 取得客戶

您可以使用 `Cashier::findBillable` 方法，依其 Paddle 客戶 ID 取得客戶。此方法會傳回可計費模型的執行個體：

```php
use Laravel\Paddle\Cashier;

$user = Cashier::findBillable($customerId);
```

<a name="creating-customers"></a>
### 建立客戶

偶爾，您可能想在未開始訂閱的情況下建立 Paddle 客戶。您可以使用 `createAsCustomer` 方法來達成：

```php
$customer = $user->createAsCustomer();
```

會傳回 `Laravel\Paddle\Customer` 的執行個體。客戶在 Paddle 中建立後，您可以在日後開始訂閱。您可以提供選用的 `$options` 陣列，以傳入任何額外的[Paddle API 支援的客戶建立參數](https://developer.paddle.com/api-reference/customers/create-customer)：

```php
$customer = $user->createAsCustomer($options);
```

<a name="subscriptions"></a>
## 訂閱

<a name="creating-subscriptions"></a>
### 建立訂閱

若要建立訂閱，首先從資料庫取得可計費模型的執行個體，通常是 `App\Models\User` 的執行個體。取得模型執行個體後，您可以使用 `subscribe` 方法建立該模型的結帳工作階段：

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe($premium = 'pri_123', 'default')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

提供給 `subscribe` 方法的第一個引數是使用者要訂閱的特定價格。此值應對應於 Paddle 中價格的識別碼。`returnTo` 方法接受一個 URL，您的使用者會在成功完成結帳後被重新導向至該 URL。傳遞給 `subscribe` 方法的第二個引數應為訂閱的內部「類型」。如果您的應用程式只提供單一訂閱，您可能會將其稱為 `default` 或 `primary`。此訂閱類型僅供應用程式內部使用，不應向使用者顯示。此外，它不應包含空格，且在建立訂閱後絕不應變更。

您也可以使用 `customData` 方法提供關於訂閱的自訂中繼資料陣列：

```php
$checkout = $request->user()->subscribe($premium = 'pri_123', 'default')
    ->customData(['key' => 'value'])
    ->returnTo(route('home'));
```

建立訂閱結帳工作階段後，可將該結帳工作階段提供給 Cashier Paddle 隨附的 `paddle-button` [Blade 元件](#overlay-checkout)：

```blade
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

使用者完成結帳後，Paddle 會派送 `subscription_created` webhook。Cashier 會接收此 webhook，並為您的客戶設定訂閱。為確保所有 webhook 都能正確被應用程式接收與處理，請確認您已正確[設定 webhook 處理](#handling-paddle-webhooks)。

<a name="checking-subscription-status"></a>
### 檢查訂閱狀態

一旦使用者訂閱了您的應用程式，您可以使用各種方便的方法檢查其訂閱狀態。首先，如果使用者有有效的訂閱，`subscribed` 方法會傳回 `true`，即使該訂閱目前處於試用期內：

```php
if ($user->subscribed()) {
    // ...
}
```

如果您的應用程式提供多個訂閱，您可以在叫用 `subscribed` 方法時指定訂閱：

```php
if ($user->subscribed('default')) {
    // ...
}
```

`subscribed` 方法也很適合用於[路由中介層](/docs/{{version}}/middleware)，讓您可以根據使用者的訂閱狀態來篩選對路由和控制器的存取：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserIsSubscribed
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->user() && ! $request->user()->subscribed()) {
            // This user is not a paying customer...
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

如果您想判斷使用者是否仍在試用期內，可以使用 `onTrial` 方法。此方法有助於判斷是否應向使用者顯示其仍在試用期內的警告：

```php
if ($user->subscription()->onTrial()) {
    // ...
}
```

`subscribedToPrice` 方法可用於判斷使用者是否根據給定的 Paddle 價格 ID 訂閱了特定方案。在此範例中，我們將判斷使用者的 `default` 訂閱是否為作用中並訂閱了月繳價格：

```php
if ($user->subscribedToPrice($monthly = 'pri_123', 'default')) {
    // ...
}
```

`recurring` 方法可用於判斷使用者目前是否處於作用中的訂閱，且不再處於試用期內或寬限期內：

```php
if ($user->subscription()->recurring()) {
    // ...
}
```

<a name="canceled-subscription-status"></a>
#### 已取消訂閱狀態

若要判斷使用者是否曾為作用中的訂閱者但已取消其訂閱，您可以使用 `canceled` 方法：

```php
if ($user->subscription()->canceled()) {
    // ...
}
```

您也可以判斷使用者是否已取消訂閱，但仍處於「寬限期」直到訂閱完全到期。例如，如果使用者在 3 月 5 日取消了一個原定於 3 月 10 日到期的訂閱，則該使用者在 3 月 10 日之前都處於「寬限期」。此外，在此期間 `subscribed` 方法仍會傳回 `true`：

```php
if ($user->subscription()->onGracePeriod()) {
    // ...
}
```

<a name="past-due-status"></a>
#### 逾期狀態

如果訂閱的付款失敗，該訂閱會被標記為 `past_due`。當您的訂閱處於此狀態時，在客戶更新其付款資訊之前，它不會處於作用中狀態。您可以使用訂閱執行個體上的 `pastDue` 方法判斷訂閱是否逾期：

```php
if ($user->subscription()->pastDue()) {
    // ...
}
```

當訂閱逾期時，您應該指示使用者[更新其付款資訊](#updating-payment-information)。

如果您希望訂閱在 `past_due` 時仍被視為有效，您可以使用 Cashier 提供的 `keepPastDueSubscriptionsActive` 方法。通常，此方法應在 `AppServiceProvider` 的 `register` 方法中呼叫：

```php
use Laravel\Paddle\Cashier;

/**
 * Register any application services.
 */
public function register(): void
{
    Cashier::keepPastDueSubscriptionsActive();
}
```

> [!WARNING]
> 當訂閱處於 `past_due` 狀態時，在付款資訊更新之前無法變更。因此，當訂閱處於 `past_due` 狀態時，`swap` 和 `updateQuantity` 方法會擲出例外。

<a name="subscription-scopes"></a>
#### 訂閱範圍

大多數訂閱狀態也都可以作為查詢範圍使用，讓您可以輕鬆查詢資料庫中處於特定狀態的訂閱：

```php
// Get all valid subscriptions...
$subscriptions = Subscription::query()->valid()->get();

// Get all of the canceled subscriptions for a user...
$subscriptions = $user->subscriptions()->canceled()->get();
```

可用的範圍完整清單如下：

```php
Subscription::query()->valid();
Subscription::query()->onTrial();
Subscription::query()->expiredTrial();
Subscription::query()->notOnTrial();
Subscription::query()->active();
Subscription::query()->recurring();
Subscription::query()->pastDue();
Subscription::query()->paused();
Subscription::query()->notPaused();
Subscription::query()->onPausedGracePeriod();
Subscription::query()->notOnPausedGracePeriod();
Subscription::query()->canceled();
Subscription::query()->notCanceled();
Subscription::query()->onGracePeriod();
Subscription::query()->notOnGracePeriod();
```

<a name="subscription-single-charges"></a>
### 訂閱單次收費

訂閱單次收費允許您在訂閱之外，對訂閱者進行一次性收費。叫用 `charge` 方法時，您必須提供一個或多個價格 ID：

```php
// Charge a single price...
$response = $user->subscription()->charge('pri_123');

// Charge multiple prices at once...
$response = $user->subscription()->charge(['pri_123', 'pri_456']);
```

`charge` 方法在訂閱的下一個計費區間之前不會實際向客戶收費。如果您想立即向客戶請款，可以改用 `chargeAndInvoice` 方法：

```php
$response = $user->subscription()->chargeAndInvoice('pri_123');
```

<a name="updating-payment-information"></a>
### 更新付款資訊

Paddle 一律會為每個訂閱儲存一種付款方式。如果您想更新訂閱的預設付款方式，您應該使用訂閱模型上的 `redirectToUpdatePaymentMethod` 方法，將客戶重新導向至 Paddle 託管的付款方式更新頁面：

```php
use Illuminate\Http\Request;

Route::get('/update-payment-method', function (Request $request) {
    $user = $request->user();

    return $user->subscription()->redirectToUpdatePaymentMethod();
});
```

當使用者完成更新其資訊後，Paddle 會派送 `subscription_updated` webhook，且訂閱詳細資料會在您應用程式的資料庫中更新。

<a name="changing-plans"></a>
### 變更方案

使用者訂閱您的應用程式後，有時可能想變更為新的訂閱方案。若要為使用者更新訂閱方案，您應該將 Paddle 價格的識別碼傳遞給訂閱的 `swap` 方法：

```php
use App\Models\User;

$user = User::find(1);

$user->subscription()->swap($premium = 'pri_456');
```

如果您想更換方案並立即向使用者開立發票，而不是等待下一個計費週期，您可以使用 `swapAndInvoice` 方法：

```php
$user = User::find(1);

$user->subscription()->swapAndInvoice($premium = 'pri_456');
```

<a name="prorations"></a>
#### 按比例計費

根據預設，Paddle 會在方案之間更換時按比例計算費用。`noProrate` 方法可用於在不按比例計費的情況下更新訂閱：

```php
$user->subscription('default')->noProrate()->swap($premium = 'pri_456');
```

如果您想停用按比例計費並立即向客戶開立發票，您可以將 `swapAndInvoice` 方法與 `noProrate` 搭配使用：

```php
$user->subscription('default')->noProrate()->swapAndInvoice($premium = 'pri_456');
```

或者，若不向客戶收取訂閱變更的費用，您可以使用 `doNotBill` 方法：

```php
$user->subscription('default')->doNotBill()->swap($premium = 'pri_456');
```

如需更多關於 Paddle 按比例計費原則的資訊，請參閱 Paddle 的[按比例計費說明文件](https://developer.paddle.com/concepts/subscriptions/proration)。

<a name="subscription-quantity"></a>
### 訂閱數量

有時候訂閱會受到「數量」影響。例如，專案管理應用程式可能每個專案每月收取 $10。若要輕鬆增加或減少訂閱的數量，請使用 `incrementQuantity` 和 `decrementQuantity` 方法：

```php
$user = User::find(1);

$user->subscription()->incrementQuantity();

// Add five to the subscription's current quantity...
$user->subscription()->incrementQuantity(5);

$user->subscription()->decrementQuantity();

// Subtract five from the subscription's current quantity...
$user->subscription()->decrementQuantity(5);
```

或者，您可以使用 `updateQuantity` 方法設定特定數量：

```php
$user->subscription()->updateQuantity(10);
```

`noProrate` 方法可用於在不按比例計費的情況下更新訂閱的數量：

```php
$user->subscription()->noProrate()->updateQuantity(10);
```

<a name="quantities-for-subscription-with-multiple-products"></a>
#### 含多個產品的訂閱數量

如果您的訂閱是[含多個產品的訂閱](#subscriptions-with-multiple-products)，您應該將想增加或減少數量的價格 ID 作為第二個引數傳遞給 increment／decrement 方法：

```php
$user->subscription()->incrementQuantity(1, 'price_chat');
```

<a name="subscriptions-with-multiple-products"></a>
### 含多個產品的訂閱

[含多個產品的訂閱](https://developer.paddle.com/build/subscriptions/add-remove-products-prices-addons)允許您將多個計費產品指派給單一訂閱。例如，想像您正在建立一個客服「服務台」應用程式，其基本訂閱價格為每月 $10，但提供每月額外 $15 的即時聊天附加產品。

建立訂閱結帳工作階段時，您可以將價格陣列作為第一個引數傳遞給 `subscribe` 方法，以指定特定訂閱的多個產品：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe([
        'price_monthly',
        'price_chat',
    ]);

    return view('billing', ['checkout' => $checkout]);
});
```

在上方範例中，客戶的 `default` 訂閱會附加兩個價格。兩個價格都會在各自的計費區間收費。如有需要，您可以傳遞鍵／值組的關聯式陣列，為每個價格指定特定數量：

```php
$user = User::find(1);

$checkout = $user->subscribe(['price_monthly', 'price_chat' => 5]);
```

如果您想將另一個價格新增至現有訂閱，您必須使用訂閱的 `swap` 方法。叫用 `swap` 方法時，您也應該包含訂閱目前的價格和數量：

```php
$user = User::find(1);

$user->subscription()->swap(['price_chat', 'price_original' => 2]);
```

上方範例會新增價格，但客戶要到下一個計費週期才會被收取這筆費用。如果您想立即向客戶請款，您可以使用 `swapAndInvoice` 方法：

```php
$user->subscription()->swapAndInvoice(['price_chat', 'price_original' => 2]);
```

您可以使用 `swap` 方法並省略想移除的價格，從訂閱中移除價格：

```php
$user->subscription()->swap(['price_original' => 2]);
```

> [!WARNING]
> 您不得移除訂閱上的最後一個價格。您應該直接取消訂閱。

<a name="multiple-subscriptions"></a>
### 多個訂閱

Paddle 允許您的客戶同時擁有多個訂閱。例如，您可能經營一家健身房，提供游泳訂閱和舉重訂閱，且每個訂閱可能有不同的定價。當然，客戶應該能夠訂閱其中一個或兩個方案。

當您的應用程式建立訂閱時，您可以將訂閱類型作為第二個引數提供給 `subscribe` 方法。類型可以是任何代表使用者正在起始的訂閱類型的字串：

```php
use Illuminate\Http\Request;

Route::post('/swimming/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe($swimmingMonthly = 'pri_123', 'swimming');

    return view('billing', ['checkout' => $checkout]);
});
```

在此範例中，我們為客戶起始了月繳游泳訂閱。不過，他們可能想在日後更換為年繳訂閱。調整客戶的訂閱時，我們可以只更換 `swimming` 訂閱上的價格：

```php
$user->subscription('swimming')->swap($swimmingYearly = 'pri_456');
```

當然，您也可以完全取消訂閱：

```php
$user->subscription('swimming')->cancel();
```

<a name="pausing-subscriptions"></a>
### 暫停訂閱

若要暫停訂閱，請在使用者的訂閱上呼叫 `pause` 方法：

```php
$user->subscription()->pause();
```

當訂閱被暫停時，Cashier 會自動設定您資料庫中的 `paused_at` 欄位。此欄位用於判斷 `paused` 方法何時應開始傳回 `true`。例如，如果客戶在 3 月 1 日暫停訂閱，但該訂閱原定直到 3 月 5 日才週期性續訂，則 `paused` 方法會繼續傳回 `false` 直到 3 月 5 日。這是因為使用者通常被允許繼續使用應用程式直到其計費週期結束。

根據預設，暫停會在下一個計費區間發生，以便客戶可以使用他們已付費期間的剩餘部分。如果您想立即暫停訂閱，可以使用 `pauseNow` 方法：

```php
$user->subscription()->pauseNow();
```

使用 `pauseUntil` 方法，您可以將訂閱暫停至特定時間點：

```php
$user->subscription()->pauseUntil(now()->plus(months: 1));
```

或者，您可以使用 `pauseNowUntil` 方法立即暫停訂閱至指定的時間點：

```php
$user->subscription()->pauseNowUntil(now()->plus(months: 1));
```

您可以使用 `onPausedGracePeriod` 方法判斷使用者是否已暫停其訂閱但仍處於「寬限期」：

```php
if ($user->subscription()->onPausedGracePeriod()) {
    // ...
}
```

若要恢復已暫停的訂閱，您可以叫用訂閱上的 `resume` 方法：

```php
$user->subscription()->resume();
```

> [!WARNING]
> 訂閱在暫停期間無法修改。如果您想更換為不同方案或更新數量，您必須先恢復訂閱。

<a name="canceling-subscriptions"></a>
### 取消訂閱

若要取消訂閱，請在使用者的訂閱上呼叫 `cancel` 方法：

```php
$user->subscription()->cancel();
```

當訂閱被取消時，Cashier 會自動設定您資料庫中的 `ends_at` 欄位。此欄位用於判斷 `subscribed` 方法何時應開始傳回 `false`。例如，如果客戶在 3 月 1 日取消訂閱，但該訂閱原定直到 3 月 5 日才結束，則 `subscribed` 方法會繼續傳回 `true` 直到 3 月 5 日。這麼做是因為使用者通常被允許繼續使用應用程式直到其計費週期結束。

您可以使用 `onGracePeriod` 方法判斷使用者是否已取消其訂閱但仍處於「寬限期」：

```php
if ($user->subscription()->onGracePeriod()) {
    // ...
}
```

如果您想立即取消訂閱，可以在訂閱上呼叫 `cancelNow` 方法：

```php
$user->subscription()->cancelNow();
```

若要阻止處於寬限期的訂閱被取消，您可以叫用 `stopCancelation` 方法：

```php
$user->subscription()->stopCancelation();
```

> [!WARNING]
> Paddle 的訂閱在取消後無法恢復。如果您的客戶想恢復訂閱，他們將必須建立新的訂閱。

<a name="subscription-trials"></a>
## 訂閱試用

<a name="with-payment-method-up-front"></a>
### 預先提供付款方式

如果您想向客戶提供試用期，同時仍預先收集付款方式資訊，您應該在 Paddle 控制面板中為客戶要訂閱的價格設定試用時間。然後，如往常般起始結帳工作階段：

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()
        ->subscribe('pri_monthly')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

當您的應用程式收到 `subscription_created` 事件時，Cashier 會在您應用程式資料庫中的訂閱記錄上設定試用期結束日期，並指示 Paddle 在此日期之後才開始向客戶收費。

> [!WARNING]
> 如果客戶的訂閱未在試用期結束日期前取消，他們將在試用到期後立即被收費，因此您應確保通知使用者其試用結束日期。

您可以使用使用者執行個體的 `onTrial` 方法判斷使用者是否在試用期內：

```php
if ($user->onTrial()) {
    // ...
}
```

若要判斷現有試用是否已到期，您可以使用 `hasExpiredTrial` 方法：

```php
if ($user->hasExpiredTrial()) {
    // ...
}
```

若要判斷使用者是否針對特定訂閱類型處於試用中，您可以將類型提供給 `onTrial` 或 `hasExpiredTrial` 方法：

```php
if ($user->onTrial('default')) {
    // ...
}

if ($user->hasExpiredTrial('default')) {
    // ...
}
```

<a name="without-payment-method-up-front"></a>
### 不預先提供付款方式

如果您想在未預先收集使用者付款方式資訊的情況下提供試用期，您可以將附加至使用者的客戶記錄上的 `trial_ends_at` 欄位設定為您想要的試用結束日期。這通常在使用者註冊期間完成：

```php
use App\Models\User;

$user = User::create([
    // ...
]);

$user->createAsCustomer([
    'trial_ends_at' => now()->plus(days: 10)
]);
```

Cashier 將此類試用稱為「一般試用」，因為它未附加至任何現有訂閱。如果目前日期未超過 `trial_ends_at` 的值，`User` 執行個體上的 `onTrial` 方法會傳回 `true`：

```php
if ($user->onTrial()) {
    // User is within their trial period...
}
```

當您準備為使用者建立實際訂閱時，您可以如往常般使用 `subscribe` 方法：

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()
        ->subscribe('pri_monthly')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

若要取得使用者的試用結束日期，您可以使用 `trialEndsAt` 方法。如果使用者正在試用中，此方法會傳回 Carbon 日期執行個體，否則傳回 `null`。如果您想取得預設訂閱以外特定訂閱的試用結束日期，您也可以傳遞選用的訂閱類型參數：

```php
if ($user->onTrial('default')) {
    $trialEndsAt = $user->trialEndsAt();
}
```

如果您想特別知道使用者是否處於其「一般」試用期內且尚未建立實際訂閱，您可以使用 `onGenericTrial` 方法：

```php
if ($user->onGenericTrial()) {
    // User is within their "generic" trial period...
}
```

<a name="extend-or-activate-a-trial"></a>
### 延長或啟用試用

您可以叫用 `extendTrial` 方法並指定試用應結束的時間點，來延長訂閱上現有的試用期：

```php
$user->subscription()->extendTrial(now()->plus(days: 5));
```

或者，您可以透過呼叫訂閱上的 `activate` 方法來結束其試用，立即啟用訂閱：

```php
$user->subscription()->activate();
```

<a name="handling-paddle-webhooks"></a>
## 處理 Paddle Webhook

Paddle 可以透過 webhook 通知您的應用程式各種事件。根據預設，Cashier 服務提供者會註冊一個指向 Cashier webhook 控制器的路由。此控制器會處理所有傳入的 webhook 請求。

根據預設，此控制器會自動處理取消有過多失敗收費的訂閱、訂閱更新和付款方式變更；不過，正如我們很快就會發現的，您可以擴充此控制器來處理任何您想要的 Paddle webhook 事件。

為確保您的應用程式能處理 Paddle webhook，請務必[在 Paddle 控制面板中設定 webhook URL](https://vendors.paddle.com/notifications-v2)。根據預設，Cashier 的 webhook 控制器會回應 `/paddle/webhook` URL 路徑。您應該在 Paddle 控制面板中啟用的所有 webhook 完整清單如下：

- Customer Updated
- Transaction Completed
- Transaction Updated
- Subscription Created
- Subscription Updated
- Subscription Paused
- Subscription Canceled

> [!WARNING]
> 請確保您使用 Cashier 隨附的 [webhook 簽章驗證](/docs/{{version}}/cashier-paddle#verifying-webhook-signatures)中介層來保護傳入的請求。

<a name="webhooks-csrf-protection"></a>
#### Webhook 與 CSRF 保護

由於 Paddle webhook 需要繞過 Laravel 的 [CSRF 保護](/docs/{{version}}/csrf)，您應該確保 Laravel 不會嘗試驗證傳入的 Paddle webhook 的 CSRF 權杖。為達成此目的，您應該在應用程式的 `bootstrap/app.php` 檔案中將 `paddle/*` 排除在 CSRF 保護之外：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'paddle/*',
    ]);
})
```

<a name="webhooks-local-development"></a>
#### Webhook 與本地開發

為了讓 Paddle 能在本地開發期間傳送 webhook 給您的應用程式，您需要透過網站分享服務（例如 [Ngrok](https://ngrok.com/) 或 [Expose](https://expose.dev/docs/introduction)）公開您的應用程式。如果您使用 [Laravel Sail](/docs/{{version}}/sail) 在本地開發應用程式，您可以使用 Sail 的[網站分享指令](/docs/{{version}}/sail#sharing-your-site)。

<a name="defining-webhook-event-handlers"></a>
### 定義 Webhook 事件處理常式

Cashier 會自動處理失敗收費時的訂閱取消以及其他常見的 Paddle webhook。不過，如果您有其他想處理的 webhook 事件，您可以透過監聽 Cashier 派送的下列事件來處理：

- `Laravel\Paddle\Events\WebhookReceived`
- `Laravel\Paddle\Events\WebhookHandled`

這兩個事件都包含 Paddle webhook 的完整酬載。例如，如果您想處理 `transaction.billed` webhook，您可以註冊一個[監聽器](/docs/{{version}}/events#defining-listeners)來處理該事件：

```php
<?php

namespace App\Listeners;

use Laravel\Paddle\Events\WebhookReceived;

class PaddleEventListener
{
    /**
     * Handle received Paddle webhooks.
     */
    public function handle(WebhookReceived $event): void
    {
        if ($event->payload['event_type'] === 'transaction.billed') {
            // Handle the incoming event...
        }
    }
}
```

Cashier 也會發出專用於所接收 webhook 類型的事件。除了來自 Paddle 的完整酬載之外，它們還包含用於處理該 webhook 的相關模型，例如可計費模型、訂閱或收據：

<div class="content-list" markdown="1">

- `Laravel\Paddle\Events\CustomerUpdated`
- `Laravel\Paddle\Events\TransactionCompleted`
- `Laravel\Paddle\Events\TransactionUpdated`
- `Laravel\Paddle\Events\SubscriptionCreated`
- `Laravel\Paddle\Events\SubscriptionUpdated`
- `Laravel\Paddle\Events\SubscriptionPaused`
- `Laravel\Paddle\Events\SubscriptionCanceled`

</div>

您也可以透過在應用程式的 `.env` 檔案中定義 `CASHIER_WEBHOOK` 環境變數，來覆寫預設的內建 webhook 路由。此值應為您 webhook 路由的完整 URL，且需要與您在 Paddle 控制面板中設定的 URL 相符：

```ini
CASHIER_WEBHOOK=https://example.com/my-paddle-webhook-url
```

<a name="verifying-webhook-signatures"></a>
### 驗證 Webhook 簽章

為了保護您的 webhook，您可以使用 [Paddle 的 webhook 簽章](https://developer.paddle.com/webhooks/signature-verification)。為方便起見，Cashier 會自動包含一個中介層，用於驗證傳入的 Paddle webhook 請求是否有效。

若要啟用 webhook 驗證，請確保應用程式的 `.env` 檔案中已定義 `PADDLE_WEBHOOK_SECRET` 環境變數。webhook 密鑰可以從您的 Paddle 帳戶控制面板取得。

<a name="single-charges"></a>
## 單次收費

<a name="charging-for-products"></a>
### 為產品收費

如果您想為客戶起始產品購買，您可以使用可計費模型執行個體上的 `checkout` 方法，為該購買產生結帳工作階段。`checkout` 方法接受一個或多個價格 ID。如有需要，可以使用關聯式陣列來提供所要購買產品的數量：

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $request->user()->checkout(['pri_tshirt', 'pri_socks' => 5]);

    return view('buy', ['checkout' => $checkout]);
});
```

產生結帳工作階段後，您可以使用 Cashier 提供的 `paddle-button` [Blade 元件](#overlay-checkout)，讓使用者檢視 Paddle 結帳小工具並完成購買：

```blade
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Buy
</x-paddle-button>
```

結帳工作階段有一個 `customData` 方法，允許您將任何想要的自訂資料傳遞至底層的交易建立作業。請參閱 [Paddle 的說明文件](https://developer.paddle.com/build/transactions/custom-data)以進一步瞭解傳遞自訂資料時可用的選項：

```php
$checkout = $user->checkout('pri_tshirt')
    ->customData([
        'custom_option' => $value,
    ]);
```

<a name="refunding-transactions"></a>
### 退還交易

退還交易會將退款金額退還至您客戶在購買時所使用的付款方式。如果您需要退還 Paddle 購買，您可以使用 `Cashier\Paddle\Transaction` 模型上的 `refund` 方法。此方法接受原因作為第一個引數，以及要退款的一個或多個價格 ID，並可選擇性地以關聯式陣列提供金額。您可以使用 `transactions` 方法取得特定可計費模型的交易。

例如，想像我們想退還一筆包含價格 `pri_123` 和 `pri_456` 的特定交易。我們想全額退還 `pri_123`，但只退還 `pri_456` 兩美元：

```php
use App\Models\User;

$user = User::find(1);

$transaction = $user->transactions()->first();

$response = $transaction->refund('Accidental charge', [
    'pri_123', // Fully refund this price...
    'pri_456' => 200, // Only partially refund this price...
]);
```

上方範例會退還交易中的特定明細項目。如果您想退還整筆交易，只需提供原因：

```php
$response = $transaction->refund('Accidental charge');
```

如需更多關於退款的資訊，請參閱 [Paddle 的退款說明文件](https://developer.paddle.com/build/transactions/create-transaction-adjustments)。

> [!WARNING]
> 退款必須一律先經 Paddle 核准才能完全處理。

<a name="crediting-transactions"></a>
### 折抵交易

就像退款一樣，您也可以折抵交易。折抵交易會將款項加入客戶的餘額，以便用於未來的購買。折抵交易只能針對手動收取的交易執行，而不能針對自動收取的交易（例如訂閱），因為 Paddle 會自動處理訂閱折抵：

```php
$transaction = $user->transactions()->first();

// Credit a specific line item fully...
$response = $transaction->credit('Compensation', 'pri_123');
```

如需更多資訊，請[參閱 Paddle 關於折抵的說明文件](https://developer.paddle.com/build/transactions/create-transaction-adjustments)。

> [!WARNING]
> 折抵只能套用於手動收取的交易。自動收取的交易會由 Paddle 自行折抵。

<a name="transactions"></a>
## 交易

您可以透過 `transactions` 屬性輕鬆取得可計費模型的交易陣列：

```php
use App\Models\User;

$user = User::find(1);

$transactions = $user->transactions;
```

交易代表您產品與購買的付款，並附有發票。只有已完成的交易會儲存在您應用程式的資料庫中。

列示客戶的交易時，您可以使用交易執行個體的方法來顯示相關的付款資訊。例如，您可能想在表格中列出每筆交易，讓使用者能輕鬆下載任何發票：

```html
<table>
    @foreach ($transactions as $transaction)
        <tr>
            <td>{{ $transaction->billed_at->toFormattedDateString() }}</td>
            <td>{{ $transaction->total() }}</td>
            <td>{{ $transaction->tax() }}</td>
            <td><a href="{{ route('download-invoice', $transaction->id) }}" target="_blank">Download</a></td>
        </tr>
    @endforeach
</table>
```

`download-invoice` 路由可能如下所示：

```php
use Illuminate\Http\Request;
use Laravel\Paddle\Transaction;

Route::get('/download-invoice/{transaction}', function (Request $request, Transaction $transaction) {
    return $transaction->redirectToInvoicePdf();
})->name('download-invoice');
```

<a name="past-and-upcoming-payments"></a>
### 過去與即將到來的付款

您可以使用 `lastPayment` 和 `nextPayment` 方法取得並顯示客戶週期性訂閱的過去或即將到來的付款：

```php
use App\Models\User;

$user = User::find(1);

$subscription = $user->subscription();

$lastPayment = $subscription->lastPayment();
$nextPayment = $subscription->nextPayment();
```

這兩個方法都會傳回 `Laravel\Paddle\Payment` 的執行個體；不過，當交易尚未透過 webhook 同步時，`lastPayment` 會傳回 `null`，而當計費週期已結束時（例如訂閱已被取消），`nextPayment` 會傳回 `null`：

```blade
Next payment: {{ $nextPayment->amount() }} due on {{ $nextPayment->date()->format('d/m/Y') }}
```

<a name="testing"></a>
## 測試

在測試時，您應該手動測試您的計費流程，以確保您的整合運作如預期。

對於自動化測試（包括在 CI 環境中執行的測試），您可以使用 [Laravel 的 HTTP 用戶端](/docs/{{version}}/http-client#testing)來模擬對 Paddle 發出的 HTTP 呼叫。雖然這不會測試來自 Paddle 的實際回應，但它確實提供了一種在不實際呼叫 Paddle API 的情況下測試應用程式的方法。
