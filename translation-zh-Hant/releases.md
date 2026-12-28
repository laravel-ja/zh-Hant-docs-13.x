# 發佈說明

- [版本編號方案](#versioning-scheme)
- [支援政策](#support-policy)
- [Laravel 13](#laravel-13)

<a name="versioning-scheme"></a>
## 版本編號方案

Laravel 與其他第一方套件遵循[語意化版本](https://semver.org)。框架的主要版本每年發佈一次（約在第一季），而次要版本與修補版本則可能每週發佈。次要版本與修補版本**絕不**應包含破壞性變更。

當您的應用程式或套件引用 Laravel 框架或其元件時，您應該一律使用類似 `^13.0` 的版本限制條件，因為 Laravel 的主要版本確實包含破壞性變更。不過，我們致力於始終確保您能在一天或更短的時間內升級至新的主要版本。

<a name="named-arguments"></a>
#### 具名引數

Laravel 的向後相容性指南並未涵蓋[具名引數](https://www.php.net/manual/en/functions.arguments.php#functions.named-arguments)。為了改善 Laravel 程式碼庫，我們可能在必要時選擇重新命名函式引數。因此，呼叫 Laravel 方法時使用具名引數應謹慎為之，並理解參數名稱日後可能會變更。

<a name="support-policy"></a>
## 支援政策

對於所有 Laravel 版本，皆提供 18 個月的錯誤修正與 2 年的安全性修正。對於所有其他程式庫，僅最新的主要版本會收到錯誤修正。此外，請查看 [Laravel 支援的](/docs/{{version}}/database#introduction)資料庫版本。

<div class="overflow-auto">

| 版本 | PHP (*)   | 發佈日期             | 錯誤修正至     | 安全性修正至 |
| ------- |-----------| ------------------- | ------------------- | -------------------- |
| 10      | 8.1 - 8.3 | 2023 年 2 月 14 日 | 2024 年 8 月 6 日    | 2025 年 2 月 4 日   |
| 11      | 8.2 - 8.4 | 2024 年 3 月 12 日 | 2025 年 9 月 3 日    | 2026 年 3 月 12 日     |
| 12      | 8.2 - 8.5 | 2025 年 2 月 24 日 | 2026 年 8 月 13 日   | 2027 年 2 月 24 日  |
| 13      | 8.3 - 8.6 | 2026 年 3 月 17 日 | 2027 年第 3 季             | 2028 年 3 月 17 日     |

</div>

<div class="version-colors">
    <div class="end-of-life">
        <div class="color-box"></div>
        <div>生命週期結束</div>
    </div>
    <div class="security-fixes">
        <div class="color-box"></div>
        <div>僅提供安全性修正</div>
    </div>
</div>

(*) 支援的 PHP 版本

<a name="laravel-13"></a>
## Laravel 13

Laravel 13 延續 Laravel 的年度發佈節奏，重點放在 AI 原生工作流程、更強大的預設值，以及更具表達力的開發者 API。此版本包含第一方 AI 基本項目、JSON:API 資源、語意／向量搜尋功能，以及佇列、快取與安全性方面的漸進式改善。

<a name="minimal-breaking-changes"></a>
### 最小破壞性變更

在此發佈週期中，我們大部分的焦點都放在將破壞性變更減至最低。取而代之的是，我們致力於在整年中持續推出不會破壞現有應用程式的使用體驗改善。

因此，就升級所需投入的心力而言，Laravel 13 的發佈是相對較小的升級，但仍提供大量新功能。有鑑於此，大多數 Laravel 應用程式升級至 Laravel 13 時，可能不需要變更太多應用程式程式碼。

<a name="php-8"></a>
### PHP 8.3

Laravel 13.x 要求最低的 PHP 版本為 8.3。

<a name="ai-sdk"></a>
### Laravel AI SDK

Laravel 13 推出第一方 [Laravel AI SDK](https://laravel.com/ai)，為文字產生、工具呼叫代理、嵌入、音訊、圖片與向量儲存整合提供統一的 API。

透過 AI SDK，您可以建構不依賴特定服務提供者的 AI 功能，同時維持一致且符合 Laravel 原生風格的開發者體驗。

例如，只需一次呼叫即可向基本代理發出提示：

```php
use App\Ai\Agents\SalesCoach;

$response = SalesCoach::make()->prompt('Analyze this sales transcript...');

return (string) $response;
```

Laravel AI SDK 也能產生圖片、音訊與嵌入：

針對視覺產生的使用案例，SDK 提供簡潔的 API，可從自然語言提示建立圖片：

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

針對語音體驗，您可以從文字合成聽起來自然的音訊，用於助理、旁白與無障礙功能：

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

而針對語意搜尋與檢索工作流程，您可以直接從字串產生嵌入：

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

<a name="json-api"></a>
### JSON:API 資源

Laravel 現在已內建第一方 [JSON:API 資源](/docs/{{version}}/eloquent-resources#jsonapi-resources)，讓您能輕鬆傳回符合 JSON:API 規格的回應。

JSON:API 資源會處理資源物件序列化、關聯包含、稀疏欄位集、連結，以及符合 JSON:API 規格的回應標頭。

<a name="request-forgery-protection"></a>
### 請求偽造防護

為提升安全性，Laravel 的[請求偽造防護](/docs/{{version}}/csrf#preventing-csrf-requests)中介層已增強並正式化為 `PreventRequestForgery`，新增可辨識來源的請求驗證，同時維持與以權杖為基礎的 CSRF 防護的相容性。

<a name="queue-routing"></a>
### 佇列路由

Laravel 13 透過 `Queue::route(...)` 新增[依類別進行佇列路由](/docs/{{version}}/queues#queue-routing)，讓您可以在單一集中位置為特定任務定義預設的佇列／連線路由規則：

```php
Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
```

<a name="php-attributes"></a>
### 擴充的 PHP 屬性

Laravel 13 持續擴充整個框架的第一方 PHP 屬性支援，讓常見的設定與行為考量更具宣告性，並能與您的類別和方法放在一起。

值得注意的新增項目包括控制器與授權屬性，例如 [`#[Middleware]`](/docs/{{version}}/controllers#controller-middleware) 與 [`#[Authorize]`](/docs/{{version}}/controllers#authorization-attributes)，以及佇列導向的任務控制，例如 [`#[Tries]`](/docs/{{version}}/queues#max-job-attempts-and-timeout)、[`#[Backoff]`](/docs/{{version}}/queues#dealing-with-failed-jobs)、[`#[Timeout]`](/docs/{{version}}/queues#max-job-attempts-and-timeout) 與 [`#[FailOnTimeout]`](/docs/{{version}}/queues#failing-on-timeout)。

例如，控制器中介層與原則檢查現在可以直接宣告在類別和方法上：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class CommentController
{
    #[Middleware('subscribed')]
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }
}
```

此外，Eloquent、事件、通知、驗證、測試與資源序列化 API 中也導入了更多屬性，讓您在框架更多領域中擁有統一且屬性優先的選項。

<a name="cache-touch"></a>
### 快取 TTL 延長

Laravel 現在已內建 [`Cache::touch(...)`](/docs/{{version}}/cache)，可讓您延長現有快取項目的 TTL，而不必取得並重新儲存其值。

<a name="semantic-search"></a>
### 語意／向量搜尋

Laravel 13 透過原生向量查詢支援、嵌入工作流程，以及記載於[搜尋](/docs/{{version}}/search#semantic-vector-search)、[查詢](/docs/{{version}}/queries#vector-similarity-clauses)與 [AI SDK](/docs/{{version}}/ai-sdk#embeddings) 的相關 API，進一步深化其語意搜尋故事。

這些功能讓您能使用 PostgreSQL + `pgvector` 輕鬆建構 AI 驅動的搜尋體驗，包括直接針對由字串產生的嵌入進行相似度搜尋。

例如，您可以直接從查詢建構器執行語意相似度搜尋：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```
