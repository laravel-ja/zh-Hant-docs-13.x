# 貢獻指南

- [錯誤回報](#bug-reports)
- [支援問題](#support-questions)
- [該送到哪個分支？](#which-branch)
- [編譯後的資源](#compiled-assets)
- [AI 產生的貢獻](#ai-generated-contributions)
- [安全性漏洞](#security-vulnerabilities)
- [程式碼風格](#coding-style)
    - [PHPDoc](#phpdoc)
    - [StyleCI](#styleci)
- [行為準則](#code-of-conduct)

<a name="bug-reports"></a>
## 錯誤回報

為了鼓勵積極協作，Laravel 強烈鼓勵提交解決問題的 pull request，而非 GitHub issue。我們大多數的第一方套件皆已停用 GitHub issue。

如果您發現問題，請建立一個解決該問題的 pull request。您的 pull request 應包含標題，以及問題與其解決方案的清楚描述。您還應盡可能附上相關資訊，以及展示該問題的程式碼範例。pull request 的目標是讓您自己與他人能輕鬆理解問題並驗證修正結果。

如果您不知道如何修正問題，請向編碼代理描述該問題，並讓它嘗試建立 pull request。

pull request 只有在標記為「準備好接受審查」（而非處於「草稿」狀態）且新功能的所有測試都通過時才會被審查。長期擱置、處於「草稿」狀態的非活躍 pull request 將在幾天後被關閉。

Laravel 的原始碼在 GitHub 上管理，每個 Laravel 專案都有各自的儲存庫：

<div class="content-list" markdown="1">

- [Laravel AI SDK](https://github.com/laravel/ai)
- [Laravel 應用程式](https://github.com/laravel/laravel)
- [Laravel Art](https://github.com/laravel/art)
- [Laravel Boost](https://github.com/laravel/boost)
- [Laravel 說明文件](https://github.com/laravel/docs)
- [Laravel Dusk](https://github.com/laravel/dusk)
- [Laravel Cashier Stripe](https://github.com/laravel/cashier)
- [Laravel Cashier Paddle](https://github.com/laravel/cashier-paddle)
- [Laravel Echo](https://github.com/laravel/echo)
- [Laravel Envoy](https://github.com/laravel/envoy)
- [Laravel Folio](https://github.com/laravel/folio)
- [Laravel 框架](https://github.com/laravel/framework)
- [Laravel Horizon](https://github.com/laravel/horizon)
- [Laravel Passport](https://github.com/laravel/passport)
- [Laravel Pennant](https://github.com/laravel/pennant)
- [Laravel Pint](https://github.com/laravel/pint)
- [Laravel Prompts](https://github.com/laravel/prompts)
- [Laravel Reverb](https://github.com/laravel/reverb)
- [Laravel Sail](https://github.com/laravel/sail)
- [Laravel Sanctum](https://github.com/laravel/sanctum)
- [Laravel Scout](https://github.com/laravel/scout)
- [Laravel Socialite](https://github.com/laravel/socialite)
- [Laravel Telescope](https://github.com/laravel/telescope)
- [Laravel 入門套件（Maestro）](https://github.com/laravel/maestro)

</div>

<a name="support-questions"></a>
## 支援問題

Laravel 的 GitHub issue 追蹤器並非用來提供 Laravel 的協助或支援。請改用下列管道之一：

<div class="content-list" markdown="1">

- [GitHub 討論區](https://github.com/laravel/framework/discussions)
- [Laracasts 論壇](https://laracasts.com/discuss)
- [Laravel.io 論壇](https://laravel.io/forum)
- [StackOverflow](https://stackoverflow.com/questions/tagged/laravel)
- [Larachat](https://larachat.co)
- [IRC](https://web.libera.chat/?nick=artisan&channels=#laravel)

</div>

<a name="which-branch"></a>
## 該送到哪個分支？

**所有**錯誤修正都應送到支援錯誤修正的最新版本（目前為 `13.x`）。除非錯誤修正是針對僅存在於即將推出之版本中的功能，否則錯誤修正**絕不**應送到 `master` 分支。

與目前版本**完全向後相容**的**次要**功能，可以送到最新的穩定分支（目前為 `13.x`）。

**重大**新功能或含有破壞性變更的功能，一律應送到 `master` 分支，該分支包含即將推出的版本。

<a name="compiled-assets"></a>
## 編譯後的資源

如果您提交的變更會影響編譯後的檔案，例如 `laravel/laravel` 儲存庫中 `resources/css` 或 `resources/js` 裡的大多數檔案，請不要提交編譯後的檔案。由於這些檔案體積龐大，維護者實際上無法對其進行審查。這可能被利用來將惡意程式碼注入 Laravel。為了防範這種情況，所有編譯後的檔案將由 Laravel 維護者產生並提交。

<a name="ai-generated-contributions"></a>
## AI 產生的貢獻

我們感謝每一份提交給 Laravel 的 pull request。然而，主要內容由 AI 產生、卻未經人工深思熟慮審查與考量的實質貢獻，是不被接受的。

如果您選擇使用 AI 工具協助對框架進行大型或複雜的貢獻，所產生的程式碼在提交前**必須**由您徹底審查、測試並理解。

pull request 的描述**必須**完全由貢獻者撰寫。帶有 AI 產生描述的 pull request 將被關閉。

**大量開立完全由 AI 產生的 issue 或 pull request 將不被容忍。** 這類 pull request 將未經審查即被關閉，提交的貢獻者可能會被封鎖，無法存取該儲存庫。

我們鼓勵貢獻者熟悉現有的程式碼庫、與社群互動，並提交能反映自身理解以及對所解決問題仔細考量的 pull request。

<a name="security-vulnerabilities"></a>
## 安全性漏洞

如果您在 Laravel 中發現安全性漏洞，請寄電子郵件至 <a href="mailto:security@laravel.com">security@laravel.com</a> 與我們的安全性團隊聯絡。所有安全性漏洞都會被迅速處理。

<a name="coding-style"></a>
## 程式碼風格

Laravel 遵循 [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) 程式碼標準與 [PSR-4](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md) 自動載入標準。

<a name="phpdoc"></a>
### PHPDoc

以下是一個有效的 Laravel 說明文件區塊範例。請注意，`@param` 屬性後面接著兩個空格、引數型別、再兩個空格，最後是變數名稱：

```php
/**
 * Register a binding with the container.
 *
 * @param  string|array  $abstract
 * @param  \Closure|string|null  $concrete
 * @param  bool  $shared
 * @return void
 *
 * @throws \Exception
 */
public function bind($abstract, $concrete = null, $shared = false)
{
    // ...
}
```

當 `@param` 或 `@return` 屬性因使用原生型別而顯得多餘時，可以將其移除：

```php
/**
 * Execute the job.
 * [tl! remove]
 * @return void [tl! remove]
 */
public function handle(AudioProcessor $processor): void
{
    // ...
}
```

然而，當原生型別為泛型時，請透過使用 `@param` 或 `@return` 屬性來指定泛型型別：

```php
/**
 * Get the attachments for the message.
 * [tl! add]
 * @return array<int, \Illuminate\Mail\Mailables\Attachment> [tl! add]
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

<a name="styleci"></a>
### StyleCI

如果您的程式碼風格不夠完美，請別擔心！[StyleCI](https://styleci.io/) 會在 pull request 合併後，自動將任何風格修正合併到 Laravel 儲存庫中。這讓我們能專注於貢獻的內容，而不是程式碼風格。

<a name="code-of-conduct"></a>
## 行為準則

Laravel 的行為準則衍生自 Ruby 的行為準則。任何違反行為準則的情況都可向 Taylor Otwell（taylor@laravel.com）回報：

<div class="content-list" markdown="1">

- 參與者將包容不同的觀點。
- 參與者必須確保其言語和行為不含人身攻擊與貶損他人的言論。
- 在解讀他人的言語和行為時，參與者應始終假定其出於善意。
- 任何可合理視為騷擾的行為將不被容忍。

</div>
