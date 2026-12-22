# Laravel Cashier (Stripe)

- [簡介](#introduction)
- [升級 Cashier](#upgrading-cashier)
- [安裝](#installation)
- [設定](#configuration)
    - [可計費模型](#billable-model)
    - [API 金鑰](#api-keys)
    - [貨幣設定](#currency-configuration)
    - [稅金設定](#tax-configuration)
    - [日誌記錄](#logging)
    - [使用自訂模型](#using-custom-models)
- [快速入門](#quickstart)
    - [銷售產品](#quickstart-selling-products)
    - [銷售訂閱](#quickstart-selling-subscriptions)
- [客戶](#customers)
    - [取得客戶](#retrieving-customers)
    - [建立客戶](#creating-customers)
    - [更新客戶](#updating-customers)
    - [餘額](#balances)
    - [稅務 ID](#tax-ids)
    - [將客戶資料同步至 Stripe](#syncing-customer-data-with-stripe)
    - [帳務入口網站](#billing-portal)
- [付款方式](#payment-methods)
    - [儲存付款方式](#storing-payment-methods)
    - [取得付款方式](#retrieving-payment-methods)
    - [付款方式是否存在](#payment-method-presence)
    - [更新預設付款方式](#updating-the-default-payment-method)
    - [新增付款方式](#adding-payment-methods)
    - [刪除付款方式](#deleting-payment-methods)
- [訂閱](#subscriptions)
    - [建立訂閱](#creating-subscriptions)
    - [檢查訂閱狀態](#checking-subscription-status)
    - [變更價格](#changing-prices)
    - [訂閱數量](#subscription-quantity)
    - [含多個產品的訂閱](#subscriptions-with-multiple-products)
    - [多個訂閱](#multiple-subscriptions)
    - [依用量計費](#usage-based-billing)
    - [訂閱稅金](#subscription-taxes)
    - [訂閱錨定日期](#subscription-anchor-date)
    - [取消訂閱](#cancelling-subscriptions)
    - [恢復訂閱](#resuming-subscriptions)
- [訂閱試用](#subscription-trials)
    - [預先提供付款方式](#with-payment-method-up-front)
    - [不預先提供付款方式](#without-payment-method-up-front)
    - [延長試用](#extending-trials)
- [處理 Stripe Webhook](#handling-stripe-webhooks)
    - [定義 Webhook 事件處理常式](#defining-webhook-event-handlers)
    - [驗證 Webhook 簽章](#verifying-webhook-signatures)
- [單次收費](#single-charges)
    - [簡單收費](#simple-charge)
    - [附發票收費](#charge-with-invoice)
    - [建立 Payment Intent](#creating-payment-intents)
    - [退還收費](#refunding-charges)
- [發票](#invoices)
    - [取得發票](#retrieving-invoices)
    - [即將到來的發票](#upcoming-invoices)
    - [預覽訂閱發票](#previewing-subscription-invoices)
    - [產生發票 PDF](#generating-invoice-pdfs)
- [Checkout](#checkout)
    - [產品 Checkout](#product-checkouts)
    - [單次收費 Checkout](#single-charge-checkouts)
    - [訂閱 Checkout](#subscription-checkouts)
    - [收集稅務 ID](#collecting-tax-ids)
    - [訪客 Checkout](#guest-checkouts)
- [處理付款失敗](#handling-failed-payments)
    - [確認付款](#confirming-payments)
- [強客戶驗證 (SCA)](#strong-customer-authentication)
    - [需要額外確認的付款](#payments-requiring-additional-confirmation)
    - [離線付款通知](#off-session-payment-notifications)
- [Stripe SDK](#stripe-sdk)
- [測試](#testing)

<a name="introduction"></a>
## 簡介

[Laravel Cashier Stripe](https://github.com/laravel/cashier-stripe) 為 [Stripe 的](https://stripe.com)訂閱計費服務提供了表達力強且流暢的介面。它處理了您最不想撰寫的幾乎所有樣板訂閱計費程式碼。除了基本的訂閱管理之外，Cashier 還能處理優惠券、更換訂閱、訂閱「數量」、取消寬限期，甚至產生發票 PDF。

<a name="upgrading-cashier"></a>
## 升級 Cashier

升級到新版 Cashier 時，請務必仔細閱讀[升級指南](https://github.com/laravel/cashier-stripe/blob/16.x/UPGRADE.md)。

> [!WARNING]
> Cashier 使用由您安裝的 `stripe/stripe-php` SDK 版本所固定的 Stripe API 版本。例如，`stripe/stripe-php` 21.x 使用 Stripe API 版本 `2026-08-26.dahlia`。由於 Stripe SDK 的新主要版本通常會針對新的 Stripe API 版本，因此在將 `stripe/stripe-php` 升級到新主要版本之前，您應該先檢閱 [Stripe 的 API 變更日誌](https://docs.stripe.com/changelog)。

<a name="installation"></a>
## 安裝

首先，使用 Composer 套件管理員安裝 Stripe 的 Cashier 套件：

```shell
composer require laravel/cashier
```

安裝套件之後，使用 `vendor:publish` Artisan 指令發佈 Cashier 的遷移：

```shell
php artisan vendor:publish --tag="cashier-migrations"
```

然後，遷移您的資料庫：

```shell
php artisan migrate
```

Cashier 的遷移會在您的 `users` 資料表中新增幾個欄。它們也會建立新的 `subscriptions` 資料表來儲存您客戶的所有訂閱，以及一個 `subscription_items` 資料表來儲存具有多個價格的訂閱。

如果需要的話，您也可以使用 `vendor:publish` Artisan 指令發佈 Cashier 的設定檔：

```shell
php artisan vendor:publish --tag="cashier-config"
```

最後，為了確保 Cashier 正確處理所有 Stripe 事件，請記得[設定 Cashier 的 webhook 處理](#handling-stripe-webhooks)。

> [!WARNING]
> Stripe 建議任何用於儲存 Stripe 識別碼的欄都應區分大小寫。因此，使用 MySQL 時，您應確保 `stripe_id` 欄的定序設定為 `utf8_bin`。更多相關資訊可在 [Stripe 文件](https://stripe.com/docs/upgrades#what-changes-does-stripe-consider-to-be-backwards-compatible)中找到。

<a name="configuration"></a>
## 設定

<a name="billable-model"></a>
### 可計費模型

在使用 Cashier 之前，請將 `Billable` trait 加入您的可計費模型定義中。通常這會是 `App\Models\User` 模型。此 trait 提供了各種方法，讓您能執行常見的帳務工作，例如建立訂閱、套用優惠券以及更新付款方式資訊：

```php
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

Cashier 假設您的可計費模型會是 Laravel 內建的 `App\Models\User` 類別。如果您想變更這點，可以透過 `useCustomerModel` 方法指定不同的模型。此方法通常應在 `AppServiceProvider` 類別的 `boot` 方法中呼叫：

```php
use App\Models\Cashier\User;
use Laravel\Cashier\Cashier;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::useCustomerModel(User::class);
}
```

> [!WARNING]
> 如果您使用的模型不是 Laravel 提供的 `App\Models\User` 模型，則需要發佈並修改所提供的 [Cashier 遷移](#installation)以符合您替代模型的資料表名稱。

<a name="api-keys"></a>
### API 金鑰

接著，您應該在應用程式的 `.env` 檔案中設定您的 Stripe API 金鑰。您可以從 Stripe 控制面板取得 Stripe API 金鑰：

```ini
STRIPE_KEY=your-stripe-key
STRIPE_SECRET=your-stripe-secret
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-secret
```

> [!WARNING]
> 您應確保應用程式的 `.env` 檔案中已定義 `STRIPE_WEBHOOK_SECRET` 環境變數，因為此變數用於確保傳入的 webhook 確實來自 Stripe。

<a name="currency-configuration"></a>
### 貨幣設定

Cashier 的預設貨幣為美元 (USD)。您可以透過在應用程式的 `.env` 檔案中設定 `CASHIER_CURRENCY` 環境變數來變更預設貨幣：

```ini
CASHIER_CURRENCY=eur
```

除了設定 Cashier 的貨幣之外，您也可以指定在發票上格式化金額顯示時所使用的地區設定。在內部，Cashier 使用 [PHP 的 `NumberFormatter` 類別](https://www.php.net/manual/en/class.numberformatter.php)來設定貨幣地區設定：

```ini
CASHIER_CURRENCY_LOCALE=nl_BE
```

> [!WARNING]
> 若要使用 `en` 以外的地區設定，請確保您的伺服器已安裝並設定 `ext-intl` PHP 副檔名。

<a name="tax-configuration"></a>
### 稅金設定

多虧了 [Stripe Tax](https://stripe.com/tax)，可以自動為 Stripe 產生的所有發票計算稅金。您可以在應用程式 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中呼叫 `calculateTaxes` 方法來啟用自動稅金計算：

```php
use Laravel\Cashier\Cashier;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::calculateTaxes();
}
```

一旦啟用稅金計算，任何新訂閱和任何產生的一次性發票都將自動計算稅金。

為了讓此功能正常運作，您客戶的帳務詳細資料（例如客戶名稱、地址和稅務 ID）需要同步到 Stripe。您可以使用 Cashier 提供的[客戶資料同步](#syncing-customer-data-with-stripe)和[稅務 ID](#tax-ids)方法來完成。

<a name="logging"></a>
### 日誌記錄

Cashier 允許您指定在記錄 Stripe 嚴重錯誤時要使用的日誌通道。您可以透過在應用程式的 `.env` 檔案中定義 `CASHIER_LOGGER` 環境變數來指定日誌通道：

```ini
CASHIER_LOGGER=stack
```

由 Stripe API 呼叫產生的例外狀況將透過應用程式的預設日誌通道記錄。

<a name="using-custom-models"></a>
### 使用自訂模型

您可以自由定義自己的模型並繼承對應的 Cashier 模型，以擴充 Cashier 內部使用的模型：

```php
use Laravel\Cashier\Subscription as CashierSubscription;

class Subscription extends CashierSubscription
{
    // ...
}
```

定義模型之後，您可以透過 `Laravel\Cashier\Cashier` 類別指示 Cashier 使用您的自訂模型。通常，您應該在應用程式 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中告知 Cashier 您的自訂模型：

```php
use App\Models\Cashier\Subscription;
use App\Models\Cashier\SubscriptionItem;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::useSubscriptionModel(Subscription::class);
    Cashier::useSubscriptionItemModel(SubscriptionItem::class);
}
```

<a name="quickstart"></a>
## 快速入門

<a name="quickstart-selling-products"></a>
### 銷售產品

> [!NOTE]
> 在使用 Stripe Checkout 之前，您應該在 Stripe 控制面板中定義具有固定價格的產品。此外，您應該[設定 Cashier 的 webhook 處理](#handling-stripe-webhooks)。

透過您的應用程式提供產品與訂閱計費可能令人望而卻步。不過，多虧了 Cashier 和 [Stripe Checkout](https://stripe.com/payments/checkout)，您可以輕鬆建立現代化且穩健的付款整合。

若要向客戶收取非週期性、單次收費產品的費用，我們將使用 Cashier 將客戶導向至 Stripe Checkout，在那裡他們會提供付款詳細資料並確認購買。透過 Checkout 完成付款後，客戶將被重新導向至您應用程式中自選的成功 URL：

```php
use Illuminate\Http\Request;

Route::get('/checkout', function (Request $request) {
    $stripePriceId = 'price_deluxe_album';

    $quantity = 1;

    return $request->user()->checkout([$stripePriceId => $quantity], [
        'success_url' => route('checkout-success'),
        'cancel_url' => route('checkout-cancel'),
    ]);
})->name('checkout');

Route::view('/checkout/success', 'checkout.success')->name('checkout-success');
Route::view('/checkout/cancel', 'checkout.cancel')->name('checkout-cancel');
```

如您在上方範例中所見，我們會使用 Cashier 提供的 `checkout` 方法，將客戶重新導向至 Stripe Checkout 以使用指定的「價格識別碼」。使用 Stripe 時，「價格」指的是[特定產品的已定義價格](https://stripe.com/docs/products-prices/how-products-and-prices-work)。

如有需要，`checkout` 方法會自動在 Stripe 中建立客戶，並將該 Stripe 客戶記錄連結到您應用程式資料庫中對應的使用者。完成結帳工作階段後，客戶將被重新導向至專用的成功或取消頁面，您可以在該頁面向客戶顯示資訊訊息。

<a name="providing-meta-data-to-stripe-checkout"></a>
#### 向 Stripe Checkout 提供中繼資料

銷售產品時，通常會透過您應用程式自訂的 `Cart` 和 `Order` 模型來追蹤已完成的訂單和已購買的產品。將客戶重新導向至 Stripe Checkout 以完成購買時，您可能需要提供現有的訂單識別碼，以便在客戶被重新導向回您的應用程式時，將完成的購買與對應的訂單關聯起來。

為此，您可以提供 `metadata` 陣列給 `checkout` 方法。假設當使用者開始結帳流程時，我們的應用程式中會建立一筆待處理的 `Order`。請記住，此範例中的 `Cart` 和 `Order` 模型僅供說明，並非由 Cashier 提供。您可以根據自己應用程式的需求自由實作這些概念：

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

    return $request->user()->checkout($order->price_ids, [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
        'metadata' => ['order_id' => $order->id],
    ]);
})->name('checkout');
```

如您在上方範例中所見，當使用者開始結帳流程時，我們會將購物車／訂單的所有相關 Stripe 價格識別碼提供給 `checkout` 方法。當然，當客戶加入項目時，將這些項目與「購物車」或訂單關聯起來是您應用程式的責任。我們也透過 `metadata` 陣列將訂單的 ID 提供給 Stripe Checkout 工作階段。最後，我們在 Checkout 成功路由中加入了 `CHECKOUT_SESSION_ID` 範本變數。當 Stripe 將客戶重新導向回您的應用程式時，此範本變數會自動填入 Checkout 工作階段的 ID。

接著，讓我們建立 Checkout 成功路由。這是使用者在透過 Stripe Checkout 完成購買後將被重新導向的路由。在此路由中，我們可以取得 Stripe Checkout 工作階段 ID 和相關的 Stripe Checkout 實例，以便存取我們提供的中繼資料並相應地更新客戶的訂單：

```php
use App\Models\Order;
use Illuminate\Http\Request;
use Laravel\Cashier\Cashier;

Route::get('/checkout/success', function (Request $request) {
    $sessionId = $request->get('session_id');

    if ($sessionId === null) {
        return;
    }

    $session = Cashier::stripe()->checkout->sessions->retrieve($sessionId);

    if ($session->payment_status !== 'paid') {
        return;
    }

    $orderId = $session['metadata']['order_id'] ?? null;

    $order = Order::findOrFail($orderId);

    $order->update(['status' => 'completed']);

    return view('checkout-success', ['order' => $order]);
})->name('checkout-success');
```

請參閱 Stripe 的文件，以了解更多關於 [Checkout 工作階段物件所包含的資料](https://stripe.com/docs/api/checkout/sessions/object)的資訊。

<a name="quickstart-selling-subscriptions"></a>
### 銷售訂閱

> [!NOTE]
> 在使用 Stripe Checkout 之前，您應該在 Stripe 控制面板中定義具有固定價格的產品。此外，您應該[設定 Cashier 的 webhook 處理](#handling-stripe-webhooks)。

透過您的應用程式提供產品與訂閱計費可能令人望而卻步。不過，多虧了 Cashier 和 [Stripe Checkout](https://stripe.com/payments/checkout)，您可以輕鬆建立現代化且穩健的付款整合。

為了解如何使用 Cashier 和 Stripe Checkout 銷售訂閱，讓我們考慮一個簡單情境：一個訂閱服務提供基本月繳（`price_basic_monthly`）和年繳（`price_basic_yearly`）方案。這兩個價格可以分組在 Stripe 控制面板中的「Basic」產品（`pro_basic`）之下。此外，我們的訂閱服務可能會提供 Expert 方案，識別碼為 `pro_expert`。

首先，讓我們了解客戶如何訂閱我們的服務。當然，您可以想像客戶在應用程式的定價頁面上點擊 Basic 方案的「訂閱」按鈕。此按鈕或連結應將使用者導向至一個 Laravel 路由，該路由會為他們選擇的方案建立 Stripe Checkout 工作階段：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_basic_monthly')
        ->trialDays(5)
        ->allowPromotionCodes()
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

如您在上方範例中所見，我們會將客戶重新導向至 Stripe Checkout 工作階段，讓他們能夠訂閱我們的 Basic 方案。在成功結帳或取消後，客戶將被重新導向回我們提供給 `checkout` 方法的 URL。為了知道他們的訂閱實際上是何時開始的（因為某些付款方式需要幾秒鐘處理），我們還需要[設定 Cashier 的 webhook 處理](#handling-stripe-webhooks)。

既然客戶可以開始訂閱，我們需要限制應用程式的某些部分，僅讓已訂閱的使用者存取。當然，我們隨時可以透過 Cashier 的 `Billable` trait 提供的 `subscribed` 方法來判斷使用者目前的訂閱狀態：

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

為了方便，您可能希望建立一個[中介層](/docs/{{version}}/middleware)來判斷傳入的請求是否來自已訂閱的使用者。一旦定義了此中介層，您就可以輕鬆地將其指定給路由，以防止未訂閱的使用者存取該路由：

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
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

一旦定義了中介層，您就可以將其指定給路由：

```php
use App\Http\Middleware\Subscribed;

Route::get('/dashboard', function () {
    // ...
})->middleware([Subscribed::class]);
```

<a name="quickstart-allowing-customers-to-manage-their-billing-plan"></a>
#### 讓客戶管理其計費方案

當然，客戶可能想將訂閱方案變更為其他產品或「層級」。允許這點最簡單的方式是將客戶導向至 Stripe 的[客戶帳務入口網站](https://stripe.com/docs/no-code/customer-portal)，它提供了託管的操作介面，讓客戶可以下載發票、更新付款方式以及變更訂閱方案。

首先，在您的應用程式中定義一個連結或按鈕，將使用者導向至一個 Laravel 路由，我們將用它來啟動帳務入口網站工作階段：

```blade
<a href="{{ route('billing') }}">
    Billing
</a>
```

接著，讓我們定義一個路由，啟動 Stripe 客戶帳務入口網站工作階段並將使用者重新導向至入口網站。`redirectToBillingPortal` 方法接受使用者在離開入口網站時應返回的 URL：

```php
use Illuminate\Http\Request;

Route::get('/billing', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('dashboard'));
})->middleware(['auth'])->name('billing');
```

> [!NOTE]
> 只要您已設定 Cashier 的 webhook 處理，Cashier 就會透過檢查來自 Stripe 的傳入 webhook，自動讓您應用程式中與 Cashier 相關的資料庫資料表保持同步。因此，例如當使用者透過 Stripe 的客戶帳務入口網站取消訂閱時，Cashier 會收到對應的 webhook，並在您應用程式的資料庫中將該訂閱標記為「已取消」。

<a name="customers"></a>
## 客戶

<a name="retrieving-customers"></a>
### 取得客戶

您可以使用 `Cashier::findBillable` 方法依 Stripe ID 取得客戶。此方法會回傳可計費模型的實例：

```php
use Laravel\Cashier\Cashier;

$user = Cashier::findBillable($stripeId);
```

<a name="creating-customers"></a>
### 建立客戶

有時您可能希望在不開始訂閱的情況下建立 Stripe 客戶。您可以使用 `createAsStripeCustomer` 方法來完成：

```php
$stripeCustomer = $user->createAsStripeCustomer();
```

在 Stripe 中建立客戶後，您可以稍後再開始訂閱。您可以提供選用的 `$options` 陣列，以傳入 [Stripe API 支援的任何其他客戶建立參數](https://stripe.com/docs/api/customers/create)：

```php
$stripeCustomer = $user->createAsStripeCustomer($options);
```

如果您想為可計費模型回傳 Stripe 客戶物件，可以使用 `asStripeCustomer` 方法：

```php
$stripeCustomer = $user->asStripeCustomer();
```

如果您想取得指定可計費模型的 Stripe 客戶物件，但不確定該可計費模型是否已經是 Stripe 中的客戶，則可以使用 `createOrGetStripeCustomer` 方法。如果客戶尚不存在，此方法會在 Stripe 中建立新的客戶：

```php
$stripeCustomer = $user->createOrGetStripeCustomer();
```

<a name="updating-customers"></a>
### 更新客戶

有時您可能希望直接以額外資訊更新 Stripe 客戶。您可以使用 `updateStripeCustomer` 方法來完成。此方法接受[Stripe API 支援的客戶更新選項](https://stripe.com/docs/api/customers/update)陣列：

```php
$stripeCustomer = $user->updateStripeCustomer($options);
```

<a name="balances"></a>
### 餘額

Stripe 允許您存入或扣除客戶的「餘額」。之後，此餘額會在新發票中作為貸方或借方。若要檢查客戶的總餘額，您可以使用可計費模型上提供的 `balance` 方法。`balance` 方法會回傳以客戶貨幣格式化後的餘額字串表示：

```php
$balance = $user->balance();
```

若要存入客戶的餘額，您可以提供值給 `creditBalance` 方法。如果需要，您也可以提供描述：

```php
$user->creditBalance(500, 'Premium customer top-up.');
```

提供值給 `debitBalance` 方法將會扣除客戶的餘額：

```php
$user->debitBalance(300, 'Bad usage penalty.');
```

`applyBalance` 方法會為客戶建立新的客戶餘額交易。您可以使用 `balanceTransactions` 方法取得這些交易記錄，這對於提供貸方和借方記錄供客戶檢視可能很有用：

```php
// Retrieve all transactions...
$transactions = $user->balanceTransactions();

foreach ($transactions as $transaction) {
    // Transaction amount...
    $amount = $transaction->amount(); // $2.31

    // Retrieve the related invoice when available...
    $invoice = $transaction->invoice();
}
```

<a name="tax-ids"></a>
### 稅務 ID

Cashier 提供一種簡單的方式來管理客戶的稅務 ID。例如，`taxIds` 方法可用於以集合形式取得指派給客戶的所有[稅務 ID](https://stripe.com/docs/api/customer_tax_ids/object)：

```php
$taxIds = $user->taxIds();
```

您也可以依識別碼取得客戶的特定稅務 ID：

```php
$taxId = $user->findTaxId('txi_belgium');
```

您可以提供有效的[類型](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-type)和值給 `createTaxId` 方法來建立新的稅務 ID：

```php
$taxId = $user->createTaxId('eu_vat', 'BE0123456789');
```

`createTaxId` 方法會立即將 VAT ID 加入客戶的帳戶。[VAT ID 的驗證也是由 Stripe 完成](https://stripe.com/docs/invoicing/customer/tax-ids#validation)，不過這是一個非同步流程。您可以訂閱 `customer.tax_id.updated` webhook 事件並檢查 [VAT ID 的 `verification` 參數](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-verification)來收到驗證更新通知。如需處理 webhook 的更多資訊，請參閱[定義 webhook 處理常式的文件](#handling-stripe-webhooks)。

您可以使用 `deleteTaxId` 方法刪除稅務 ID：

```php
$user->deleteTaxId('txi_belgium');
```

<a name="syncing-customer-data-with-stripe"></a>
### 將客戶資料同步至 Stripe

通常，當您應用程式的使用者更新其姓名、電子郵件地址或其他同時儲存在 Stripe 中的資訊時，您應該通知 Stripe 這些更新。這樣一來，Stripe 儲存的資訊副本就會與您應用程式中的資訊保持同步。

若要自動化這項作業，您可以在可計費模型上定義事件監聽器，對模型的 `updated` 事件做出反應。然後，在事件監聽器中，您可以呼叫模型上的 `syncStripeCustomerDetails` 方法：

```php
use App\Models\User;
use function Illuminate\Events\queueable;

/**
 * The "booted" method of the model.
 */
protected static function booted(): void
{
    static::updated(queueable(function (User $customer) {
        if ($customer->hasStripeId()) {
            $customer->syncStripeCustomerDetails();
        }
    }));
}
```

現在，每次您的客戶模型更新時，其資訊就會與 Stripe 同步。為了方便起見，Cashier 會在初次建立客戶時自動將客戶資訊與 Stripe 同步。

您可以覆寫 Cashier 提供的各種方法，自訂用於將客戶資訊同步至 Stripe 的欄。例如，您可以覆寫 `stripeName` 方法，自訂 Cashier 將客戶資訊同步至 Stripe 時應視為客戶「名稱」的屬性：

```php
/**
 * Get the customer name that should be synced to Stripe.
 */
public function stripeName(): string|null
{
    return $this->company_name;
}
```

同樣地，您可以覆寫 `stripeEmail`、`stripePhone`（最多 20 個字元）、`stripeAddress` 和 `stripePreferredLocales` 方法。這些方法會在[更新 Stripe 客戶物件](https://stripe.com/docs/api/customers/update)時將資訊同步到其對應的客戶參數。如果您想完全控制客戶資訊的同步流程，可以覆寫 `syncStripeCustomerDetails` 方法。

<a name="billing-portal"></a>
### 帳務入口網站

Stripe 提供[一種簡單的方式來設定帳務入口網站](https://stripe.com/docs/billing/subscriptions/customer-portal)，讓您的客戶可以管理訂閱、付款方式並檢視帳務歷史記錄。您可以從控制器或路由呼叫可計費模型上的 `redirectToBillingPortal` 方法，將使用者重新導向至帳務入口網站：

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal();
});
```

根據預設，當使用者完成訂閱管理後，他們可以透過 Stripe 帳務入口網站中的連結返回您應用程式的 `home` 路由。您可以將 URL 作為引數傳遞給 `redirectToBillingPortal` 方法，提供使用者應返回的自訂 URL：

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('billing'));
});
```

如果您想產生帳務入口網站的 URL 而不產生 HTTP 重新導向回應，可以呼叫 `billingPortalUrl` 方法：

```php
$url = $request->user()->billingPortalUrl(route('billing'));
```

<a name="payment-methods"></a>
## 付款方式

<a name="storing-payment-methods"></a>
### 儲存付款方式

為了使用 Stripe 建立訂閱或執行「一次性」收費，您的應用程式需要安全地向客戶收集付款詳細資料。完成此作業的方法會依您打算儲存付款方式以供未來訂閱使用，還是立即處理單次收費而有所不同，因此我們將在下方分別探討兩種方式。

Stripe 的 [Payment Element](https://stripe.com/docs/payments/payment-element)可用於支援多種付款方式，例如卡片、Apple Pay、Google Pay 和 iDEAL。

<a name="payment-element-for-subscriptions"></a>
#### 訂閱用的 Payment Element

首先，建立 Setup Intent 並將其傳遞給您的視圖：

```php
return view('subscribe', [
    'intent' => $user->createSetupIntent()
]);
```

使用 Setup Intent 的 `client_secret` 掛載 Payment Element：

```html
<div id="payment-element"></div>
<button id="submit">Subscribe</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $intent->client_secret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmSetup({
            elements,
            confirmParams: {
                return_url: '{{ route("subscription.complete") }}',
            },
        });

        if (error) {
            // Display "error.message" to the user...
        }
    });
</script>
```

在 Stripe 重新導向到您的 `return_url` 之後，`setup_intent` ID 將可作為查詢字串參數使用。您可以使用此值來取得付款方式並建立訂閱：

```php
use Illuminate\Http\Request;

Route::get('/subscription/complete', function (Request $request) {
    $setupIntent = $request->user()->findSetupIntent(
        $request->setup_intent
    );

    $paymentMethod = $setupIntent->payment_method;

    $request->user()
        ->newSubscription('default', 'price_xxx')
        ->create($paymentMethod);

    return redirect('/dashboard');
})->name('subscription.complete');
```

如果您使用 Payment Element 來更新客戶的預設付款方式而不是建立訂閱，您可以將付款方式識別碼傳遞給 [`updateDefaultPaymentMethod`](#updating-the-default-payment-method) 方法。

<a name="payment-element-for-single-charges"></a>
#### 單次收費用的 Payment Element

對於一次性付款，請使用 Cashier 的 `pay` 方法建立 Payment Intent。通常，您應該將 Payment Intent ID 儲存在應用程式中對應的訂單上，以便在 Stripe 將客戶重新導向回您的應用程式後取得該訂單。下列範例假設您的應用程式有一個具有 `user_id`、`amount`、`status` 和 `stripe_payment_intent_id` 欄的 `Order` 模型：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $amount = 1000;

    $payment = $request->user()->pay($amount);

    $order = Order::create([
        'user_id' => $request->user()->id,
        'amount' => $amount,
        'status' => 'pending',
        'stripe_payment_intent_id' => $payment->id,
    ]);

    return view('checkout', [
        'clientSecret' => $payment->client_secret,
        'order' => $order,
    ]);
});
```

然後，掛載 Payment Element 並確認付款：

```html
<div id="payment-element"></div>
<button id="submit">Pay Now</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $clientSecret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmPayment({
            elements,
            confirmParams: {
                return_url: '{{ route("payment.complete") }}',
            },
        });

        if (error) {
            // Display "error.message" to the user...
        }
    });
</script>
```

重新導向之後，您可以使用 `payment_intent` 查詢字串參數來取得對應的訂單和 Payment Intent。在履行訂單之前，您應驗證該訂單屬於已驗證的客戶，且 Payment Intent 屬於已驗證的客戶並已成功：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/payment/complete', function (Request $request) {
    $order = Order::where('user_id', $request->user()->id)
        ->where('stripe_payment_intent_id', $request->payment_intent)
        ->firstOrFail();

    $paymentIntent = $request->user()
        ->stripe()
        ->paymentIntents
        ->retrieve($request->payment_intent);

    if ($paymentIntent->customer === $request->user()->stripe_id &&
        $paymentIntent->status === 'succeeded') {
        $order->update(['status' => 'paid']);

        // Fulfill the order...
    }

    return redirect('/dashboard');
})->name('payment.complete');
```

<a name="retrieving-payment-methods"></a>
### 取得付款方式

可計費模型實例上的 `paymentMethods` 方法會回傳 `Laravel\Cashier\PaymentMethod` 實例的集合：

```php
$paymentMethods = $user->paymentMethods();
```

根據預設，此方法會回傳所有類型的付款方式。若要取得特定類型的付款方式，您可以將 `type` 作為引數傳遞給該方法：

```php
$paymentMethods = $user->paymentMethods('sepa_debit');
```

若要取得客戶的預設付款方式，可以使用 `defaultPaymentMethod` 方法：

```php
$paymentMethod = $user->defaultPaymentMethod();
```

您可以使用 `findPaymentMethod` 方法取得附加到可計費模型的特定付款方式：

```php
$paymentMethod = $user->findPaymentMethod($paymentMethodId);
```

<a name="payment-method-presence"></a>
### 付款方式是否存在

若要判斷可計費模型的帳戶是否附加了預設付款方式，請呼叫 `hasDefaultPaymentMethod` 方法：

```php
if ($user->hasDefaultPaymentMethod()) {
    // ...
}
```

您可以使用 `hasPaymentMethod` 方法判斷可計費模型的帳戶是否至少附加了一個付款方式：

```php
if ($user->hasPaymentMethod()) {
    // ...
}
```

此方法會判斷可計費模型是否有任何付款方式。若要判斷模型是否存在特定類型的付款方式，您可以將 `type` 作為引數傳遞給該方法：

```php
if ($user->hasPaymentMethod('sepa_debit')) {
    // ...
}
```

<a name="updating-the-default-payment-method"></a>
### 更新預設付款方式

`updateDefaultPaymentMethod` 方法可用於更新客戶的預設付款方式資訊。此方法接受 Stripe 付款方式識別碼，並將新的付款方式指派為預設帳務付款方式：

```php
$user->updateDefaultPaymentMethod($paymentMethod);
```

若要將您的預設付款方式資訊與 Stripe 中客戶的預設付款方式資訊同步，您可以使用 `updateDefaultPaymentMethodFromStripe` 方法：

```php
$user->updateDefaultPaymentMethodFromStripe();
```

> [!WARNING]
> 客戶的預設付款方式只能用於開立發票和建立新訂閱。由於 Stripe 的限制，它可能無法用於單次收費。

<a name="adding-payment-methods"></a>
### 新增付款方式

若要新增付款方式，您可以在可計費模型上呼叫 `addPaymentMethod` 方法，並傳遞付款方式識別碼：

```php
$user->addPaymentMethod($paymentMethod);
```

> [!NOTE]
> 若要了解如何取得付款方式識別碼，請參閱[付款方式儲存文件](#storing-payment-methods)。

<a name="deleting-payment-methods"></a>
### 刪除付款方式

若要刪除付款方式，您可以在要刪除的 `Laravel\Cashier\PaymentMethod` 實例上呼叫 `delete` 方法：

```php
$paymentMethod->delete();
```

`deletePaymentMethod` 方法會從可計費模型刪除特定付款方式：

```php
$user->deletePaymentMethod('pm_visa');
```

`deletePaymentMethods` 方法會刪除可計費模型的所有付款方式資訊：

```php
$user->deletePaymentMethods();
```

根據預設，此方法會刪除所有類型的付款方式。若要刪除特定類型的付款方式，您可以將 `type` 作為引數傳遞給該方法：

```php
$user->deletePaymentMethods('sepa_debit');
```

> [!WARNING]
> 如果使用者有作用中的訂閱，您的應用程式不應允許他們刪除其預設付款方式。

<a name="subscriptions"></a>
## 訂閱

訂閱提供一種方式來為您的客戶設定定期付款。由 Cashier 管理的 Stripe 訂閱支援多個訂閱價格、訂閱數量、試用等。

<a name="creating-subscriptions"></a>
### 建立訂閱

若要建立訂閱，首先取得可計費模型的實例，通常會是 `App\Models\User` 的實例。取得模型實例後，您可以使用 `newSubscription` 方法來建立模型的訂閱：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription(
        'default', 'price_monthly'
    )->create($request->paymentMethodId);

    // ...
});
```

傳遞給 `newSubscription` 方法的第一個引數應為訂閱的內部類型。如果您的應用程式只提供單一訂閱，您可以將其稱為 `default` 或 `primary`。此訂閱類型僅供應用程式內部使用，不應顯示給使用者。此外，它不應包含空格，且在建立訂閱後絕不應變更。第二個引數是使用者訂閱的特定價格。此值應對應於 Stripe 中價格的識別碼。

`create` 方法接受 [Stripe 付款方式識別碼](#storing-payment-methods)或 Stripe `PaymentMethod` 物件，它會開始訂閱，並以可計費模型的 Stripe 客戶 ID 和其他相關帳務資訊更新您的資料庫。

> [!WARNING]
> 直接將付款方式識別碼傳遞給 `create` 訂閱方法，也會自動將其加入使用者儲存的付款方式中。

<a name="collecting-recurring-payments-via-invoice-emails"></a>
#### 透過發票電子郵件收取定期付款

您可以指示 Stripe 在每次定期付款到期時以電子郵件寄送發票給客戶，而不是自動收取客戶的定期付款。然後，客戶可以在收到發票後手動付款。透過發票收取定期付款時，客戶不需要事先提供付款方式：

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice();
```

客戶在訂閱被取消之前支付發票的時間長度由 `days_until_due` 選項決定。根據預設，這是 30 天；不過，您也可以視需要為此選項提供特定值：

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice([], [
    'days_until_due' => 30
]);
```

<a name="subscription-quantities"></a>
#### 數量

如果您想在建立訂閱時為價格設定特定的[數量](https://stripe.com/docs/billing/subscriptions/quantities)，您應該在建立訂閱之前在訂閱建構器上呼叫 `quantity` 方法：

```php
$user->newSubscription('default', 'price_monthly')
    ->quantity(5)
    ->create($paymentMethod);
```

<a name="additional-details"></a>
#### 其他詳細資料

如果您想指定 Stripe 支援的其他[客戶](https://stripe.com/docs/api/customers/create)或[訂閱](https://stripe.com/docs/api/subscriptions/create)選項，可以將它們作為第二和第三個引數傳遞給 `create` 方法：

```php
$user->newSubscription('default', 'price_monthly')->create($paymentMethod, [
    'email' => $email,
], [
    'metadata' => ['note' => 'Some extra information.'],
]);
```

<a name="coupons"></a>
#### 優惠券

如果您想在建立訂閱時套用優惠券，可以使用 `withCoupon` 方法：

```php
$user->newSubscription('default', 'price_monthly')
    ->withCoupon('code')
    ->create($paymentMethod);
```

或者，如果您想套用 [Stripe 促銷代碼](https://stripe.com/docs/billing/subscriptions/discounts/codes)，可以使用 `withPromotionCode` 方法：

```php
$user->newSubscription('default', 'price_monthly')
    ->withPromotionCode('promo_code_id')
    ->create($paymentMethod);
```

指定的促銷代碼 ID 應為指派給促銷代碼的 Stripe API ID，而不是面向客戶的促銷代碼。如果您需要根據給定的面向客戶促銷代碼尋找促銷代碼 ID，可以使用 `findPromotionCode` 方法：

```php
// Find a promotion code ID by its customer facing code...
$promotionCode = $user->findPromotionCode('SUMMERSALE');

// Find an active promotion code ID by its customer facing code...
$promotionCode = $user->findActivePromotionCode('SUMMERSALE');
```

在上方範例中，回傳的 `$promotionCode` 物件是 `Laravel\Cashier\PromotionCode` 的實例。此類別裝飾了底層的 `Stripe\PromotionCode` 物件。您可以呼叫 `coupon` 方法來取得與該促銷代碼相關的優惠券：

```php
$coupon = $user->findPromotionCode('SUMMERSALE')->coupon();
```

優惠券實例可讓您判斷折扣金額，以及該優惠券是固定折扣還是百分比折扣：

```php
if ($coupon->isPercentage()) {
    return $coupon->percentOff().'%'; // 21.5%
} else {
    return $coupon->amountOff(); // $5.99
}
```

您也可以取得目前套用於客戶或訂閱的折扣：

```php
$discount = $billable->discount();

$discount = $subscription->discount();
```

回傳的 `Laravel\Cashier\Discount` 實例裝飾了底層的 `Stripe\Discount` 物件實例。您可以呼叫 `coupon` 方法取得與此折扣相關的優惠券：

```php
$coupon = $subscription->discount()->coupon();
```

如果您想將新的優惠券或促銷代碼套用至客戶或訂閱，可以透過 `applyCoupon` 或 `applyPromotionCode` 方法來完成：

```php
$billable->applyCoupon('coupon_id');
$billable->applyPromotionCode('promotion_code_id');

$subscription->applyCoupon('coupon_id');
$subscription->applyPromotionCode('promotion_code_id');
```

請記住，您應該使用指派給促銷代碼的 Stripe API ID，而不是面向客戶的促銷代碼。在任何時間，客戶或訂閱只能套用一個優惠券或促銷代碼。

如需此主題的更多資訊，請參閱 Stripe 關於[優惠券](https://stripe.com/docs/billing/subscriptions/coupons)和[促銷代碼](https://stripe.com/docs/billing/subscriptions/coupons/codes)的文件。

<a name="adding-subscriptions"></a>
#### 新增訂閱

如果您想為已有預設付款方式的客戶新增訂閱，可以在訂閱建構器上呼叫 `add` 方法：

```php
use App\Models\User;

$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->add();
```

<a name="creating-subscriptions-from-the-stripe-dashboard"></a>
#### 從 Stripe 控制面板建立訂閱

您也可以從 Stripe 控制面板本身建立訂閱。這樣做時，Cashier 會同步新加入的訂閱並將其類型指派為 `default`。若要自訂指派給控制面板所建立訂閱的訂閱類型，請[定義 webhook 事件處理常式](#defining-webhook-event-handlers)。

此外，您只能透過 Stripe 控制面板建立一種類型的訂閱。如果您的應用程式提供多種使用不同類型的訂閱，則只能透過 Stripe 控制面板新增其中一種類型。

最後，您應始終確保每種您應用程式提供的訂閱類型只新增一個作用中的訂閱。如果客戶有兩個 `default` 訂閱，即使兩者都會同步到您的應用程式資料庫，Cashier 也只會使用最近新增的訂閱。

<a name="checking-subscription-status"></a>
### 檢查訂閱狀態

一旦客戶訂閱了您的應用程式，您可以使用各種方便的方法輕鬆檢查其訂閱狀態。首先，如果客戶有作用中的訂閱，`subscribed` 方法會回傳 `true`，即使該訂閱目前處於試用期內。`subscribed` 方法接受訂閱類型作為第一個引數：

```php
if ($user->subscribed('default')) {
    // ...
}
```

`subscribed` 方法也非常適合用於[路由中介層](/docs/{{version}}/middleware)，讓您可以根據使用者的訂閱狀態來過濾對路由和控制器的存取：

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
        if ($request->user() && ! $request->user()->subscribed('default')) {
            // This user is not a paying customer...
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

如果您想判斷使用者是否仍在試用期內，可以使用 `onTrial` 方法。此方法有助於判斷是否應向使用者顯示其仍在試用期內的警告：

```php
if ($user->subscription('default')->onTrial()) {
    // ...
}
```

`subscribedToProduct` 方法可用於根據給定的 Stripe 產品識別碼，判斷使用者是否已訂閱特定產品。在 Stripe 中，產品是價格的集合。在此範例中，我們將判斷使用者的 `default` 訂閱是否已主動訂閱應用程式的「premium」產品。給定的 Stripe 產品識別碼應對應於 Stripe 控制面板中您的產品識別碼之一：

```php
if ($user->subscribedToProduct('prod_premium', 'default')) {
    // ...
}
```

透過傳遞陣列給 `subscribedToProduct` 方法，您可以判斷使用者的 `default` 訂閱是否已主動訂閱應用程式的「basic」或「premium」產品：

```php
if ($user->subscribedToProduct(['prod_basic', 'prod_premium'], 'default')) {
    // ...
}
```

`subscribedToPrice` 方法可用於判斷客戶的訂閱是否對應於給定的價格 ID：

```php
if ($user->subscribedToPrice('price_basic_monthly', 'default')) {
    // ...
}
```

`recurring` 方法可用於判斷使用者目前是否已訂閱且不再處於試用期內：

```php
if ($user->subscription('default')->recurring()) {
    // ...
}
```

> [!WARNING]
> 如果使用者有兩個相同類型的訂閱，`subscription` 方法一律會回傳最近的訂閱。例如，使用者可能會有兩筆類型為 `default` 的訂閱記錄；不過其中一筆可能是舊的已過期訂閱，而另一筆是目前的現用訂閱。最近的訂閱一律會被回傳，而較舊的訂閱會保留在資料庫中以供歷史檢視。

<a name="cancelled-subscription-status"></a>
#### 已取消訂閱狀態

若要判斷使用者是否曾為作用中的訂閱者但已取消訂閱，您可以使用 `canceled` 方法：

```php
if ($user->subscription('default')->canceled()) {
    // ...
}
```

您也可以判斷使用者是否已取消訂閱，但仍處於「寬限期」直到訂閱完全到期。例如，如果使用者在 3 月 5 日取消了一個原定於 3 月 10 日到期的訂閱，則該使用者在 3 月 10 日之前都處於「寬限期」。請注意，在此期間 `subscribed` 方法仍會回傳 `true`：

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

若要判斷使用者是否已取消訂閱且不再處於「寬限期」內，您可以使用 `ended` 方法：

```php
if ($user->subscription('default')->ended()) {
    // ...
}
```

<a name="incomplete-and-past-due-status"></a>
#### 未完成與逾期狀態

如果訂閱在建立後需要進行次要付款動作，該訂閱會被標記為 `incomplete`。訂閱狀態儲存在 Cashier 的 `subscriptions` 資料庫資料表的 `stripe_status` 欄中。

同樣地，如果在更換價格時需要進行次要付款動作，該訂閱會被標記為 `past_due`。當您的訂閱處於這兩種狀態之一時，在客戶確認付款之前它不會是作用中的。判斷訂閱是否有未完成的付款，可以使用可計費模型或訂閱實例上的 `hasIncompletePayment` 方法來完成：

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

當訂閱有未完成的付款時，您應將使用者導向至 Cashier 的付款確認頁面，並傳遞 `latestPayment` 識別碼。您可以使用訂閱實例上提供的 `latestPayment` 方法來取得此識別碼：

```html
<a href="{{ route('cashier.payment', $subscription->latestPayment()->id) }}">
    Please confirm your payment.
</a>
```

如果您希望訂閱處於 `past_due` 或 `incomplete` 狀態時仍被視為作用中，您可以使用 Cashier 提供的 `keepPastDueSubscriptionsActive` 和 `keepIncompleteSubscriptionsActive` 方法。通常，這些方法應在 `App\Providers\AppServiceProvider` 的 `register` 方法中呼叫：

```php
use Laravel\Cashier\Cashier;

/**
 * Register any application services.
 */
public function register(): void
{
    Cashier::keepPastDueSubscriptionsActive();
    Cashier::keepIncompleteSubscriptionsActive();
}
```

> [!WARNING]
> 當訂閱處於 `incomplete` 狀態時，在付款確認之前無法變更。因此，當訂閱處於 `incomplete` 狀態時，`swap` 和 `updateQuantity` 方法會擲回例外狀況。

<a name="subscription-scopes"></a>
#### 訂閱查詢範圍

大多數訂閱狀態也以查詢範圍的形式提供，讓您可以輕鬆查詢資料庫中處於指定狀態的訂閱：

```php
// Get all active subscriptions...
$subscriptions = Subscription::query()->active()->get();

// Get all of the canceled subscriptions for a user...
$subscriptions = $user->subscriptions()->canceled()->get();
```

可用範圍的完整清單如下：

```php
Subscription::query()->active();
Subscription::query()->canceled();
Subscription::query()->ended();
Subscription::query()->incomplete();
Subscription::query()->notCanceled();
Subscription::query()->notOnGracePeriod();
Subscription::query()->notOnTrial();
Subscription::query()->onGracePeriod();
Subscription::query()->onTrial();
Subscription::query()->pastDue();
Subscription::query()->recurring();
```

<a name="changing-prices"></a>
### 變更價格

客戶訂閱您的應用程式後，有時可能想變更為新的訂閱價格。若要將客戶更換為新價格，請將 Stripe 價格的識別碼傳遞給 `swap` 方法。更換價格時，假設使用者希望在其訂閱先前被取消的情況下重新啟用訂閱。給定的價格識別碼應對應於 Stripe 控制面板中可用的 Stripe 價格識別碼：

```php
use App\Models\User;

$user = App\Models\User::find(1);

$user->subscription('default')->swap('price_yearly');
```

如果客戶正在試用，試用期將會保留。此外，如果訂閱有「數量」，該數量也會保留。

如果您想更換價格並取消客戶目前的任何試用期，可以呼叫 `skipTrial` 方法：

```php
$user->subscription('default')
    ->skipTrial()
    ->swap('price_yearly');
```

如果您想更換價格並立即向客戶開立發票，而不是等到下一個計費週期，您可以使用 `swapAndInvoice` 方法：

```php
$user = User::find(1);

$user->subscription('default')->swapAndInvoice('price_yearly');
```

<a name="prorations"></a>
#### 按比例計費

根據預設，Stripe 在價格之間更換時會按比例計算收費。`noProrate` 方法可用於更新訂閱的價格而不按比例計算收費：

```php
$user->subscription('default')->noProrate()->swap('price_yearly');
```

如需訂閱按比例計費的更多資訊，請參閱 [Stripe 文件](https://stripe.com/docs/billing/subscriptions/prorations)。

> [!WARNING]
> 在 `swapAndInvoice` 方法之前執行 `noProrate` 方法對按比例計費沒有作用。一律會開立發票。

<a name="subscription-quantity"></a>
### 訂閱數量

有時訂閱會受「數量」影響。例如，專案管理應用程式可能按每個專案每月收費 $10。您可以使用 `incrementQuantity` 和 `decrementQuantity` 方法輕鬆增加或減少訂閱數量：

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->incrementQuantity();

// Add five to the subscription's current quantity...
$user->subscription('default')->incrementQuantity(5);

$user->subscription('default')->decrementQuantity();

// Subtract five from the subscription's current quantity...
$user->subscription('default')->decrementQuantity(5);
```

或者，您可以使用 `updateQuantity` 方法設定特定數量：

```php
$user->subscription('default')->updateQuantity(10);
```

`noProrate` 方法可用於更新訂閱的數量而不按比例計算收費：

```php
$user->subscription('default')->noProrate()->updateQuantity(10);
```

如需訂閱數量的更多資訊，請參閱 [Stripe 文件](https://stripe.com/docs/subscriptions/quantities)。

<a name="quantities-for-subscription-with-multiple-products"></a>
#### 含多個產品訂閱的數量

如果您的訂閱是[含多個產品的訂閱](#subscriptions-with-multiple-products)，您應將要增加或減少數量的價格 ID 作為第二個引數傳遞給增加／減少方法：

```php
$user->subscription('default')->incrementQuantity(1, 'price_chat');
```

<a name="subscriptions-with-multiple-products"></a>
### 含多個產品的訂閱

[含多個產品的訂閱](https://stripe.com/docs/billing/subscriptions/multiple-products)可讓您將多個計費產品指派給單一訂閱。例如，假設您正在建立一個客戶服務「服務台」應用程式，其基本訂閱價格為每月 $10，但提供額外每月 $15 的即時聊天附加產品。含多個產品訂閱的資訊儲存在 Cashier 的 `subscription_items` 資料庫資料表中。

您可以將價格陣列作為第二個引數傳遞給 `newSubscription` 方法，為指定訂閱指定多個產品：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', [
        'price_monthly',
        'price_chat',
    ])->create($request->paymentMethodId);

    // ...
});
```

在上方範例中，客戶的 `default` 訂閱將附加兩個價格。這兩個價格將分別依其計費間隔收費。如有需要，您可以使用 `quantity` 方法為每個價格指定特定數量：

```php
$user = User::find(1);

$user->newSubscription('default', ['price_monthly', 'price_chat'])
    ->quantity(5, 'price_chat')
    ->create($paymentMethod);
```

如果您想為現有訂閱新增另一個價格，可以呼叫訂閱的 `addPrice` 方法：

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat');
```

上方範例會新增該價格，客戶將在下一個計費週期為其付費。如果您想立即向客戶收費，可以使用 `addPriceAndInvoice` 方法：

```php
$user->subscription('default')->addPriceAndInvoice('price_chat');
```

如果您想新增具有特定數量的價格，可以將數量作為 `addPrice` 或 `addPriceAndInvoice` 方法的第二個引數傳遞：

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat', 5);
```

您可以使用 `removePrice` 方法從訂閱移除價格：

```php
$user->subscription('default')->removePrice('price_chat');
```

> [!WARNING]
> 您不能移除訂閱上的最後一個價格。相反地，您應該直接取消訂閱。

<a name="swapping-prices"></a>
#### 更換價格

您也可以變更附加到含多個產品訂閱的價格。例如，假設客戶有一個 `price_basic` 訂閱以及一個 `price_chat` 附加產品，而您想將客戶從 `price_basic` 升級為 `price_pro` 價格：

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->swap(['price_pro', 'price_chat']);
```

執行上方範例時，底層具有 `price_basic` 的訂閱項目會被刪除，而具有 `price_chat` 的訂閱項目則會被保留。此外，會建立一個新的 `price_pro` 訂閱項目。

您也可以透過傳遞鍵／值對陣列給 `swap` 方法來指定訂閱項目選項。例如，您可能需要指定訂閱價格的數量：

```php
$user = User::find(1);

$user->subscription('default')->swap([
    'price_pro' => ['quantity' => 5],
    'price_chat'
]);
```

如果您想在訂閱上更換單一價格，可以使用訂閱項目本身的 `swap` 方法來完成。如果您想保留訂閱其他價格上所有現有的中繼資料，這種方法特別有用：

```php
$user = User::find(1);

$user->subscription('default')
    ->findItemOrFail('price_basic')
    ->swap('price_pro');
```

<a name="proration"></a>
#### 按比例計費

根據預設，Stripe 在從含多個產品的訂閱新增或移除價格時會按比例計算收費。如果您想在不按比例計費的情況下進行價格調整，您應該在價格作業上串接 `noProrate` 方法：

```php
$user->subscription('default')->noProrate()->removePrice('price_chat');
```

<a name="swapping-quantities"></a>
#### 數量

如果您想更新個別訂閱價格的數量，可以使用[現有的數量方法](#subscription-quantity)，將價格的 ID 作為額外引數傳遞給該方法：

```php
$user = User::find(1);

$user->subscription('default')->incrementQuantity(5, 'price_chat');

$user->subscription('default')->decrementQuantity(3, 'price_chat');

$user->subscription('default')->updateQuantity(10, 'price_chat');
```

> [!WARNING]
> 當訂閱有多個價格時，`Subscription` 模型上的 `stripe_price` 和 `quantity` 屬性會是 `null`。若要存取個別的價格屬性，您應該使用 `Subscription` 模型上的 `items` 關聯。

<a name="subscription-items"></a>
#### 訂閱項目

當訂閱有多個價格時，它會有多個訂閱「項目」儲存在您資料庫的 `subscription_items` 資料表中。您可以透過訂閱上的 `items` 關聯存取這些項目：

```php
use App\Models\User;

$user = User::find(1);

$subscriptionItem = $user->subscription('default')->items->first();

// Retrieve the Stripe price and quantity for a specific item...
$stripePrice = $subscriptionItem->stripe_price;
$quantity = $subscriptionItem->quantity;
```

您也可以使用 `findItemOrFail` 方法取得特定價格：

```php
$user = User::find(1);

$subscriptionItem = $user->subscription('default')->findItemOrFail('price_chat');
```

<a name="multiple-subscriptions"></a>
### 多個訂閱

Stripe 允許您的客戶同時擁有多個訂閱。例如，您可能經營一家健身房，提供游泳訂閱和舉重訂閱，而每個訂閱可能有不同的定價。當然，客戶應該可以訂閱其中一個或兩個方案。

當您的應用程式建立訂閱時，您可以將訂閱類型提供給 `newSubscription` 方法。類型可以是任何代表使用者所啟動訂閱類型的字串：

```php
use Illuminate\Http\Request;

Route::post('/swimming/subscribe', function (Request $request) {
    $request->user()->newSubscription('swimming')
        ->price('price_swimming_monthly')
        ->create($request->paymentMethodId);

    // ...
});
```

在此範例中，我們為客戶啟動了月繳游泳訂閱。不過，他們之後可能想更換為年繳訂閱。調整客戶的訂閱時，我們可以簡單地更換 `swimming` 訂閱上的價格：

```php
$user->subscription('swimming')->swap('price_swimming_yearly');
```

當然，您也可以完全取消訂閱：

```php
$user->subscription('swimming')->cancel();
```

<a name="usage-based-billing"></a>
### 依用量計費

[依用量計費](https://stripe.com/docs/billing/subscriptions/metered-billing)可讓您根據客戶在計費週期內的產品用量向客戶收費。例如，您可以根據客戶每月傳送的簡訊或電子郵件數量向他們收費。

若要開始使用用量計費，您首先需要在 Stripe 控制面板中建立一個採用[依用量計費模型](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide)和[計量器](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage#configure-meter)的新產品。建立計量器後，儲存相關聯的事件名稱和計量器 ID，您將需要這些資訊來回報和取得用量。然後，使用 `meteredPrice` 方法將計量價格 ID 加入客戶訂閱：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default')
        ->meteredPrice('price_metered')
        ->create($request->paymentMethodId);

    // ...
});
```

您也可以透過 [Stripe Checkout](#checkout) 啟動計量訂閱：

```php
$checkout = Auth::user()
    ->newSubscription('default', [])
    ->meteredPrice('price_metered')
    ->checkout();

return view('your-checkout-view', [
    'checkout' => $checkout,
]);
```

<a name="reporting-usage"></a>
#### 回報用量

當您的客戶使用您的應用程式時，您會向 Stripe 回報其用量，以便準確計費。若要回報計量事件的使用量，您可以使用 `Billable` 模型上的 `reportMeterEvent` 方法：

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent');
```

根據預設，計費期間會加入 1 的「用量數量」。或者，您可以傳遞要加入客戶計費期間用量的特定「用量」金額：

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent', quantity: 15);
```

若要取得客戶針對某個計量器的事件摘要，您可以使用 `Billable` 實例的 `meterEventSummaries` 方法：

```php
$user = User::find(1);

$meterUsage = $user->meterEventSummaries($meterId);

$meterUsage->first()->aggregated_value; // 10
```

請參閱 Stripe 的[計量事件摘要物件文件](https://docs.stripe.com/api/billing/meter-event_summary/object)以了解更多關於計量事件摘要的資訊。

若要[列出所有計量器](https://docs.stripe.com/api/billing/meter/list)，您可以使用 `Billable` 實例的 `meters` 方法：

```php
$user = User::find(1);

$user->meters();
```

<a name="subscription-taxes"></a>
### 訂閱稅金

> [!NOTE]
> 您可以[使用 Stripe Tax 自動計算稅金](#tax-configuration)，而不必手動計算稅率

若要指定使用者支付的訂閱稅率，您應該在可計費模型上實作 `taxRates` 方法，並回傳包含 Stripe 稅率 ID 的陣列。您可以在[您的 Stripe 控制面板](https://dashboard.stripe.com/test/tax-rates)中定義這些稅率：

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<int, string>
 */
public function taxRates(): array
{
    return ['txr_id'];
}
```

`taxRates` 方法可讓您針對個別客戶套用稅率，這對於涵蓋多個國家和稅率的使用者群可能很有幫助。

如果您提供含多個產品的訂閱，您可以透過在可計費模型上實作 `priceTaxRates` 方法，為每個價格定義不同的稅率：

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<string, array<int, string>>
 */
public function priceTaxRates(): array
{
    return [
        'price_monthly' => ['txr_id'],
    ];
}
```

> [!WARNING]
> `taxRates` 方法僅適用於訂閱收費。如果您使用 Cashier 執行「一次性」收費，則需要在當時手動指定稅率。

<a name="syncing-tax-rates"></a>
#### 同步稅率

當變更 `taxRates` 方法回傳的硬式編碼稅率 ID 時，使用者任何現有訂閱的稅金設定將保持不變。如果您希望以新的 `taxRates` 值更新現有訂閱的稅額，您應該在使用者的訂閱實例上呼叫 `syncTaxRates` 方法：

```php
$user->subscription('default')->syncTaxRates();
```

這也會同步含多個產品訂閱的任何項目稅率。如果您的應用程式提供含多個產品的訂閱，您應確保您的可計費模型實作[上方討論的](#subscription-taxes) `priceTaxRates` 方法。

<a name="tax-exemption"></a>
#### 免稅

Cashier 也提供 `isNotTaxExempt`、`isTaxExempt` 和 `reverseChargeApplies` 方法來判斷客戶是否免稅。這些方法會呼叫 Stripe API 以判斷客戶的免稅狀態：

```php
use App\Models\User;

$user = User::find(1);

$user->isTaxExempt();
$user->isNotTaxExempt();
$user->reverseChargeApplies();
```

> [!WARNING]
> 這些方法也可在任何 `Laravel\Cashier\Invoice` 物件上使用。不過，在 `Invoice` 物件上呼叫時，這些方法會判斷發票建立當時的免稅狀態。

<a name="subscription-anchor-date"></a>
### 訂閱錨定日期

根據預設，計費週期的錨定日期是訂閱建立的日期，或者如果使用試用期，則是試用結束的日期。如果您想修改計費錨定日期，可以使用 `anchorBillingCycleOn` 方法：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $anchor = Carbon::parse('first day of next month');

    $request->user()->newSubscription('default', 'price_monthly')
        ->anchorBillingCycleOn($anchor->startOfDay())
        ->create($request->paymentMethodId);

    // ...
});
```

如需管理訂閱計費週期的更多資訊，請參閱 [Stripe 計費週期文件](https://stripe.com/docs/billing/subscriptions/billing-cycle)

<a name="cancelling-subscriptions"></a>
### 取消訂閱

若要取消訂閱，請在使用者的訂閱上呼叫 `cancel` 方法：

```php
$user->subscription('default')->cancel();
```

當訂閱被取消時，Cashier 會自動設定您 `subscriptions` 資料庫資料表中的 `ends_at` 欄。此欄用於得知 `subscribed` 方法應何時開始回傳 `false`。

例如，如果客戶在 3 月 1 日取消訂閱，但該訂閱原定直到 3 月 5 日才結束，則 `subscribed` 方法會持續回傳 `true` 直到 3 月 5 日。這麼做是因為使用者通常被允許繼續使用應用程式直到其計費週期結束。

您可以使用 `onGracePeriod` 方法判斷使用者是否已取消訂閱但仍處於「寬限期」內：

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

如果您想立即取消訂閱，請在使用者的訂閱上呼叫 `cancelNow` 方法：

```php
$user->subscription('default')->cancelNow();
```

如果您想立即取消訂閱，並針對任何尚未開立發票的計量用量或新的／待處理的按比例計費發票項目開立發票，請在使用者的訂閱上呼叫 `cancelNowAndInvoice` 方法：

```php
$user->subscription('default')->cancelNowAndInvoice();
```

您也可以選擇在特定時間點取消訂閱：

```php
$user->subscription('default')->cancelAt(
    now()->plus(days: 10)
);
```

最後，您應始終在刪除相關聯的使用者模型之前取消使用者訂閱：

```php
$user->subscription('default')->cancelNow();

$user->delete();
```

<a name="resuming-subscriptions"></a>
### 恢復訂閱

如果客戶已取消訂閱而您希望恢復，可以在訂閱上呼叫 `resume` 方法。客戶仍必須處於其「寬限期」內才能恢復訂閱：

```php
$user->subscription('default')->resume();
```

如果客戶取消訂閱，然後在訂閱完全到期之前恢復該訂閱，客戶不會立即被收費。相反地，他們的訂閱會重新啟用，並在原本的計費週期被收費。

<a name="subscription-trials"></a>
## 訂閱試用

<a name="with-payment-method-up-front"></a>
### 預先提供付款方式

如果您想向客戶提供試用期，同時仍預先收集付款方式資訊，您應該在建立訂閱時使用 `trialDays` 方法：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', 'price_monthly')
        ->trialDays(10)
        ->create($request->paymentMethodId);

    // ...
});
```

此方法會在資料庫中的訂閱記錄上設定試用期結束日期，並指示 Stripe 在該日期之後才開始向客戶收費。使用 `trialDays` 方法時，Cashier 會覆寫 Stripe 中為該價格設定的任何預設試用期。

> [!WARNING]
> 如果客戶的訂閱未在試用結束日期之前取消，他們會在試用到期後立即被收費，因此您應確保通知使用者其試用結束日期。

`trialUntil` 方法可讓您提供一個 `DateTime` 實例，指定試用期應結束的時間：

```php
use Illuminate\Support\Carbon;

$user->newSubscription('default', 'price_monthly')
    ->trialUntil(Carbon::now()->plus(days: 10))
    ->create($paymentMethod);
```

您可以使用使用者實例的 `onTrial` 方法或訂閱實例的 `onTrial` 方法來判斷使用者是否在試用期內。下列兩個範例是等效的：

```php
if ($user->onTrial('default')) {
    // ...
}

if ($user->subscription('default')->onTrial()) {
    // ...
}
```

您可以使用 `endTrial` 方法立即結束訂閱試用：

```php
$user->subscription('default')->endTrial();
```

若要判斷現有試用是否已到期，您可以使用 `hasExpiredTrial` 方法：

```php
if ($user->hasExpiredTrial('default')) {
    // ...
}

if ($user->subscription('default')->hasExpiredTrial()) {
    // ...
}
```

<a name="defining-trial-days-in-stripe-cashier"></a>
#### 在 Stripe／Cashier 中定義試用天數

您可以選擇在 Stripe 控制面板中定義價格可獲得多少試用天數，或一律使用 Cashier 明確傳遞。如果您選擇在 Stripe 中定義價格的試用天數，您應注意新的訂閱（包括過去曾訂閱過的客戶的新訂閱）一律會獲得試用期，除非您明確呼叫 `skipTrial()` 方法。

<a name="without-payment-method-up-front"></a>
### 不預先提供付款方式

如果您想在不預先收集使用者付款方式資訊的情況下提供試用期，您可以將使用者記錄上的 `trial_ends_at` 欄設定為您想要的試用結束日期。這通常在註冊使用者時完成：

```php
use App\Models\User;

$user = User::create([
    // ...
    'trial_ends_at' => now()->plus(days: 10),
]);
```

> [!WARNING]
> 請確保在可計費模型的類別定義中，為 `trial_ends_at` 屬性新增[日期轉型](/docs/{{version}}/eloquent-mutators#date-casting)。

Cashier 將這種類型的試用稱為「通用試用」，因為它未附加到任何現有訂閱。如果目前日期尚未超過 `trial_ends_at` 的值，可計費模型實例上的 `onTrial` 方法會回傳 `true`：

```php
if ($user->onTrial()) {
    // User is within their trial period...
}
```

當您準備好為使用者建立實際訂閱時，可以如常使用 `newSubscription` 方法：

```php
$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->create($paymentMethod);
```

若要取得使用者的試用結束日期，您可以使用 `trialEndsAt` 方法。如果使用者正在試用，此方法會回傳 Carbon 日期實例；否則回傳 `null`。如果您想取得預設訂閱以外特定訂閱的試用結束日期，也可以傳遞選用的訂閱類型參數：

```php
if ($user->onTrial()) {
    $trialEndsAt = $user->trialEndsAt('main');
}
```

如果您想特別知道使用者是否處於其「通用」試用期內且尚未建立實際訂閱，也可以使用 `onGenericTrial` 方法：

```php
if ($user->onGenericTrial()) {
    // User is within their "generic" trial period...
}
```

<a name="extending-trials"></a>
### 延長試用

`extendTrial` 方法可讓您在訂閱建立後延長訂閱的試用期。如果試用已經到期且客戶已開始被收取訂閱費用，您仍然可以為他們提供延長的試用。在試用期內花費的時間將從客戶的下一次發票中扣除：

```php
use App\Models\User;

$subscription = User::find(1)->subscription('default');

// End the trial 7 days from now...
$subscription->extendTrial(
    now()->plus(days: 7)
);

// Add an additional 5 days to the trial...
$subscription->extendTrial(
    $subscription->trial_ends_at->plus(days: 5)
);
```

<a name="handling-stripe-webhooks"></a>
## 處理 Stripe Webhook

> [!NOTE]
> 您可以在本機開發期間使用 [Stripe CLI](https://stripe.com/docs/stripe-cli)來協助測試 webhook。

Stripe 可以透過 webhook 通知您的應用程式各種事件。根據預設，指向 Cashier webhook 控制器的路由會由 Cashier 服務提供者自動註冊。此控制器會處理所有傳入的 webhook 請求。

根據預設，Cashier webhook 控制器會自動處理取消收費失敗次數過多的訂閱（依您的 Stripe 設定而定）、客戶更新、客戶刪除、訂閱更新以及付款方式變更；不過，正如我們稍後將發現的，您可以擴充此控制器來處理任何您想要的 Stripe webhook 事件。

為確保您的應用程式能處理 Stripe webhook，請務必在 Stripe 控制面板中設定 webhook URL。根據預設，Cashier 的 webhook 控制器會回應 `/stripe/webhook` URL 路徑。您應在 Stripe 控制面板中啟用的所有 webhook 完整清單如下：

- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `customer.updated`
- `customer.deleted`
- `payment_method.automatically_updated`
- `invoice.payment_action_required`
- `invoice.payment_succeeded`

為了方便起見，Cashier 包含一個 `cashier:webhook` Artisan 指令。此指令會在 Stripe 中建立一個 webhook，監聽 Cashier 所需的所有事件：

```shell
php artisan cashier:webhook
```

根據預設，建立的 webhook 會指向由 `APP_URL` 環境變數所定義的 URL，以及 Cashier 內含的 `cashier.webhook` 路由。如果您想使用不同的 URL，可以在呼叫指令時提供 `--url` 選項：

```shell
php artisan cashier:webhook --url "https://example.com/stripe/webhook"
```

建立的 webhook 將使用與 Cashier 相同的 Stripe API 版本，該版本由您安裝的 `stripe/stripe-php` 版本決定。如果您想使用不同的 Stripe 版本，可以提供 `--api-version` 選項：

```shell
php artisan cashier:webhook --api-version="2019-12-03"
```

建立後，該 webhook 會立即生效。如果您想建立 webhook 但希望它停用直到您準備好，可以在呼叫指令時提供 `--disabled` 選項：

```shell
php artisan cashier:webhook --disabled
```

> [!WARNING]
> 請確保使用 Cashier 內含的[webhook 簽章驗證](#verifying-webhook-signatures)中介層來保護傳入的 Stripe webhook 請求。

<a name="webhooks-csrf-protection"></a>
#### Webhook 與 CSRF 保護

由於 Stripe webhook 需要略過 Laravel 的 [CSRF 保護](/docs/{{version}}/csrf)，您應確保 Laravel 不會嘗試驗證傳入的 Stripe webhook 的 CSRF 權杖。為此，您應在應用程式的 `bootstrap/app.php` 檔案中將 `stripe/*` 排除於 CSRF 保護之外：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
    ]);
})
```

<a name="defining-webhook-event-handlers"></a>
### 定義 Webhook 事件處理常式

Cashier 會自動處理收費失敗的訂閱取消以及其他常見的 Stripe webhook 事件。不過，如果您有其他想處理的 webhook 事件，可以透過聆聽 Cashier 派送的下列事件來完成：

- `Laravel\Cashier\Events\WebhookReceived`
- `Laravel\Cashier\Events\WebhookHandled`

這兩個事件都包含 Stripe webhook 的完整酬載。例如，如果您想處理 `invoice.payment_succeeded` webhook，您可以註冊一個[監聽器](/docs/{{version}}/events#defining-listeners)來處理該事件：

```php
<?php

namespace App\Listeners;

use Laravel\Cashier\Events\WebhookReceived;

class StripeEventListener
{
    /**
     * Handle received Stripe webhooks.
     */
    public function handle(WebhookReceived $event): void
    {
        if ($event->payload['type'] === 'invoice.payment_succeeded') {
            // Handle the incoming event...
        }
    }
}
```

<a name="verifying-webhook-signatures"></a>
### 驗證 Webhook 簽章

為了保護您的 webhook，您可以使用 [Stripe 的 webhook 簽章](https://stripe.com/docs/webhooks/signatures)。為了方便起見，Cashier 自動包含一個中介層，用以驗證傳入的 Stripe webhook 請求是否有效。

若要啟用 webhook 驗證，請確保應用程式的 `.env` 檔案中已設定 `STRIPE_WEBHOOK_SECRET` 環境變數。webhook `secret` 可以從您的 Stripe 帳戶控制面板取得。

<a name="single-charges"></a>
## 單次收費

<a name="simple-charge"></a>
### 簡單收費

如果您想使用付款方式識別碼向客戶進行一次性收費，您可以在可計費模型實例上使用 `charge` 方法。如果您需要在處理一次性收費之前向客戶收集付款詳細資料，請參閱[單次收費用的 Payment Element](#payment-element-for-single-charges)文件：

```php
use Illuminate\Http\Request;

Route::post('/purchase', function (Request $request) {
    $payment = $request->user()->charge(
        100, $request->paymentMethodId
    );

    // ...
});
```

`charge` 方法接受陣列作為第三個引數，讓您可以將任何想要的選項傳遞給底層的 Stripe Payment Intent 建立作業。有關建立 Payment Intent 時可用選項的更多資訊，可在 [Stripe 文件](https://stripe.com/docs/api/payment_intents/create)中找到：

```php
$user->charge(100, $paymentMethod, [
    'custom_option' => $value,
]);
```

您也可以在沒有底層客戶或使用者的情況下使用 `charge` 方法。為此，請在應用程式可計費模型的新實例上呼叫 `charge` 方法：

```php
use App\Models\User;

$payment = (new User)->charge(100, $paymentMethod);
```

如果收費失敗，`charge` 方法會擲回例外狀況。如果收費成功，該方法會回傳 `Laravel\Cashier\Payment` 的實例：

```php
try {
    $payment = $user->charge(100, $paymentMethod);
} catch (Exception $e) {
    // ...
}
```

> [!WARNING]
> `charge` 方法接受的付款金額是以您應用程式所使用貨幣的最小單位表示。例如，如果客戶以美元付款，金額應以美分指定。

<a name="charge-with-invoice"></a>
### 附發票收費

有時您可能需要進行一次性收費並向客戶提供 PDF 發票。`invoicePrice` 方法正是讓您這麼做。例如，讓我們為客戶開立五件新 T 恤的發票：

```php
$user->invoicePrice('price_tshirt', 5);
```

該發票會立即向使用者的預設付款方式收費。`invoicePrice` 方法也接受陣列作為第三個引數。此陣列包含發票項目的帳務選項。該方法接受的第四個引數也是陣列，應包含發票本身的帳務選項：

```php
$user->invoicePrice('price_tshirt', 5, [
    'discounts' => [
        ['coupon' => 'SUMMER21SALE']
    ],
], [
    'default_tax_rates' => ['txr_id'],
]);
```

與 `invoicePrice` 類似，您可以使用 `tabPrice` 方法為多個項目（每張發票最多 250 個項目）建立一次性收費，方法是將它們加入客戶的「記帳清單」然後向客戶開立發票。例如，我們可以為客戶開立五件 T 恤和兩個馬克杯的發票：

```php
$user->tabPrice('price_tshirt', 5);
$user->tabPrice('price_mug', 2);
$user->invoice();
```

或者，您可以使用 `invoiceFor` 方法向客戶的預設付款方式進行「一次性」收費：

```php
$user->invoiceFor('One Time Fee', 500);
```

雖然您可以使用 `invoiceFor` 方法，但建議您使用具有預先定義價格的 `invoicePrice` 和 `tabPrice` 方法。這樣一來，您就能在 Stripe 控制面板中取得更好的分析資料，以個別產品為基礎檢視您的銷售情況。

> [!WARNING]
> `invoice`、`invoicePrice` 和 `invoiceFor` 方法會建立 Stripe 發票，該發票會重試失敗的帳務嘗試。如果您不希望發票重試失敗的收費，您需要在第一次收費失敗後使用 Stripe API 關閉它們。

<a name="creating-payment-intents"></a>
### 建立 Payment Intent

您可以透過在可計費模型實例上呼叫 `pay` 方法來建立新的 Stripe payment intent。呼叫此方法會建立一個包裝在 `Laravel\Cashier\Payment` 實例中的 payment intent：

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->pay(
        $request->get('amount')
    );

    return $payment->client_secret;
});
```

建立 payment intent 之後，您可以將 client secret 回傳給應用程式的前端，以便使用者在瀏覽器中完成付款。若要了解更多關於使用 Stripe payment intent 建立完整付款流程的資訊，請參閱 [Stripe 文件](https://stripe.com/docs/payments/accept-a-payment?platform=web)。

使用 `pay` 方法時，Stripe 控制面板中啟用的預設付款方式將可供客戶使用。或者，如果您只想允許使用某些特定付款方式，可以使用 `payWith` 方法：

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->payWith(
        $request->get('amount'), ['card', 'bancontact']
    );

    return $payment->client_secret;
});
```

> [!WARNING]
> `pay` 和 `payWith` 方法接受的付款金額是以您應用程式所使用貨幣的最小單位表示。例如，如果客戶以美元付款，金額應以美分指定。

<a name="refunding-charges"></a>
### 退還收費

如果您需要退還 Stripe 付款，可以使用 `refund` 方法。此方法接受 Stripe Payment Intent ID 作為第一個引數：

```php
$payment = $user->charge(100, $paymentMethodId);

$user->refund($payment->id);
```

<a name="invoices"></a>
## 發票

<a name="retrieving-invoices"></a>
### 取得發票

您可以使用 `invoices` 方法輕鬆取得可計費模型的發票陣列。`invoices` 方法會回傳 `Laravel\Cashier\Invoice` 實例的集合：

```php
$invoices = $user->invoices();
```

如果您想在結果中包含待處理的發票，可以使用 `invoicesIncludingPending` 方法：

```php
$invoices = $user->invoicesIncludingPending();
```

您可以使用 `findInvoice` 方法依 ID 取得特定發票：

```php
$invoice = $user->findInvoice($invoiceId);
```

<a name="displaying-invoice-information"></a>
#### 顯示發票資訊

列出客戶的發票時，您可以使用發票的方法來顯示相關的發票資訊。例如，您可能想在表格中列出每張發票，讓使用者輕鬆下載任何一張：

```blade
<table>
    @foreach ($invoices as $invoice)
        <tr>
            <td>{{ $invoice->date()->toFormattedDateString() }}</td>
            <td>{{ $invoice->total() }}</td>
            <td><a href="/user/invoice/{{ $invoice->id }}">Download</a></td>
        </tr>
    @endforeach
</table>
```

<a name="upcoming-invoices"></a>
### 即將到來的發票

若要取得客戶即將到來的發票，您可以使用 `upcomingInvoice` 方法：

```php
$invoice = $user->upcomingInvoice();
```

同樣地，如果客戶有多個訂閱，您也可以取得特定訂閱即將到來的發票：

```php
$invoice = $user->subscription('default')->upcomingInvoice();
```

<a name="previewing-subscription-invoices"></a>
### 預覽訂閱發票

使用 `previewInvoice` 方法，您可以在進行價格變更之前預覽發票。這將讓您判斷進行指定價格變更時客戶的發票會是什麼樣子：

```php
$invoice = $user->subscription('default')->previewInvoice('price_yearly');
```

您可以傳遞價格陣列給 `previewInvoice` 方法，以預覽具有多個新價格的發票：

```php
$invoice = $user->subscription('default')->previewInvoice(['price_yearly', 'price_metered']);
```

<a name="generating-invoice-pdfs"></a>
### 產生發票 PDF

產生發票 PDF 之前，您應該使用 Composer 安裝 Dompdf 程式庫，這是 Cashier 的預設發票呈現器：

```shell
composer require dompdf/dompdf
```

在路由或控制器內部，您可以使用 `downloadInvoice` 方法產生指定發票的 PDF 下載。此方法會自動產生下載發票所需的適當 HTTP 回應：

```php
use Illuminate\Http\Request;

Route::get('/user/invoice/{invoice}', function (Request $request, string $invoiceId) {
    return $request->user()->downloadInvoice($invoiceId);
});
```

根據預設，發票上的所有資料都來自儲存在 Stripe 中的客戶與發票資料。檔案名稱則依據您的 `app.name` 設定值。不過，您可以提供陣列作為 `downloadInvoice` 方法的第二個引數來自訂部分資料。此陣列可讓您自訂公司與產品詳細資料等資訊：

```php
return $request->user()->downloadInvoice($invoiceId, [
    'vendor' => 'Your Company',
    'product' => 'Your Product',
    'street' => 'Main Str. 1',
    'location' => '2000 Antwerp, Belgium',
    'phone' => '+32 499 00 00 00',
    'email' => 'info@example.com',
    'url' => 'https://example.com',
    'vendorVat' => 'BE123456789',
]);
```

`downloadInvoice` 方法也可以透過其第三個引數使用自訂檔案名稱。此檔案名稱會自動加上 `.pdf` 副檔名：

```php
return $request->user()->downloadInvoice($invoiceId, [], 'my-invoice');
```

<a name="custom-invoice-render"></a>
#### 自訂發票呈現器

Cashier 也可以使用自訂的發票呈現器。根據預設，Cashier 使用 `DompdfInvoiceRenderer` 實作，它利用 [dompdf](https://github.com/dompdf/dompdf) PHP 程式庫來產生 Cashier 的發票。不過，您可以實作 `Laravel\Cashier\Contracts\InvoiceRenderer` 介面來使用任何您想要的呈現器。例如，您可能希望透過對第三方 PDF 呈現服務的 API 呼叫來產生發票 PDF：

```php
use Illuminate\Support\Facades\Http;
use Laravel\Cashier\Contracts\InvoiceRenderer;
use Laravel\Cashier\Invoice;

class ApiInvoiceRenderer implements InvoiceRenderer
{
    /**
     * Render the given invoice and return the raw PDF bytes.
     */
    public function render(Invoice $invoice, array $data = [], array $options = []): string
    {
        $html = $invoice->view($data)->render();

        return Http::get('https://example.com/html-to-pdf', ['html' => $html])->get()->body();
    }
}
```

實作發票呈現器契約後，您應該更新應用程式 `config/cashier.php` 設定檔中的 `cashier.invoices.renderer` 設定值。此設定值應設為您自訂呈現器實作的類別名稱。

<a name="checkout"></a>
## Checkout

Cashier Stripe 也支援 [Stripe Checkout](https://stripe.com/payments/checkout)。Stripe Checkout 透過提供預先建置的託管付款頁面，免去了實作自訂付款頁面的痛苦。

以下文件包含有關如何開始將 Stripe Checkout 與 Cashier 搭配使用的資訊。若要了解更多關於 Stripe Checkout 的資訊，您也應考慮檢閱 [Stripe 自己的 Checkout 文件](https://stripe.com/docs/payments/checkout)。

<a name="product-checkouts"></a>
### 產品 Checkout

您可以使用可計費模型上的 `checkout` 方法，為已在 Stripe 控制面板中建立的現有產品執行結帳。`checkout` 方法會啟動新的 Stripe Checkout 工作階段。根據預設，您必須傳遞 Stripe 價格 ID：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout('price_tshirt');
});
```

如有需要，您也可以指定產品數量：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 15]);
});
```

當客戶造訪此路由時，他們將被重新導向至 Stripe 的 Checkout 頁面。根據預設，當使用者成功完成或取消購買時，他們將被重新導向至您應用程式的 `home` 路由位置，不過您可以使用 `success_url` 和 `cancel_url` 選項指定自訂回呼 URL：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

定義 `success_url` 結帳選項時，您可以指示 Stripe 在呼叫您的 URL 時將結帳工作階段 ID 新增為查詢字串參數。為此，請在 `success_url` 查詢字串中加入字面字串 `{CHECKOUT_SESSION_ID}`。Stripe 會將此預留位置取代為實際的結帳工作階段 ID：

```php
use Illuminate\Http\Request;
use Stripe\Checkout\Session;
use Stripe\Customer;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
    ]);
});

Route::get('/checkout-success', function (Request $request) {
    $checkoutSession = $request->user()->stripe()->checkout->sessions->retrieve($request->get('session_id'));

    return view('checkout.success', ['checkoutSession' => $checkoutSession]);
})->name('checkout-success');
```

<a name="checkout-promotion-codes"></a>
#### 促銷代碼

根據預設，Stripe Checkout 不允許[使用者可兌換的促銷代碼](https://stripe.com/docs/billing/subscriptions/discounts/codes)。幸運的是，有簡單的方式可為您的 Checkout 頁面啟用這些功能。為此，您可以呼叫 `allowPromotionCodes` 方法：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()
        ->allowPromotionCodes()
        ->checkout('price_tshirt');
});
```

<a name="single-charge-checkouts"></a>
### 單次收費 Checkout

您也可以為尚未在 Stripe 控制面板中建立的臨時產品執行簡單收費。為此，您可以使用可計費模型上的 `checkoutCharge` 方法，並傳遞可收費金額、產品名稱和選用的數量。當客戶造訪此路由時，他們將被重新導向至 Stripe 的 Checkout 頁面：

```php
use Illuminate\Http\Request;

Route::get('/charge-checkout', function (Request $request) {
    return $request->user()->checkoutCharge(1200, 'T-Shirt', 5);
});
```

> [!WARNING]
> 使用 `checkoutCharge` 方法時，Stripe 一律會在您的 Stripe 控制面板中建立新產品和價格。因此，我們建議您事先在 Stripe 控制面板中建立產品並改用 `checkout` 方法。

<a name="subscription-checkouts"></a>
### 訂閱 Checkout

> [!WARNING]
> 使用 Stripe Checkout 進行訂閱需要您在 Stripe 控制面板中啟用 `customer.subscription.created` webhook。此 webhook 會在您的資料庫中建立訂閱記錄，並儲存所有相關的訂閱項目。

您也可以使用 Stripe Checkout 啟動訂閱。使用 Cashier 的訂閱建構器方法定義訂閱後，您可以呼叫 `checkout ` 方法。當客戶造訪此路由時，他們將被重新導向至 Stripe 的 Checkout 頁面：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout();
});
```

就像產品結帳一樣，您可以自訂成功和取消 URL：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

當然，您也可以為訂閱結帳啟用促銷代碼：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->allowPromotionCodes()
        ->checkout();
});
```

> [!WARNING]
> 遺憾的是，Stripe Checkout 在啟動訂閱時並不支援所有訂閱計費選項。在訂閱建構器上使用 `anchorBillingCycleOn` 方法、設定按比例計費行為或設定付款行為，在 Stripe Checkout 工作階段中都不會有任何作用。請參閱 [Stripe Checkout Session API 文件](https://stripe.com/docs/api/checkout/sessions/create)以檢視哪些參數可用。

<a name="stripe-checkout-trial-periods"></a>
#### Stripe Checkout 與試用期

當然，您可以在建立將透過 Stripe Checkout 完成的訂閱時定義試用期：

```php
$checkout = Auth::user()->newSubscription('default', 'price_monthly')
    ->trialDays(3)
    ->checkout();
```

不過，試用期必須至少為 48 小時，這是 Stripe Checkout 所支援的最短試用時間。

<a name="stripe-checkout-subscriptions-and-webhooks"></a>
#### 訂閱與 Webhook

請記住，Stripe 和 Cashier 會透過 webhook 更新訂閱狀態，因此當客戶在輸入付款資訊後返回應用程式時，訂閱可能尚未生效。為了處理這種情況，您可能希望顯示一則訊息，告知使用者其付款或訂閱正在等待處理。

<a name="collecting-tax-ids"></a>
### 收集稅務 ID

Checkout 也支援收集客戶的稅務 ID。若要在結帳工作階段上啟用此功能，請在建立工作階段時呼叫 `collectTaxIds` 方法：

```php
$checkout = $user->collectTaxIds()->checkout('price_tshirt');
```

呼叫此方法時，客戶將可使用新的核取方塊，讓他們表示是否以公司身分購買。如果是，他們將有機會提供其稅務 ID 號碼。

> [!NOTE]
> 如果您已在應用程式的服務提供者中設定[自動稅金收集](#tax-configuration)，則此功能會自動啟用，無需呼叫 `collectTaxIds` 方法。

<a name="guest-checkouts"></a>
### 訪客 Checkout

使用 `Checkout::guest` 方法，您可以為應用程式中沒有「帳戶」的訪客啟動結帳工作階段：

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()->create('price_tshirt', [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

與為現有使用者建立結帳工作階段時類似，您可以利用 `Laravel\Cashier\CheckoutBuilder` 實例上提供的其他方法來自訂訪客結帳工作階段：

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()
        ->withPromotionCode('promo-code')
        ->create('price_tshirt', [
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

訪客結帳完成後，Stripe 可以派送 `checkout.session.completed` webhook 事件，因此請務必[設定您的 Stripe webhook](https://dashboard.stripe.com/webhooks)以實際將此事件傳送至您的應用程式。一旦在 Stripe 控制面板中啟用 webhook，您就可以[使用 Cashier 處理 webhook](#handling-stripe-webhooks)。webhook 酬載中包含的物件會是一個[結帳物件](https://stripe.com/docs/api/checkout/sessions/object)，您可以檢查它以履行客戶的訂單。

<a name="handling-failed-payments"></a>
## 處理付款失敗

有時訂閱或單次收費的付款可能會失敗。發生這種情況時，Cashier 會擲回 `Laravel\Cashier\Exceptions\IncompletePayment` 例外狀況，通知您發生了此事。捕獲此例外狀況後，您有兩種處理方式可選擇。

首先，您可以將客戶重新導向至 Cashier 內含的專用付款確認頁面。此頁面已經有一個透過 Cashier 的服務提供者註冊的具名路由。因此，您可以捕獲 `IncompletePayment` 例外狀況並將使用者重新導向至付款確認頁面：

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $subscription = $user->newSubscription('default', 'price_monthly')
        ->create($paymentMethod);
} catch (IncompletePayment $exception) {
    return redirect()->route(
        'cashier.payment',
        [$exception->payment->id, 'redirect' => route('home')]
    );
}
```

在付款確認頁面上，客戶將被要求再次輸入其信用卡資訊，並執行 Stripe 要求的任何其他動作，例如「3D Secure」確認。確認付款後，使用者將被重新導向至上方指定之 `redirect` 參數提供的 URL。重新導向時，URL 會新增 `message`（字串）和 `success`（整數）查詢字串變數。付款頁面目前支援下列付款方式類型：

<div class="content-list" markdown="1">

- 信用卡
- 支付寶
- Bancontact
- BECS 直接扣款
- EPS
- Giropay
- iDEAL
- SEPA 直接扣款

</div>

或者，您可以讓 Stripe 為您處理付款確認。在這種情況下，與其重新導向至付款確認頁面，您可以在 Stripe 控制面板中[設定 Stripe 的自動計費電子郵件](https://dashboard.stripe.com/account/billing/automatic)。不過，如果捕獲 `IncompletePayment` 例外狀況，您仍應告知使用者他們將收到一封包含進一步付款確認指示的電子郵件。

對於使用 `Billable` trait 的模型，下列方法可能會擲回付款例外狀況：`charge`、`invoiceFor` 和 `invoice`。與訂閱互動時，`SubscriptionBuilder` 上的 `create` 方法，以及 `Subscription` 和 `SubscriptionItem` 模型上的 `incrementAndInvoice` 和 `swapAndInvoice` 方法可能會擲回未完成付款例外狀況。

判斷現有訂閱是否有未完成的付款，可以使用可計費模型或訂閱實例上的 `hasIncompletePayment` 方法來完成：

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

您可以透過檢查例外狀況實例上的 `payment` 屬性來得出未完成付款的特定狀態：

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $user->charge(1000, 'pm_card_threeDSecure2Required');
} catch (IncompletePayment $exception) {
    // Get the payment intent status...
    $exception->payment->status;

    // Check specific conditions...
    if ($exception->payment->requiresPaymentMethod()) {
        // ...
    } elseif ($exception->payment->requiresConfirmation()) {
        // ...
    }
}
```

<a name="confirming-payments"></a>
### 確認付款

某些付款方式需要額外資料才能確認付款。例如，SEPA 付款方式在付款過程中需要額外的「授權指令」資料。您可以使用 `withPaymentConfirmationOptions` 方法將此資料提供給 Cashier：

```php
$subscription->withPaymentConfirmationOptions([
    'mandate_data' => '...',
])->swap('price_xxx');
```

您可以參閱 [Stripe API 文件](https://stripe.com/docs/api/payment_intents/confirm)以檢視確認付款時接受的所有選項。

<a name="strong-customer-authentication"></a>
## 強客戶驗證

如果您的企業或您的某位客戶位於歐洲，您將需要遵守歐盟的強客戶驗證 (SCA) 規範。這些規範由歐盟於 2019 年 9 月實施，以防止付款詐欺。幸運的是，Stripe 和 Cashier 已準備好建立符合 SCA 規範的應用程式。

> [!NOTE]
> 在開始之前，請檢閱 [Stripe 關於 PSD2 和 SCA 的指南](https://stripe.com/guides/strong-customer-authentication)以及其[關於新 SCA API 的文件](https://stripe.com/docs/strong-customer-authentication)。

<a name="payments-requiring-additional-confirmation"></a>
### 需要額外確認的付款

SCA 規範通常需要額外驗證才能確認和處理付款。發生這種情況時，Cashier 會擲回 `Laravel\Cashier\Exceptions\IncompletePayment` 例外狀況，通知您需要進行額外驗證。關於如何處理這些例外狀況的更多資訊，可在[處理付款失敗](#handling-failed-payments)的文件中找到。

Stripe 或 Cashier 提供的付款確認畫面可能會針對特定銀行或發卡機構的付款流程量身打造，並可能包含額外的卡片確認、暫時的小額收費、個別裝置驗證或其他形式的驗證。

<a name="incomplete-and-past-due-state"></a>
#### 未完成與逾期狀態

當付款需要額外確認時，訂閱會維持在 `incomplete` 或 `past_due` 狀態，如其 `stripe_status` 資料庫欄所示。一旦付款確認完成且您的應用程式透過 webhook 收到 Stripe 通知，Cashier 會自動啟用客戶的訂閱。

如需 `incomplete` 和 `past_due` 狀態的更多資訊，請參閱[我們關於這些狀態的其他文件](#incomplete-and-past-due-status)。

<a name="off-session-payment-notifications"></a>
### 離線付款通知

由於 SCA 規範要求客戶即使在其訂閱處於作用中狀態時也偶爾驗證其付款詳細資料，Cashier 可以在需要進行離線付款確認時向客戶發送通知。例如，這可能發生在訂閱續約時。您可以透過將 `CASHIER_PAYMENT_NOTIFICATION` 環境變數設為通知類別來啟用 Cashier 的付款通知。根據預設，此通知是停用的。當然，Cashier 內含一個可用於此用途的通知類別，但您也可以視需要提供自己的通知類別：

```ini
CASHIER_PAYMENT_NOTIFICATION=Laravel\Cashier\Notifications\ConfirmPayment
```

為確保離線付款確認通知能夠傳送，請確認您的應用程式已[設定 Stripe webhook](#handling-stripe-webhooks)，且在 Stripe 控制面板中已啟用 `invoice.payment_action_required` webhook。此外，您的 `Billable` 模型也應使用 Laravel 的 `Illuminate\Notifications\Notifiable` trait。

> [!WARNING]
> 即使客戶是手動進行需要額外確認的付款，通知仍會發送。遺憾的是，Stripe 無法得知付款是手動完成還是「離線」完成。不過，如果客戶在已確認付款後造訪付款頁面，他們只會看到「付款成功」訊息。客戶不會被允許意外地確認同一筆付款兩次而產生意外重複收費。

<a name="stripe-sdk"></a>
## Stripe SDK

Cashier 的許多物件都是 Stripe SDK 物件的包裝。如果您想直接與 Stripe 物件互動，您可以使用 `asStripe` 方法方便地取得它們：

```php
$stripeSubscription = $subscription->asStripeSubscription();

$stripeSubscription->application_fee_percent = 5;

$stripeSubscription->save();
```

您也可以使用 `updateStripeSubscription` 方法直接更新 Stripe 訂閱：

```php
$subscription->updateStripeSubscription(['application_fee_percent' => 5]);
```

如果您想直接使用 `Stripe\StripeClient` 用戶端，可以在 `Cashier` 類別上呼叫 `stripe` 方法。例如，您可以使用此方法存取 `StripeClient` 實例並從您的 Stripe 帳戶取得價格清單：

```php
use Laravel\Cashier\Cashier;

$prices = Cashier::stripe()->prices->all();
```

<a name="testing"></a>
## 測試

測試使用 Cashier 的應用程式時，您可以模擬對 Stripe API 的實際 HTTP 請求；不過，這需要您部分重新實作 Cashier 自己的行為。因此，我們建議讓您的測試命中實際的 Stripe API。雖然這樣較慢，但它能提供更高的信心，確保您的應用程式如預期運作，而任何較慢的測試可以放在它們自己的 Pest／PHPUnit 測試群組中。

測試時，請記住 Cashier 本身已經有完善的測試套件，因此您應該只專注於測試自己應用程式的訂閱與付款流程，而不是每個底層 Cashier 行為。

首先，將您的 Stripe 金鑰的**測試**版本新增至 `phpunit.xml` 檔案：

```xml
<env name="STRIPE_SECRET" value="sk_test_<your-key>"/>
```

現在，每當您在測試時與 Cashier 互動，它都會向您的 Stripe 測試環境發送實際的 API 請求。為了方便起見，您應該預先在 Stripe 測試帳戶中填入您可能在測試期間使用的訂閱／價格。

> [!NOTE]
> 為了測試各種計費情境（例如信用卡被拒絕和失敗），您可以使用 Stripe 提供的大量[測試卡號和權杖](https://stripe.com/docs/testing)。
