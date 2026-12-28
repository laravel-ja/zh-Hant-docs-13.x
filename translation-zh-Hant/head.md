# Laravel Head

- [簡介](#introduction)
- [安裝](#installation)
- [快速入門](#quickstart)
- [解析優先順序](#resolution-precedence)
- [定義中繼資料](#defining-metadata)
    - [預設值](#defaults)
    - [路由中繼資料](#route-metadata)
    - [執行階段中繼資料](#runtime-metadata)
    - [錯誤頁面](#error-pages)
- [Open Graph](#open-graph)
    - [X / Twitter 卡片](#twitter-cards)
- [主題色彩](#theme-colors)
- [應用程式中繼資料與圖示](#app-metadata-and-icons)
- [漸進式網頁應用程式](#progressive-web-apps)
- [效能與探索](#performance-and-discovery)
- [自訂標籤](#custom-tags)
- [結構描述](#schemas)
    - [麵包屑](#breadcrumbs)
    - [常見問題](#faqs)
    - [自訂結構描述](#custom-schemas)
- [渲染](#rendering)
    - [Blade](#blade)
    - [Livewire](#livewire)
    - [Inertia](#inertia)

<a name="introduction"></a>
## 簡介

[Laravel Head](https://github.com/laravel/head) 提供流暢的 API，用於管理應用程式的文件 `<head>` 元素，包括標題與 meta 標籤、Open Graph 中繼資料、標準 URL、robots 指令、效能提示與結構化資料。它可與 Blade、Livewire 和 Inertia 搭配運作。

<a name="installation"></a>
## 安裝

您可以使用 Composer 套件管理器來安裝 Laravel Head：

```shell
composer require laravel/head
```

<a name="quickstart"></a>
## 快速入門

在服務提供者中註冊全站預設值：

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->title('Laravel', suffix: ' - Laravel')
    ->description('Build something great.'));
```

在執行階段設定頁面專屬的中繼資料：

```php
Head::title($post->title)
    ->description($post->description);
```

在版面配置中渲染解析後的標籤：

```blade
<head>
    @head
</head>
```

<a name="resolution-precedence"></a>
## 解析優先順序

頁面中繼資料會依五個層級解析，以下按優先順序由低至高列出：

1. 頁面預設值
2. 路由群組中繼資料
3. 路由中繼資料
4. 執行階段中繼資料
5. 錯誤中繼資料

較高的層級會逐欄位取代較低的層級。例如，執行階段的標題會取代路由標題，但不會取代路由的描述。後續各節將說明如何在每個層級設定中繼資料。關於在 Blade、Livewire 和 Inertia 中渲染解析後的中繼資料，請參閱[渲染](#rendering)。

<a name="defining-metadata"></a>
## 定義中繼資料

Laravel Head 可讓您使用全站預設值、路由中繼資料、執行階段呼叫與錯誤頁面定義來定義中繼資料。

<a name="defaults"></a>
### 預設值

在服務提供者中註冊頁面預設值：

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(function (HeadBuilder $head) {
    $head
        ->title('Laravel', suffix: ' - Laravel')
        ->description('Build something great.')
        ->canonical()
        ->og(siteName: 'Laravel', type: OgType::Website)
        ->searchableByRobots()
        ->preconnect('https://fonts.example.com');
});
```

預設值是優先順序最低的頁面中繼資料層。如果沒有任何路由、執行階段或錯誤中繼資料設定標題，`Laravel` 會如原樣渲染。當較高層級設定頁面標題時，會套用繼承的後綴，因此 `Head::title('About')` 會渲染為 `About - Laravel`。若標題應忽略繼承的前綴或後綴，請傳入 `exact: true`。

呼叫 `Head::canonical()` 會使用目前請求的 URL 渲染標準 URL。若要設定明確的 URL，請傳入字串，例如 `Head::canonical('/about')`。標準 URL 預設會正規化為 `https`；若要保留請求的配置，請傳入 `forceHttps: false`。

robots 指令可以原始字串、`RobotsRule` 列舉成員，或混合兩者的清單形式傳入。清單會渲染為以逗號分隔的指令，因此 `Head::robots([RobotsRule::NoIndex, RobotsRule::NoFollow])` 會渲染為 `noindex, nofollow`。

為方便起見，`searchableByRobots` 方法會渲染 `all`，而 `hiddenFromRobots` 方法會渲染 `none`。

<a name="route-metadata"></a>
### 路由中繼資料

您可以直接在路由上定義中繼資料，這對於中繼資料預先已知的半靜態頁面特別有用。

<a name="routes-and-groups"></a>
#### 路由與群組

```php
Route::view('/contact', 'contact')
    ->name('contact')
    ->withHead(
        title: 'Contact Us',
        description: 'Get in touch.',
    );
```

共用路由中繼資料可以在鏈中的任何位置套用至群組：

```php
Route::withHead(robots: 'noindex, nofollow')
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::get('/dashboard', DashboardController::class)
            ->name('dashboard')
            ->withHead(title: 'Dashboard');
    });
```

您也可以為資源路由與單例路由定義中繼資料：

```php
Route::resource('posts', PostController::class)->withHead(
    robots: 'index, follow',
);

Route::singleton('profile', ProfileController::class)->withHead(
    title: 'Your Profile',
);
```

`withHead` 方法透過 Laravel 原生的路由中繼資料 API 儲存純陣列。它等同於呼叫 `metadata` 方法並將屬性巢狀放在 `head` 鍵之下，因此這些中繼資料仍與快取的路由相容。

具名引數刻意僅限於 Laravel Head 內建的路由屬性，以便編輯器與靜態分析能捕捉拼錯的名稱。由自訂標籤建置器註冊的路由屬性可以透過 `extensions` 傳入：

```php
Route::get('/article', ArticleController::class)->withHead(
    title: 'Article',
    extensions: ['readingTime' => 4],
);
```

<a name="supported-properties"></a>
#### 支援的屬性

支援的路由屬性對應到與流暢建置器方法相同的名稱：

| 類別 | 屬性 |
| --- | --- |
| 文件 | `title`, `description`, `canonical`, `robots` |
| 應用程式中繼資料 | `themeColor`, `applicationName`, `colorScheme`, `referrer`, `viewport`, `appleWebAppTitle`, `webAppCapable`, `appleWebAppStatusBarStyle` |
| 社群媒體 | `og`, `ogImage`, `ogVideo`, `ogAudio`, `twitter`, `twitterImage` |
| 效能 | `preload`, `prefetch`, `preconnect`, `dnsPrefetch` |
| 探索 | `alternates`, `feed`, `icon`, `favicon`, `appleTouchIcon`, `appleTouchStartupImage`, `maskIcon`, `manifest` |
| 結構化資料 | `schema` |
| 自訂標籤 | `meta`, `link` |

巢狀選項名稱使用與流暢 API 相同的 `camelCase` 命名，例如 `forceHttps`、`siteName` 和 `secureUrl`。

可重複的屬性（例如 `ogImage`、`preload`、`feed`、`schema`、`icon` 和 `appleTouchStartupImage`）接受單一值或清單。

<a name="runtime-metadata"></a>
### 執行階段中繼資料

當某個值要到請求抵達時才會確定（例如正在檢視的文章標題），您可以在執行階段設定它：

```php
use Laravel\Head\Facades\Head;

public function __invoke(Post $post): Response
{
    Head::title($post->title);

    // ...
}
```

透過 `Head` 門面在執行階段進行的呼叫，會針對相依於請求的資料覆寫路由中繼資料。控制器與動作是最常進行這些呼叫的地方：

```php
use App\Models\Post;
use Laravel\Head\Facades\Head;

public function show(Post $post)
{
    Head::title($post->title)
        ->description($post->description);

    return view('posts.show', ['post' => $post]);
}
```

多個執行階段呼叫會依執行順序合併。對於標題、描述、標準 URL 與 robots 指令等單值欄位，較晚的呼叫優先。可重複的欄位會保留多個項目，但再次加入相同的鍵會更新先前的項目。對於 `ogImage` 方法，URL 即為鍵：

```php
Head::ogImage('/images/cover.jpg', alt: 'Draft cover')
    ->ogImage('/images/gallery.jpg', alt: 'Gallery image')
    ->ogImage('/images/cover.jpg', alt: 'Final cover', width: 1200, height: 630);
```

```html
<meta property="og:image" content="/images/cover.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Final cover">
<meta property="og:image" content="/images/gallery.jpg">
<meta property="og:image:alt" content="Gallery image">
```

從預設值繼承的 Open Graph 媒體會作為備援。當路由、執行階段或錯誤中繼資料定義了相同類型的自有媒體時，預設媒體會被取代而非合併，因此頁面的 `og:image` 會優先於全站預設影像。

您可以使用 `when` 和 `unless` 方法以流暢的方式定義條件式中繼資料：

```php
Head::title($post->title)
    ->when($post->isDraft(), fn ($head) => $head->hiddenFromRobots());
```

<a name="error-pages"></a>
### 錯誤頁面

通常，您應該在應用程式 `AppServiceProvider` 類別的 `boot` 方法中註冊錯誤中繼資料：

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Head::errors(function (ErrorPages $errors) {
        $errors->defaults(robots: 'noindex, follow');

        $errors->status(
            404,
            title: 'Page Not Found',
            description: 'The page you are looking for could not be found.',
        );
    });
}
```

`defaults` 與 `status` 方法也接受與 `Head::defaults()` 相同的流暢建置器回呼：

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::errors(function (ErrorPages $errors) {
    $errors->status(404, fn (HeadBuilder $head) => $head
        ->title('Page Not Found')
        ->description('The page you are looking for could not be found.'));
});
```

當為已註冊的錯誤狀態渲染回應時，該中繼資料的優先順序高於其他所有層級。

Laravel 在渲染錯誤視圖或執行回應階段的 hook（例如 Inertia 的 `handleExceptionsUsing()` 方法）時，會自動偵測回應狀態。如果您在 `$exceptions->render()` 回呼內渲染錯誤回應，請在渲染之前呼叫 `Head::status(404)`，以便套用錯誤中繼資料。

<a name="open-graph"></a>
## Open Graph

您可以使用 `og` 方法設定 Open Graph 屬性。可重複的媒體可以使用頂層方法加入，這些方法直接接受具名引數：

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\OgType;

Head::og(type: OgType::Article, title: $post->title)
    ->ogImage($post->hero_image_url)
    ->ogImage(
        $post->gallery_image_url,
        alt: $post->gallery_image_alt,
        width: 1200,
        height: 630,
        type: ImageType::Jpeg,
    );
```

`ogImage`、`ogVideo` 與 `ogAudio` 方法接受 URL 作為第一個引數，以及 Open Graph 規格所支援的選填具名引數，例如 `alt`、`width`、`height`、`type` 與 `secureUrl`。

凡 API 接受影像 `type` 的地方，您都可以將影像 MIME 類型以 `ImageType` 列舉成員傳入，例如 `ImageType::Svg`、`ImageType::Png`、`ImageType::Jpeg` 與 `ImageType::Webp`。

對於沒有其他屬性的單一 Open Graph 影像，您可以將 `image` 具名引數傳給 `og` 方法：

```php
Head::og(
    type: OgType::Website,
    title: $page->title,
    description: $page->description,
    image: $page->og_image_url,
);
```

`og(image: ...)` 與 `ogImage(...)` 呼叫會寫入同一個底層影像清單，因此您可以在呼叫端使用表達力較佳的那一個。您可以使用 [`meta`](#custom-tags) 方法來處理自訂的 Open Graph 擴充，例如產品或文章屬性。

> [!NOTE]
> 文件的 `title` 與 `description` 會自動填入缺少的 `og:title` 與 `og:description` 值。

當頁面渲染沒有 `url` 的 Open Graph 標籤時，Laravel Head 會使用頁面的[標準 URL](#defaults)作為 `og:url` 值。由於標準 URL 是針對每個請求解析，您可以在預設值中同時註冊兩者：

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->canonical()
    ->og(siteName: 'Laravel', type: OgType::Website));
```

對於 `/pricing` 的請求，這會渲染：

```html
<link rel="canonical" href="https://example.com/pricing">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:url" content="https://example.com/pricing">
```

如果未設定標準 URL，則會省略 `og:url`。傳遞給 `og` 方法的明確 `url` 一律優先於標準 URL。

<a name="twitter-cards"></a>
### X / Twitter 卡片

若要以與 Open Graph 相同的標題、描述與影像來渲染 X / Twitter 卡片，請在預設值中註冊 `twitter()`：

```php
use Laravel\Head\Enums\TwitterCard;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head->twitter(
    card: TwitterCard::SummaryWithLargeImage,
));
```

然後設定頁面層級的中繼資料：

```php
Head::title('Introducing Laravel Head')
    ->description('A fluent API for Laravel document head metadata.')
    ->ogImage('https://example.com/social.jpg', alt: 'Introducing Laravel Head');
```

這會渲染對應的 Twitter 標籤：

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing Laravel Head">
<meta name="twitter:description" content="A fluent API for Laravel document head metadata.">
<meta name="twitter:image" content="https://example.com/social.jpg">
<meta name="twitter:image:alt" content="Introducing Laravel Head">
```

您可以使用明確的 Twitter 值來自訂個別頁面：

```php
Head::twitter(title: $post->social_title)
    ->twitterImage($post->social_image_url, alt: $post->title);
```

路由中繼資料接受 `twitter` 與 `twitterImage`。

<a name="theme-colors"></a>
## 主題色彩

您可以全域設定主題色彩、依路由設定，或在執行階段設定：

```php
Head::themeColor('#0f172a');
```

這會渲染 `<meta name="theme-color">` 標籤。若需要依媒體區分的主題色彩，您可以使用 `Media` 列舉：

```php
use Laravel\Head\Enums\Media;

Head::themeColor('#ffffff', media: Media::Light)
    ->themeColor('#111827', media: Media::Dark);
```

`Media` 列舉還包含 `Portrait` 與 `Landscape`。`media` 引數也接受自訂的媒體查詢字串。

路由中繼資料透過相同的 `camelCase` 鍵支援單一主題色彩：

```php
Route::view('/dashboard', 'dashboard')->withHead(
    themeColor: '#0f172a',
);
```

<a name="app-metadata-and-icons"></a>
## 應用程式中繼資料與圖示

Laravel Head 包含用於常見瀏覽器與應用程式中繼資料的方法：

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Head::applicationName('Laravel')
    ->colorScheme('light dark')
    ->referrer('strict-origin-when-cross-origin')
    ->viewport('width=device-width, initial-scale=1')
    ->appleWebAppTitle('Laravel')
    ->webAppCapable()
    ->appleWebAppStatusBarStyle('black')
    ->favicon('/favicon.svg', type: ImageType::Svg)
    ->icon('/favicon-32x32.png', type: ImageType::Png, sizes: '32x32')
    ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
    ->appleTouchStartupImage('/launch.png', media: Media::Portrait)
    ->maskIcon('/safari-pinned-tab.svg', color: '#111827')
    ->manifest('/site.webmanifest');
```

`favicon` 方法是 `icon` 方法的別名，並接受相同的 `type`、`sizes` 與 `media` 引數。

路由中繼資料使用相同的名稱：

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Route::view('/dashboard', 'dashboard')->withHead(
    applicationName: 'Laravel',
    colorScheme: 'light dark',
    appleWebAppTitle: 'Laravel',
    webAppCapable: true,
    appleWebAppStatusBarStyle: 'black',
    favicon: [
        ['href' => '/favicon.svg', 'type' => ImageType::Svg],
        ['href' => '/favicon-32x32.png', 'type' => ImageType::Png, 'sizes' => '32x32'],
    ],
    appleTouchIcon: ['href' => '/apple-touch-icon.png', 'sizes' => '180x180'],
    appleTouchStartupImage: ['href' => '/launch.png', 'media' => Media::Portrait],
    manifest: '/site.webmanifest',
);
```

<a name="progressive-web-apps"></a>
## 漸進式網頁應用程式

`pwa` 方法會設定可安裝的網頁應用程式所需的常見文件 `<head>` 標籤：

```php
Head::pwa(
    name: 'Laravel',
    manifest: '/site.webmanifest',
    themeColor: '#0f172a',
    appleTouchIcon: '/apple-touch-icon.png',
    appleWebAppStatusBarStyle: 'black',
);
```

這會渲染應用程式名稱、網頁應用程式資訊清單連結與 iOS 獨立模式中繼資料。若有提供，也會渲染主題色彩、Apple 狀態列樣式與 Apple 觸控圖示。建立網頁應用程式資訊清單與註冊 service worker 仍是您應用程式的責任。

您可以在預設值或執行階段中繼資料中使用 `pwa` 方法。路由中繼資料支援上方顯示的個別屬性。

<a name="performance-and-discovery"></a>
## 效能與探索

Laravel Head 會渲染效能提示、分頁連結、地區設定替代連結與資訊來源探索：

```php
Head::preload(asset('fonts/inter.woff2'), as: 'font', crossorigin: true)
    ->prefetch(asset('images/next.webp'))
    ->preconnect('https://cdn.example.com')
    ->dnsPrefetch('https://analytics.example.com')
    ->paginate($posts)
    ->alternates([
        'en' => 'https://example.com/en/about',
        'fr' => 'https://example.com/fr/about',
        'x-default' => 'https://example.com/about',
    ])
    ->feed('/feed', title: 'Laravel RSS')
    ->feed('/feed.atom', type: 'atom', title: 'Laravel Atom');
```

對於本地資源，`preloadAsset()` 與 `prefetchAsset()` 會透過 `asset()` 輔助函式解析 URL，並從副檔名偵測 `as` 屬性。字型預載會自動包含 `crossorigin`，這是預載規格的要求，即使是同源字型也一樣：

```php
Head::preloadAsset('fonts/inter.woff2')
    ->prefetchAsset('images/next.webp');
```

```html
<link rel="preload" href="https://example.com/fonts/inter.woff2" as="font" crossorigin>
<link rel="prefetch" href="https://example.com/images/next.webp" as="image">
```

您可以明確傳入 `as` 以覆寫偵測結果。當無法從副檔名偵測到 `as` 屬性時，`preloadAsset` 方法會擲出例外，因為瀏覽器會忽略沒有此屬性的預載；`prefetchAsset` 方法則會直接省略它。

<a name="custom-tags"></a>
## 自訂標籤

對於沒有專屬方法的標籤，請使用 `meta()` 與 `link()`：

```php
Head::meta('format-detection', 'telephone=no')
    ->meta('article:author', $post->author->name)
    ->link('search', '/opensearch.xml', [
        'type' => 'application/opensearchdescription+xml',
        'title' => 'Laravel Search',
    ])
    ->link('me', 'https://social.example.com/@laravel');
```

當瀏覽器只應在符合條件時套用標籤，您可以在 meta 標籤上包含媒體查詢：

```php
use Laravel\Head\Enums\Media;

Head::meta('theme-color', '#ffffff', media: Media::Light)
    ->meta('theme-color', '#111827', media: Media::Dark);
```

`meta` 方法會對一般 meta 標籤使用 `name` 屬性。對於通常使用 `property` 屬性的鍵（例如 Open Graph（`og:`）或文章中繼資料（`article:`）），該方法會自動切換：

```php
Head::meta('description', 'About Laravel')
    ->meta('og:title', 'About Laravel');
```

```html
<meta name="description" content="About Laravel">
<meta property="og:title" content="About Laravel">
```

您可以傳入 `property: true` 或 `property: false` 來明確選取任一屬性。

<a name="schemas"></a>
## 結構描述

內建的結構描述建置器涵蓋常見的 JSON-LD 類型：

```php
use Laravel\Head\Enums\OfferAvailability;
use Laravel\Head\Facades\Schema;

Head::schema(
    Schema::product()
        ->name($product->name)
        ->offers(
            Schema::offer()
                ->price($product->price)
                ->currency('USD')
                ->availability(OfferAvailability::InStock)
        )
);
```

內建的工廠方法包括 `article`、`blogPosting`、`product`、`offer`、`brand`、`breadcrumbs`、`faq`、`organization`、`person`、`webPage` 與 `webSite`。未知的工廠方法會建立通用的結構描述物件，因此您仍可表達自訂的 schema.org 類型。

當 JSON-LD 結構描述資料無效時，Laravel Head 會在非正式環境中擲出例外，並在正式環境中記錄警告。

<a name="breadcrumbs"></a>
### 麵包屑

麵包屑項目可以一次加入一個，也可以批次加入。位置會依加入項目的順序自動指派：

```php
Head::schema(
    Schema::breadcrumbs()->items([
        'Home' => route('home'),
        'Shop' => route('shop.index'),
        'Shoes' => route('shop.category', 'shoes'),
    ])
);
```

您可以使用 `item` 方法附加單一麵包屑項目：

```php
Schema::breadcrumbs()
    ->item('Home', route('home'))
    ->item('Shop', route('shop.index'));
```

<a name="faqs"></a>
### 常見問題

FAQ 項目遵循相同的模式。您可以使用 `question` 方法一次加入一個，或使用 `questions` 方法批次加入：

```php
Head::schema(
    Schema::faq()->questions([
        'What is Laravel Head?' => 'A fluent API for managing the document head.',
        'Is it free?' => 'Yes, it is open source.',
    ])
);
```

<a name="custom-schemas"></a>
### 自訂結構描述

您可以明確註冊自訂的結構描述類型：

```php
use DateTimeInterface;
use Laravel\Head\Facades\Schema;
use Laravel\Head\Schema\SchemaObject;
use Laravel\Head\SchemaType;

#[SchemaType('JobPosting')]
class JobPosting extends SchemaObject
{
    public function title(string $title): static
    {
        return $this->set('title', $title);
    }

    public function datePosted(DateTimeInterface|string $date): static
    {
        return $this->date('datePosted', $date);
    }
}

Schema::register(JobPosting::class);

Head::schema(
    Schema::jobPosting()
        ->title('Senior Laravel Developer')
        ->datePosted(now())
);
```

<a name="rendering"></a>
## 渲染

Laravel Head 會將頁面中繼資料解析為目前回應的標籤。這些標籤的渲染方式取決於您的應用程式技術堆疊。

HTML 渲染器會驅動 `@head` 指令，以及 Laravel Head 透過 `head` prop 與 Inertia 共享的已渲染元素。陣列渲染器會驅動 `Head::toArray()`，供需要將解析後中繼資料作為結構化資料的應用程式使用。

<a name="blade"></a>
### Blade

使用 `@head` 指令在版面配置的 `<head>` 中渲染累積的標籤：

```blade
<head>
    <meta charset="utf-8">
    @head
</head>
```

`@head` 指令會同步渲染，因此您應在渲染版面配置之前定義頁面中繼資料。

<a name="livewire"></a>
### Livewire

Livewire 應用程式在其文件版面配置中使用相同的 `@head` 指令：

```blade
<head>
    @head
</head>

<body>
    {{ $slot }}

    @livewireScripts
</body>
```

不需要任何 Livewire 特定的設定。Laravel Head 中繼資料是依請求解析，而解析器的範圍僅限於該次請求。因此，每次 `wire:navigate` 造訪都會取得一份全新的文件，其 `@head` 輸出會反映目的路由的中繼資料。使用 `wire:navigate` 造訪的頁面會收到適當的路由、執行階段與錯誤中繼資料，而不需要元件層級的 head 程式碼。

<a name="inertia"></a>
### Inertia

在您的 Inertia 根範本中，與 Inertia 自己的元件一起使用相同的 `@head` 指令：

```blade
<html>
<head>
    <meta charset="utf-8">
    @head

    @viteReactRefresh
    @vite(['resources/css/app.css', 'resources/js/app.tsx'])
    <x-inertia::head />
</head>
<body>
    <x-inertia::app />
</body>
</html>
```

安裝 Inertia 後，Laravel Head 會自動將由頁面管理的 head 以已渲染元素字串的陣列形式，放在每個頁面物件的 `head` prop 中共享：

```json
{
    "props": {
        "head": [
            "<title data-inertia=\"title\">Dashboard - Laravel</title>",
            "<meta data-inertia=\"description\" name=\"description\" content=\"Your application overview.\">"
        ]
    }
}
```

在應用程式呼叫 `createInertiaApp()` 的每個地方啟用 Inertia 的 `serverHead` 選項。此選項自 Inertia 3.5 起提供：

```js
createInertiaApp({
    // ...
    serverHead: true,
});
```

每個由頁面管理的元素都有一個穩定的 `data-inertia` 鍵。`@head` 指令會渲染初始文件，之後 Inertia 會接手這些元素，並在標準造訪、[即時造訪](https://inertiajs.com/docs/v3/the-basics/instant-visits)及向前／向後導覽期間讓它們保持同步。這些元素會出現在初始 HTML 回應中，因此網路爬蟲與連結預覽機器人無需執行 JavaScript 即可讀取。不需要用戶端 `<Head>` 元件。

這在有或沒有[伺服器端渲染（SSR）](https://inertiajs.com/docs/v3/advanced/server-side-rendering)的情況下都能運作。如果您的應用程式有獨立的 SSR 進入點，請也在那裡啟用 `serverHead`。Laravel Head 會自動對 `@head` 與 `<x-inertia::head />` 之間由頁面管理的元素去除重複，無論其順序為何，同時保留 JavaScript SSR 產生的其他 head 元素。

> [!NOTE]
> 將 Laravel Head 新增至現有的 Inertia 應用程式時，請從 `resources/js/app.tsx` 與 `resources/js/ssr.tsx` 移除任何標題回呼，讓 Laravel Head 能管理最終的文件標題，並將由 Inertia 的 [`<Head>` 元件](https://inertiajs.com/docs/v3/the-basics/title-and-meta)所管理的標籤移入 Laravel Head，使兩者永遠不會定義相同的元素。

`head` prop 會從部分重新載入的回應中省略，因此 Inertia 會保留上一次完整頁面的 head。即時造訪同樣會保留目前的 head，直到背景回應抵達。如果您的應用程式已經使用 `head` prop，請在服務提供者中變更其名稱：

```php
use Laravel\Head\Facades\Head;

public function boot(): void
{
    Head::inertia(prop: '_head');
}
```

然後使用 `serverHead: '_head'` 讓 Inertia 指向同一個 prop。

<a name="static-inertia-tags"></a>
#### 靜態 Inertia 標籤

大多數標籤應放在預設值、路由中繼資料或執行階段中繼資料中，以便 Laravel Head 為每個頁面解析出正確的值。僅對在第一次 HTML 回應中渲染、且在該工作階段其餘時間由 Inertia 保持不變的文件標籤使用 Inertia 全域項目。

在服務提供者中使用 `Head::inertiaGlobals()` 註冊它們：

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::inertiaGlobals(function (HeadBuilder $head) {
    $head
        ->viewport('width=device-width, initial-scale=1')
        ->colorScheme('light dark')
        ->icon('/favicon.svg', type: 'image/svg+xml')
        ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
        ->manifest('/site.webmanifest');
});
```

Inertia 全域項目會從 `head` prop 中排除，渲染時不帶 `data-inertia` 擁有權屬性，且在第一次回應之後絕不更新。這些全域項目適用於穩定的瀏覽器提示，例如視埠、色彩配置、網站圖示、觸控圖示與資訊清單。如果標籤是頁面專屬、與 SEO 相關，或之後可能被覆寫，請改放在 `defaults`、路由中繼資料或執行階段中繼資料中。

需要將解析後中繼資料作為結構化資料而非已渲染標籤的應用程式，可以呼叫 `Head::toArray()`。傳回的資料包括標題、Open Graph 值、JSON-LD 結構描述與其他解析後的中繼資料。
