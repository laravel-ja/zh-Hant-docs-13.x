# 本地化

- [簡介](#introduction)
    - [發佈語言檔案](#publishing-the-language-files)
    - [設定地區設定](#configuring-the-locale)
    - [複數化語言](#pluralization-language)
- [定義翻譯字串](#defining-translation-strings)
    - [使用短索引鍵](#using-short-keys)
    - [使用翻譯字串作為索引鍵](#using-translation-strings-as-keys)
- [擷取翻譯字串](#retrieving-translation-strings)
    - [取代翻譯字串中的參數](#replacing-parameters-in-translation-strings)
    - [複數化](#pluralization)
- [覆寫套件的語言檔案](#overriding-package-language-files)

<a name="introduction"></a>
## 簡介

> [!NOTE]
> 依照預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想要自訂 Laravel 的語言檔案，可以透過 `lang:publish` Artisan 指令來發佈它們。

Laravel 的本地化功能提供了一種便利的方式來擷取各種語言的文字字串，讓您能夠輕鬆地在應用程式中支援多種語言。

Laravel 提供兩種管理翻譯字串的方式。第一，翻譯字串可以儲存在應用程式 `lang` 目錄內的檔案中。在這個目錄中，可能會為應用程式所支援的每種語言建立子目錄。這是 Laravel 用來管理內建 Laravel 功能（例如驗證錯誤訊息）之翻譯字串的方式：

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

或者，翻譯字串也可以定義在置於 `lang` 目錄內的 JSON 檔案中。採取這種方式時，您的應用程式所支援的每種語言都會在此目錄中有對應的 JSON 檔案。對於擁有大量可翻譯字串的應用程式，建議採用這種方式：

```text
/lang
    en.json
    es.json
```

我們會在本說明文件中討論每種管理翻譯字串的方式。

<a name="publishing-the-language-files"></a>
### 發佈語言檔案

依照預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想要自訂 Laravel 的語言檔案或建立自己的語言檔案，您應該透過 `lang:publish` Artisan 指令來搭建 `lang` 目錄的骨架。`lang:publish` 指令會在您的應用程式中建立 `lang` 目錄，並發佈 Laravel 所使用的一組預設語言檔案：

```shell
php artisan lang:publish
```

<a name="configuring-the-locale"></a>
### 設定地區設定

應用程式的預設語言儲存在 `config/app.php` 設定檔的 `locale` 設定選項中，通常會使用 `APP_LOCALE` 環境變數來設定。您可以自由修改這個值，以符合應用程式的需求。

您也可以設定一個「備援語言」，當預設語言不包含指定的翻譯字串時，就會使用該備援語言。與預設語言相同，備援語言也是在 `config/app.php` 設定檔中設定，其值通常會使用 `APP_FALLBACK_LOCALE` 環境變數來設定。

您可以在執行階段，使用 `App` 門面提供的 `setLocale` 方法，為單一 HTTP 請求修改預設語言：

```php
use Illuminate\Support\Facades\App;

Route::get('/greeting/{locale}', function (string $locale) {
    if (! in_array($locale, ['en', 'es', 'fr'])) {
        abort(400);
    }

    App::setLocale($locale);

    // ...
});
```

<a name="determining-the-current-locale"></a>
#### 判斷目前的地區設定

您可以使用 `App` 門面上的 `currentLocale` 與 `isLocale` 方法，來判斷目前的地區設定，或檢查地區設定是否為指定的值：

```php
use Illuminate\Support\Facades\App;

$locale = App::currentLocale();

if (App::isLocale('en')) {
    // ...
}
```

<a name="pluralization-language"></a>
### 複數化語言

<style>
.code-list-no-flex-break code {
    display: contents !important;
}
</style>

<div class="code-list-no-flex-break">

您可以指示 Laravel 的「複數化工具」（Eloquent 與框架其他部分用來將單數字串轉換成複數字串的工具）改用英文以外的語言。這可以透過在應用程式的某個服務提供者的 `boot` 方法內叫用 `useLanguage` 方法來完成。複數化工具目前支援的語言有：`french`、`norwegian-bokmal`、`portuguese`、`spanish` 與 `turkish`：

</div>

```php
use Illuminate\Support\Pluralizer;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pluralizer::useLanguage('spanish');

    // ...
}
```

> [!WARNING]
> 如果您自訂了複數化工具的語言，您應該明確地定義 Eloquent 模型的[資料表名稱](/docs/{{version}}/eloquent#table-names)。

<a name="defining-translation-strings"></a>
## 定義翻譯字串

<a name="using-short-keys"></a>
### 使用短索引鍵

通常情況下，翻譯字串會儲存在 `lang` 目錄內的檔案中。在這個目錄中，應該為您的應用程式所支援的每種語言建立一個子目錄。這是 Laravel 用來管理內建 Laravel 功能（例如驗證錯誤訊息）之翻譯字串的方式：

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

所有語言檔案都會傳回一個以索引鍵對應字串的陣列。例如：

```php
<?php

// lang/en/messages.php

return [
    'welcome' => 'Welcome to our application!',
];
```

> [!WARNING]
> 對於因地區而有所不同的語言，您應該依照 ISO 15897 來命名語言目錄。例如，英式英文應使用 "en_GB"，而不是 "en-gb"。

<a name="using-translation-strings-as-keys"></a>
### 使用翻譯字串作為索引鍵

對於擁有大量可翻譯字串的應用程式，若以「短索引鍵」定義每個字串，在視圖中參照這些索引鍵時可能會造成混淆，而且為應用程式所支援的每個翻譯字串不斷地想出新的索引鍵也很麻煩。

基於這個原因，Laravel 也支援使用字串的「預設」翻譯作為索引鍵來定義翻譯字串。使用翻譯字串作為索引鍵的語言檔案，會以 JSON 檔案的形式儲存在 `lang` 目錄中。例如，如果您的應用程式有西班牙文翻譯，您應該建立一個 `lang/es.json` 檔案：

```json
{
    "I love programming.": "Me encanta programar."
}
```

#### 索引鍵／檔案衝突

您不應該定義與其他翻譯檔案名稱衝突的翻譯字串索引鍵。例如，當 `nl/action.php` 檔案存在但 `nl.json` 檔案不存在時，為 "NL" 地區設定翻譯 `__('Action')`，會導致翻譯工具傳回 `nl/action.php` 的完整內容。

<a name="retrieving-translation-strings"></a>
## 擷取翻譯字串

您可以使用 `__` 輔助函式，從語言檔案中擷取翻譯字串。如果您使用「短索引鍵」來定義翻譯字串，您應該使用點記法，將包含索引鍵的檔案與索引鍵本身傳遞給 `__` 函式。例如，讓我們從 `lang/en/messages.php` 語言檔案中擷取 `welcome` 翻譯字串：

```php
echo __('messages.welcome');
```

如果指定的翻譯字串不存在，`__` 函式會傳回翻譯字串的索引鍵。因此，以上面的範例來說，如果翻譯字串不存在，`__` 函式會傳回 `messages.welcome`。

如果您使用[預設翻譯字串作為翻譯索引鍵](#using-translation-strings-as-keys)，您應該將字串的預設翻譯傳遞給 `__` 函式；

```php
echo __('I love programming.');
```

同樣地，如果翻譯字串不存在，`__` 函式會傳回傳遞給它的翻譯字串索引鍵。

如果您使用 [Blade 範本引擎](/docs/{{version}}/blade)，您可以使用 `{{ }}` 輸出語法來顯示翻譯字串：

```blade
{{ __('messages.welcome') }}
```

<a name="replacing-parameters-in-translation-strings"></a>
### 取代翻譯字串中的參數

如果您願意，您可以在翻譯字串中定義預留位置。所有預留位置都會加上 `:` 前置詞。例如，您可以定義一個含有名稱預留位置的歡迎訊息：

```php
'welcome' => 'Welcome, :name',
```

在擷取翻譯字串時，若要取代預留位置，您可以將取代項目的陣列作為第二個引數傳遞給 `__` 函式：

```php
echo __('messages.welcome', ['name' => 'dayle']);
```

如果您的預留位置全部都是大寫字母，或者只有第一個字母是大寫，翻譯後的值也會跟著轉成大寫：

```php
'welcome' => 'Welcome, :NAME', // Welcome, DAYLE
'goodbye' => 'Goodbye, :Name', // Goodbye, Dayle
```

> [!WARNING]
> `__` 輔助函式不會跳脫翻譯字串或其取代值。在 Blade 範本中顯示翻譯字串時，您應該使用 `{{ }}` 語法，讓輸出被跳脫。`@lang` 與 `@choice` Blade 指令會像 `{!! !!}` 語法一樣，不跳脫地顯示翻譯字串，因此您應自行跳脫任何由使用者提供的取代值：`@lang('messages.welcome', ['name' => e($user->name)])`。

<a name="object-replacement-formatting"></a>
#### 物件取代格式化

如果您嘗試提供物件作為翻譯預留位置，將會叫用物件的 `__toString` 方法。[__toString](https://www.php.net/manual/en/language.oop5.magic.php#object.tostring) 方法是 PHP 內建的「魔術方法」之一。不過，有時候您可能無法控制特定類別的 `__toString` 方法，例如當您互動的類別屬於第三方程式庫時。

在這些情況下，Laravel 允許您為該特定類型的物件註冊自訂的格式化處理常式。若要完成這件事，您應該叫用翻譯工具的 `stringable` 方法。`stringable` 方法接受一個閉包，該閉包應該以型別提示標明它負責格式化的物件類型。通常，`stringable` 方法應該在應用程式 `AppServiceProvider` 類別的 `boot` 方法內叫用：

```php
use Illuminate\Support\Facades\Lang;
use Money\Money;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Lang::stringable(function (Money $money) {
        return $money->formatTo('en_GB');
    });
}
```

<a name="pluralization"></a>
### 複數化

複數化是一個複雜的問題，因為不同的語言對於複數化有各種複雜的規則；不過，Laravel 可以協助您根據您定義的複數化規則，以不同的方式翻譯字串。使用 `|` 字元，您可以區分字串的單數與複數形式：

```php
'apples' => 'There is one apple|There are many apples',
```

當然，當使用[翻譯字串作為索引鍵](#using-translation-strings-as-keys)時，也支援複數化：

```json
{
    "There is one apple|There are many apples": "Hay una manzana|Hay muchas manzanas"
}
```

您甚至可以建立更複雜的複數化規則，為多個值範圍指定翻譯字串：

```php
'apples' => '{0} There are none|[1,19] There are some|[20,*] There are many',
```

在定義好具有複數化選項的翻譯字串之後，您可以使用 `trans_choice` 函式來擷取指定「計數」所對應的字串。在這個範例中，由於計數大於一，因此會傳回翻譯字串的複數形式：

```php
echo trans_choice('messages.apples', 10);
```

您也可以在複數化字串中定義預留位置屬性。這些預留位置可以透過將陣列作為第三個引數傳遞給 `trans_choice` 函式來取代：

```php
'minutes_ago' => '{1} :value minute ago|[2,*] :value minutes ago',

echo trans_choice('time.minutes_ago', 5, ['value' => 5]);
```

如果您想要顯示傳遞給 `trans_choice` 函式的整數值，您可以使用內建的 `:count` 預留位置：

```php
'apples' => '{0} There are none|{1} There is one|[2,*] There are :count',
```

<a name="overriding-package-language-files"></a>
## 覆寫套件的語言檔案

有些套件可能會隨附自己的語言檔案。與其修改套件的核心檔案來調整這些字串，您可以將檔案放在 `lang/vendor/{package}/{locale}` 目錄中來覆寫它們。

因此，舉例來說，如果您需要覆寫名為 `skyrim/hearthfire` 的套件中 `messages.php` 的英文翻譯字串，您應該將語言檔案放在：`lang/vendor/hearthfire/en/messages.php`。在這個檔案中，您應該只定義您想要覆寫的翻譯字串。任何您未覆寫的翻譯字串，仍然會從套件原始的語言檔案載入。
