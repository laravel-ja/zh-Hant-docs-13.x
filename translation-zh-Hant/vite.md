# 資源綑綁（Vite）

- [簡介](#introduction)
- [安裝與設定](#installation)
  - [安裝 Node](#installing-node)
  - [安裝 Vite 與 Laravel 外掛](#installing-vite-and-laravel-plugin)
  - [設定 Vite](#configuring-vite)
  - [載入您的指令碼與樣式](#loading-your-scripts-and-styles)
- [執行 Vite](#running-vite)
- [使用 JavaScript](#working-with-scripts)
  - [別名](#aliases)
  - [Vue](#vue)
  - [React](#react)
  - [Svelte](#svelte)
  - [Inertia](#inertia)
  - [URL 處理](#url-processing)
- [使用樣式表](#working-with-stylesheets)
- [使用字型](#working-with-fonts)
  - [字型提供者](#font-providers)
  - [本機字型](#local-fonts)
  - [字型選項](#font-options)
- [使用 Blade 與路由](#working-with-blade-and-routes)
  - [使用 Vite 處理靜態資源](#blade-processing-static-assets)
  - [儲存時重新整理](#blade-refreshing-on-save)
  - [別名](#blade-aliases)
- [資源預先擷取](#asset-prefetching)
- [自訂基底 URL](#custom-base-urls)
- [環境變數](#environment-variables)
- [在測試中停用 Vite](#disabling-vite-in-tests)
- [伺服器端渲染（SSR）](#ssr)
- [指令碼與樣式標籤屬性](#script-and-style-attributes)
  - [內容安全政策（CSP）Nonce](#content-security-policy-csp-nonce)
  - [子資源完整性（SRI）](#subresource-integrity-sri)
  - [任意屬性](#arbitrary-attributes)
- [進階自訂](#advanced-customization)
  - [開發伺服器跨來源資源共用（CORS）](#cors)
  - [修正開發伺服器 URL](#correcting-dev-server-urls)

<a name="introduction"></a>
## 簡介

[Vite](https://vitejs.dev) 是一款現代化的前端建置工具，可提供極為快速的開發環境，並將您的程式碼綑綁以用於正式環境。使用 Laravel 建置應用程式時，您通常會使用 Vite 將應用程式的 CSS 與 JavaScript 檔案綑綁成可供正式環境使用的資源。

Laravel 透過提供官方外掛與 Blade 指令，與 Vite 無縫整合，以在開發與正式環境中載入您的資源。

<a name="installation"></a>
## 安裝與設定

> [!NOTE]
> 下列說明文件將討論如何手動安裝與設定 Laravel Vite 外掛。不過，Laravel 的[入門套件](/docs/{{version}}/starter-kits)已經包含所有這些骨架，是開始使用 Laravel 與 Vite 最快的方式。

<a name="installing-node"></a>
### 安裝 Node

在執行 Vite 與 Laravel 外掛之前，您必須確保已安裝 Node.js (16+) 與 NPM：

```shell
node -v
npm -v
```

您可以使用 [Node 官方網站](https://nodejs.org/en/download/) 提供的簡單圖形化安裝程式，輕鬆安裝最新版本的 Node 與 NPM。或者，如果您使用 [Laravel Sail](https://laravel.com/docs/{{version}}/sail)，可以透過 Sail 呼叫 Node 與 NPM：

```shell
./vendor/bin/sail node -v
./vendor/bin/sail npm -v
```

<a name="installing-vite-and-laravel-plugin"></a>
### 安裝 Vite 與 Laravel 外掛

在全新安裝的 Laravel 中，您會在應用程式的目錄結構根目錄中找到 `package.json` 檔案。預設的 `package.json` 檔案已經包含開始使用 Vite 與 Laravel 外掛所需的一切。您可以透過 NPM 安裝應用程式的前端相依套件：

```shell
npm install
```

<a name="configuring-vite"></a>
### 設定 Vite

Vite 是透過專案根目錄中的 `vite.config.js` 檔案進行設定。您可以依照需求自由自訂此檔案，也可以安裝應用程式所需的任何其他外掛，例如 `@vitejs/plugin-react`、`@sveltejs/vite-plugin-svelte` 或 `@vitejs/plugin-vue`。

Laravel Vite 外掛要求您指定應用程式的進入點。這些可以是 JavaScript 或 CSS 檔案，也可以包含經過預先處理的語言，例如 TypeScript、JSX、TSX 與 Sass。

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel([
            'resources/css/app.css',
            'resources/js/app.js',
        ]),
    ],
});
```

如果您要建置 SPA（包括使用 Inertia 建置的應用程式），Vite 在沒有 CSS 進入點時效果最好：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel([
            'resources/css/app.css', // [tl! remove]
            'resources/js/app.js',
        ]),
    ],
});
```

反之，您應該透過 JavaScript 匯入 CSS。通常會在應用程式的 `resources/js/app.js` 檔案中執行這項操作：

```js
import './bootstrap';
import '../css/app.css'; // [tl! add]
```

Laravel 外掛也支援多個進入點，以及 [SSR 進入點](#ssr) 等進階設定選項。

<a name="working-with-a-secure-development-server"></a>
#### 使用安全開發伺服器

如果您的本機開發 Web 伺服器透過 HTTPS 提供應用程式，您可能會遇到連線至 Vite 開發伺服器的問題。

如果您使用 [Laravel Herd](https://herd.laravel.com) 且已保護網站安全，或者您使用 [Laravel Valet](/docs/{{version}}/valet) 並已對應用程式執行 [secure 指令](/docs/{{version}}/valet#securing-sites)，Laravel Vite 外掛會自動偵測並使用產生的 TLS 憑證。

如果您使用與應用程式目錄名稱不符的主機來保護網站，您可以在應用程式的 `vite.config.js` 檔案中手動指定主機：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            detectTls: 'my-app.test', // [tl! add]
        }),
    ],
});
```

使用其他 Web 伺服器時，您應該產生受信任的憑證，並手動設定 Vite 以使用產生的憑證：

```js
// ...
import fs from 'fs'; // [tl! add]

const host = 'my-app.test'; // [tl! add]

export default defineConfig({
    // ...
    server: { // [tl! add]
        host, // [tl! add]
        hmr: { host }, // [tl! add]
        https: { // [tl! add]
            key: fs.readFileSync(`/path/to/${host}.key`), // [tl! add]
            cert: fs.readFileSync(`/path/to/${host}.crt`), // [tl! add]
        }, // [tl! add]
    }, // [tl! add]
});
```

如果您無法為系統產生受信任的憑證，您可以安裝並設定 [@vitejs/plugin-basic-ssl 外掛](https://github.com/vitejs/vite-plugin-basic-ssl)。使用不受信任的憑證時，您需要在瀏覽器中接受 Vite 開發伺服器的憑證警告，方法是在執行 `npm run dev` 指令時，依照主控台中的「Local」連結操作。

<a name="configuring-hmr-in-sail-on-wsl2"></a>
#### 在 WSL2 的 Sail 中執行開發伺服器

在 Windows Subsystem for Linux 2 (WSL2) 上的 [Laravel Sail](/docs/{{version}}/sail) 中執行 Vite 開發伺服器時，您應該將下列設定新增至 `vite.config.js` 檔案，以確保瀏覽器能與開發伺服器通訊：

```js
// ...

export default defineConfig({
    // ...
    server: { // [tl! add:start]
        hmr: {
            host: 'localhost',
        },
    }, // [tl! add:end]
});
```

如果開發伺服器執行期間，檔案的變更沒有反映在瀏覽器中，您可能還需要設定 Vite 的 [server.watch.usePolling 選項](https://vitejs.dev/config/server-options.html#server-watch)。

<a name="loading-your-scripts-and-styles"></a>
### 載入您的指令碼與樣式

設定好 Vite 進入點後，您現在可以在 `@vite()` Blade 指令中參照它們，並將此指令加入應用程式根範本的 `<head>` 中：

```blade
<!DOCTYPE html>
<head>
    {{-- ... --}}

    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
```

如果您透過 JavaScript 匯入 CSS，只需要包含 JavaScript 進入點：

```blade
<!DOCTYPE html>
<head>
    {{-- ... --}}

    @vite('resources/js/app.js')
</head>
```

`@vite` 指令會自動偵測 Vite 開發伺服器，並注入 Vite 用戶端以啟用熱模組替換。在建置模式下，此指令會載入您編譯並加上版本號的資源，包括任何匯入的 CSS。

如有需要，呼叫 `@vite` 指令時，您也可以指定編譯後資源的建置路徑：

```blade
<!doctype html>
<head>
    {{-- Given build path is relative to public path. --}}

    @vite('resources/js/app.js', 'vendor/courier/build')
</head>
```

<a name="inline-assets"></a>
#### 行內資源

有時可能需要包含資源的原始內容，而不是連結到資源的版本化 URL。例如，當您將 HTML 內容傳遞給 PDF 產生器時，可能需要將資源內容直接包含在頁面中。您可以使用 `Vite` 門面提供的 `content` 方法輸出 Vite 資源的內容：

```blade
@use('Illuminate\Support\Facades\Vite')

<!doctype html>
<head>
    {{-- ... --}}

    <style>
        {!! Vite::content('resources/css/app.css') !!}
    </style>
    <script>
        {!! Vite::content('resources/js/app.js') !!}
    </script>
</head>
```

<a name="running-vite"></a>
## 執行 Vite

您有兩種方式可以執行 Vite。您可以透過 `dev` 指令執行開發伺服器，這在本機開發時很有用。開發伺服器會自動偵測您檔案的變更，並立即將其反映在任何已開啟的瀏覽器視窗中。

或者，執行 `build` 指令會為應用程式的資源加上版本並進行綑綁，讓資源準備好部署到正式環境：

```shell
# Run the Vite development server...
npm run dev

# Build and version the assets for production...
npm run build
```

如果您在 WSL2 上的 [Sail](/docs/{{version}}/sail) 中執行開發伺服器，可能需要一些[額外設定](#configuring-hmr-in-sail-on-wsl2)選項。

<a name="working-with-scripts"></a>
## 使用 JavaScript

<a name="aliases"></a>
### 別名

根據預設，Laravel 外掛提供一個通用別名，協助您快速上手並方便地匯入應用程式的資源：

```js
{
    '@' => '/resources/js'
}
```

您可以將自己的別名加入 `vite.config.js` 設定檔，覆寫 `'@'` 別名：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel(['resources/ts/app.tsx']),
    ],
    resolve: {
        alias: {
            '@': '/resources/ts',
        },
    },
});
```

<a name="vue"></a>
### Vue

如果您想使用 [Vue](https://vuejs.org/) 框架建置前端，則還需要安裝 `@vitejs/plugin-vue` 外掛：

```shell
npm install --save-dev @vitejs/plugin-vue
```

接著，您可以將此外掛包含在 `vite.config.js` 設定檔中。在 Laravel 中使用 Vue 外掛時，您需要一些額外選項：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [
        laravel(['resources/js/app.js']),
        vue({
            template: {
                transformAssetUrls: {
                    // The Vue plugin will re-write asset URLs, when referenced
                    // in Single File Components, to point to the Laravel web
                    // server. Setting this to `null` allows the Laravel plugin
                    // to instead re-write asset URLs to point to the Vite
                    // server instead.
                    base: null,

                    // The Vue plugin will parse absolute URLs and treat them
                    // as absolute paths to files on disk. Setting this to
                    // `false` will leave absolute URLs un-touched so they can
                    // reference assets in the public directory as expected.
                    includeAbsolute: false,
                },
            },
        }),
    ],
});
```

> [!NOTE]
> Laravel 的[入門套件](/docs/{{version}}/starter-kits)已經包含正確的 Laravel、Vue 與 Vite 設定。這些入門套件提供開始使用 Laravel、Vue 與 Vite 最快的方式。

<a name="react"></a>
### React

如果您想使用 [React](https://reactjs.org/) 框架建置前端，則還需要安裝 `@vitejs/plugin-react` 外掛：

```shell
npm install --save-dev @vitejs/plugin-react
```

接著，您可以將此外掛包含在 `vite.config.js` 設定檔中：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [
        laravel(['resources/js/app.jsx']),
        react(),
    ],
});
```

您需要確保任何包含 JSX 的檔案具有 `.jsx` 或 `.tsx` 副檔名，並記得在需要時依照[上方所示](#configuring-vite)更新進入點。

您還需要在現有的 `@vite` 指令旁，加入額外的 `@viteReactRefresh` Blade 指令。

```blade
@viteReactRefresh
@vite('resources/js/app.jsx')
```

`@viteReactRefresh` 指令必須在 `@vite` 指令之前呼叫。

> [!NOTE]
> Laravel 的[入門套件](/docs/{{version}}/starter-kits)已經包含正確的 Laravel、React 與 Vite 設定。這些入門套件提供開始使用 Laravel、React 與 Vite 最快的方式。

<a name="svelte"></a>
### Svelte

如果您想使用 [Svelte](https://svelte.dev/) 框架建置前端，則還需要安裝 `@sveltejs/vite-plugin-svelte` 外掛：

```shell
npm install --save-dev @sveltejs/vite-plugin-svelte
```

接著，您可以將此外掛包含在 `vite.config.js` 設定檔中。

```js
import { svelte } from '@sveltejs/vite-plugin-svelte';
import laravel from 'laravel-vite-plugin';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    laravel({
      input: ['resources/js/app.ts'],
      ssr: 'resources/js/ssr.ts',
      refresh: true,
    }),
    svelte(),
  ],
});
```

> [!NOTE]
> Laravel 的[入門套件](/docs/{{version}}/starter-kits)已經包含正確的 Laravel、Svelte 與 Vite 設定。這些入門套件提供開始使用 Laravel、Svelte 與 Vite 最快的方式。

<a name="inertia"></a>
### Inertia

Laravel Vite 外掛提供便利的 `resolvePageComponent` 函式，協助您解析 Inertia 頁面元件。以下是該輔助函式搭配 Vue 3 使用的範例；不過，您也可以在其他框架（例如 React 或 Svelte）中使用此函式：

```js
import { createApp, h } from 'vue';
import { createInertiaApp } from '@inertiajs/vue3';
import { resolvePageComponent } from 'laravel-vite-plugin/inertia-helpers';

createInertiaApp({
  resolve: (name) => resolvePageComponent(`./Pages/${name}.vue`, import.meta.glob('./Pages/**/*.vue')),
  setup({ el, App, props, plugin }) {
    createApp({ render: () => h(App, props) })
      .use(plugin)
      .mount(el)
  },
});
```

如果您在 Inertia 中使用 Vite 的程式碼分割功能，建議您設定[資源預先擷取](#asset-prefetching)。

> [!NOTE]
> Laravel 的[入門套件](/docs/{{version}}/starter-kits)已經包含正確的 Laravel、Inertia 與 Vite 設定。這些入門套件提供開始使用 Laravel、Inertia 與 Vite 最快的方式。

<a name="url-processing"></a>
### URL 處理

使用 Vite 並在應用程式的 HTML、CSS 或 JS 中參照資源時，有幾點注意事項需要考量。首先，如果您使用絕對路徑參照資源，Vite 不會將該資源包含在建置中；因此，您應該確保該資源可在您的 public 目錄中取得。當您使用[專用的 CSS 進入點](#configuring-vite)時，應避免使用絕對路徑，因為在開發期間，瀏覽器會嘗試從提供 CSS 的 Vite 開發伺服器載入這些路徑，而不是從您的 public 目錄載入。

參照相對資源路徑時，請記得這些路徑是相對於參照它們的檔案。任何透過相對路徑參照的資源都會由 Vite 重新改寫、加上版本並綑綁。

請參考下列專案結構：

```text
public/
  taylor.png
resources/
  js/
    Pages/
      Welcome.vue
  images/
    abigail.png
```

下列範例說明 Vite 如何處理相對與絕對 URL：

```html
<!-- This asset is not handled by Vite and will not be included in the build -->
<img src="/taylor.png">

<!-- This asset will be re-written, versioned, and bundled by Vite -->
<img src="../../images/abigail.png">
```

<a name="working-with-stylesheets"></a>
## 使用樣式表

> [!NOTE]
> Laravel 的[入門套件](/docs/{{version}}/starter-kits)已經包含正確的 Tailwind 與 Vite 設定。或者，如果您想在不使用入門套件的情況下使用 Tailwind 與 Laravel，請參閱 [Tailwind 的 Laravel 安裝指南](https://tailwindcss.com/docs/guides/laravel)。

所有 Laravel 應用程式都已包含 Tailwind 與設定妥當的 `vite.config.js` 檔案。因此，您只需要啟動 Vite 開發伺服器，或執行 `dev` Composer 指令，它會同時啟動 Laravel 與 Vite 開發伺服器：

```shell
composer run dev
```

應用程式的 CSS 可以放在 `resources/css/app.css` 檔案中。

<a name="working-with-fonts"></a>
## 使用字型

Laravel Vite 外掛可以為應用程式提供最佳化的自架字型。設定字型後，此外掛會解析所要求的字型檔案、將其輸出為 Vite 資源、產生字型 CSS，並寫入字型資訊清單，供 Blade 的 [`@fonts` 指令](/docs/{{version}}/blade#fonts)使用。

若要設定字型，請從 `laravel-vite-plugin/fonts` 匯入一或多個提供者輔助函式，並將它們加入 Laravel 外掛的 `fonts` 選項：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { google } from 'laravel-vite-plugin/fonts';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            fonts: [
                google('Inter', {
                    alias: 'sans',
                    weights: [400, 500, 600, 700],
                    styles: ['normal', 'italic'],
                    subsets: ['latin'],
                    display: 'swap',
                    preload: [
                        { weight: 400 },
                        { weight: 700 },
                    ],
                    fallbacks: ['system-ui', 'sans-serif'],
                }),
            ],
        }),
    ],
});
```

在此範例中，`Inter` 字型將可透過 `sans` 別名使用。此外掛會產生 `--font-sans` CSS 變數，以及套用所產生字型堆疊的 `.font-sans` 工具類別。

<a name="font-providers"></a>
### 字型提供者

Laravel Vite 外掛包含 Google Fonts、Bunny Fonts、Fontsource 與本機字型的提供者輔助函式：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { bunny, fontsource, google, local } from 'laravel-vite-plugin/fonts';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            fonts: [
                google('Inter', { alias: 'sans' }),
                bunny('Figtree', { alias: 'body' }),
                fontsource('JetBrains Mono', { alias: 'mono' }),
                local('Brand Sans', {
                    alias: 'brand',
                    src: 'resources/fonts/brand-sans',
                }),
            ],
        }),
    ],
});
```

`fontsource` 提供者會從已安裝的 Fontsource 套件讀取字型。根據預設，套件名稱是由字型家族衍生而來，例如 `@fontsource/jetbrains-mono`。如果您的應用程式使用不同的套件名稱，您可以使用 `package` 選項指定。

<a name="local-fonts"></a>
### 本機字型

使用本機字型時，`src` 選項可以指向單一字型檔案、目錄或 glob 模式。此外掛會探索支援的字型檔案，並從檔案名稱推斷其粗細與樣式：

```js
local('Brand Sans', {
    alias: 'brand',
    src: 'resources/fonts/brand-sans/*.woff2',
})
```

如果您需要完全控制可用的變體，可以使用 `variants` 選項明確地定義它們：

```js
local('Brand Sans', {
    alias: 'brand',
    variants: [
        { src: 'resources/fonts/BrandSans-Regular.woff2', weight: 400 },
        { src: 'resources/fonts/BrandSans-Italic.woff2', weight: 400, style: 'italic' },
        { src: ['resources/fonts/BrandSans-Bold.woff2', 'resources/fonts/BrandSans-Bold.ttf'], weight: 700 },
    ],
})
```

<a name="font-options"></a>
### 字型選項

視提供者而定，字型定義可能接受數個選項，讓您自訂產生的字型 CSS：

<div class="content-list" markdown="1">

- `alias` 定義 Blade 的 `@fonts` 指令所使用的名稱，預設為字型家族的代稱（slug）。
- `variable` 定義產生的 CSS 變數，預設為 `--font-{alias}`。
- `weights` 定義應解析的遠端或 Fontsource 字型粗細，預設為 `[400]`。
- `styles` 定義應解析的遠端或 Fontsource 字型樣式，預設為 `['normal']`。
- `subsets` 定義應解析的遠端或 Fontsource 字型子集，預設為 `['latin']`。
- `display` 定義 `font-display` 值，預設為 `swap`。
- `preload` 控制應預先載入哪些 WOFF2 字型變體。此選項可以是 `true`、`false`，或 `{ weight, style }` 選擇器的陣列。
- `fallbacks` 定義應附加至所產生字型堆疊的額外備援字型。
- `optimizedFallbacks` 嘗試使用選用的 `fontaine` 套件產生經過度量調整的備援字型面，預設為 `true`。

</div>

最佳化的備援需要 `fontaine` 套件，該套件預設不會安裝。如果您希望 Laravel 產生經過度量調整的備援字型面，您應該將 `fontaine` 安裝為開發相依套件：

```shell
npm install --save-dev fontaine
```

如果未安裝 `fontaine` 或無法讀取字型檔案，Laravel 會略過該字型的最佳化備援，並繼續使用透過 `fallbacks` 選項設定的任何字型。

本機字型是從上述的 `src` 或 `variants` 選項解析，而不是使用 `weights`、`styles` 與 `subsets`。

<a name="working-with-blade-and-routes"></a>
## 使用 Blade 與路由

<a name="blade-processing-static-assets"></a>
### 使用 Vite 處理靜態資源

在 JavaScript 或 CSS 中參照資源時，Vite 會自動處理它們並加上版本。此外，在建置以 Blade 為基礎的應用程式時，Vite 也可以處理並為您僅在 Blade 範本中參照的靜態資源加上版本。

不過，若要達成此目的，您需要透過在外掛的 `assets` 選項中指定資源，讓 Vite 知道這些資源。此選項適用於您想直接以 `Vite::asset` 參照的靜態檔案。如果您希望 Laravel 產生字型 CSS 與預先載入連結，請改用 [`fonts` 選項](#working-with-fonts)。

例如，如果您想要處理並為儲存在 `resources/images` 中的所有圖片與儲存在 `resources/fonts` 中的所有字型加上版本，您應該將下列內容新增至 Vite 設定：

```js
laravel({
    input: 'resources/js/app.js',
    assets: ['resources/images/**', 'resources/fonts/**'],
})
```

現在，執行 `npm run build` 時，這些資源將會由 Vite 處理。接著，您可以使用 `Vite::asset` 方法在 Blade 範本中參照這些資源，該方法會傳回指定資源的版本化 URL：

```blade
<img src="{{ Vite::asset('resources/images/logo.png') }}">
```

> [!NOTE]
> 在 Laravel Vite 外掛第 3 版之前，靜態資源必須使用 `import.meta.glob` 在應用程式的進入點中匯入。`assets` 選項是因 Vite 8 的變更而推出的。

<a name="blade-refreshing-on-save"></a>
### 儲存時重新整理

當您的應用程式使用傳統的伺服器端渲染與 Blade 建置時，Vite 可以在您變更應用程式中的視圖檔案時自動重新整理瀏覽器，藉此改善您的開發流程。若要開始使用，您只需要將 `refresh` 選項設為 `true`。

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: true,
        }),
    ],
});
```

當 `refresh` 選項為 `true` 時，在您執行 `npm run dev` 期間，儲存下列目錄中的檔案會觸發瀏覽器執行完整頁面重新整理：

- `app/Livewire/**`
- `app/View/Components/**`
- `lang/**`
- `resources/lang/**`
- `resources/views/**`
- `routes/**`

如果您使用 [Ziggy](https://github.com/tighten/ziggy) 在應用程式的前端產生路由連結，監看 `routes/**` 目錄會很有用。

如果這些預設路徑不符合您的需求，您可以指定自己要監看的自訂路徑清單：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: ['resources/views/**'],
        }),
    ],
});
```

在幕後，Laravel Vite 外掛使用 [vite-plugin-full-reload](https://github.com/ElMassimo/vite-plugin-full-reload) 套件，該套件提供一些進階設定選項，可微調此功能的行為。如果您需要這種層級的自訂，可以提供 `config` 定義：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: [{
                paths: ['path/to/watch/**'],
                config: { delay: 300 }
            }],
        }),
    ],
});
```

<a name="blade-aliases"></a>
### 別名

在 JavaScript 應用程式中，為經常參照的目錄[建立別名](#aliases)是很常見的做法。不過，您也可以使用 `Illuminate\Support\Facades\Vite` 類別上的 `macro` 方法，建立可在 Blade 中使用的別名。通常，「巨集」應定義在[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Vite::macro('image', fn (string $asset) => $this->asset("resources/images/{$asset}"));
}
```

定義巨集之後，就可以在您的範本中呼叫它。例如，我們可以使用上方定義的 `image` 巨集來參照位於 `resources/images/logo.png` 的資源：

```blade
<img src="{{ Vite::image('logo.png') }}" alt="Laravel Logo">
```

<a name="asset-prefetching"></a>
## 資源預先擷取

使用 Vite 的程式碼分割功能建置 SPA 時，每次頁面導覽都會擷取所需的資源。此行為可能導致 UI 渲染延遲。如果這對您選擇的前端框架造成問題，Laravel 提供在首次頁面載入時積極預先擷取應用程式 JavaScript 與 CSS 資源的能力。

您可以在[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中呼叫 `Vite::prefetch` 方法，指示 Laravel 積極預先擷取您的資源：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Vite;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Vite::prefetch(concurrency: 3);
    }
}
```

在上述範例中，每次頁面載入時，資源會以最多 `3` 個並行下載進行預先擷取。您可以修改並行數以符合應用程式的需求，或者如果應用程式應一次下載所有資源，則指定不設並行限制：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Vite::prefetch();
}
```

根據預設，預先擷取會在[頁面 _load_ 事件](https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event)觸發時開始。如果您想自訂預先擷取開始的時機，可以指定 Vite 要監聽的事件：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Vite::prefetch(event: 'vite:prefetch');
}
```

根據上述程式碼，當您在 `window` 物件上手動派送 `vite:prefetch` 事件時，預先擷取就會開始。例如，您可以讓預先擷取在頁面載入三秒後開始：

```html
<script>
    addEventListener('load', () => setTimeout(() => {
        dispatchEvent(new Event('vite:prefetch'))
    }, 3000))
</script>
```

<a name="custom-base-urls"></a>
## 自訂基底 URL

如果您的 Vite 編譯資源部署到與應用程式不同的網域（例如透過 CDN），您必須在應用程式的 `.env` 檔案中指定 `ASSET_URL` 環境變數：

```env
ASSET_URL=https://cdn.example.com
```

設定資源 URL 之後，所有改寫後的資源 URL 都會加上設定值作為前置詞：

```text
https://cdn.example.com/build/assets/app.9dce8d17.js
```

請記得，[絕對 URL 不會由 Vite 改寫](#url-processing)，因此不會加上前置詞。

<a name="environment-variables"></a>
## 環境變數

您可以在應用程式的 `.env` 檔案中，為環境變數加上 `VITE_` 前置詞，將環境變數注入 JavaScript：

```env
VITE_SENTRY_DSN_PUBLIC=http://example.com
```

您可以透過 `import.meta.env` 物件存取注入的環境變數：

```js
import.meta.env.VITE_SENTRY_DSN_PUBLIC
```

<a name="disabling-vite-in-tests"></a>
## 在測試中停用 Vite

Laravel 的 Vite 整合在執行測試時會嘗試解析您的資源，這需要您執行 Vite 開發伺服器或建置資源。

如果您希望在測試期間模擬 Vite，可以呼叫 `withoutVite` 方法，任何繼承 Laravel `TestCase` 類別的測試都可使用：

```php tab=Pest
test('without vite example', function () {
    $this->withoutVite();

    // ...
});
```

```php tab=PHPUnit
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_without_vite_example(): void
    {
        $this->withoutVite();

        // ...
    }
}
```

如果您想為所有測試停用 Vite，可以在基底 `TestCase` 類別的 `setUp` 方法中呼叫 `withoutVite` 方法：

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    protected function setUp(): void// [tl! add:start]
    {
        parent::setUp();

        $this->withoutVite();
    }// [tl! add:end]
}
```

<a name="ssr"></a>
## 伺服器端渲染（SSR）

Laravel Vite 外掛讓設定 Vite 的伺服器端渲染變得輕鬆。若要開始使用，請在 `resources/js/ssr.js` 建立 SSR 進入點，並透過將設定選項傳遞給 Laravel 外掛來指定進入點：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            ssr: 'resources/js/ssr.js',
        }),
    ],
});
```

為確保您不會忘記重新建置 SSR 進入點，建議您擴充應用程式 `package.json` 中的 "build" 指令碼以建立 SSR 建置：

```json
"scripts": {
     "dev": "vite",
     "build": "vite build" // [tl! remove]
     "build": "vite build && vite build --ssr" // [tl! add]
}
```

接著，若要建置並啟動 SSR 伺服器，您可以執行下列指令：

```shell
npm run build
node bootstrap/ssr/ssr.js
```

如果您使用[搭配 Inertia 的 SSR](https://inertiajs.com/server-side-rendering)，則可以改用 `inertia:start-ssr` Artisan 指令來啟動 SSR 伺服器：

```shell
php artisan inertia:start-ssr
```

> [!NOTE]
> Laravel 的[入門套件](/docs/{{version}}/starter-kits)已經包含正確的 Laravel、Inertia SSR 與 Vite 設定。這些入門套件提供開始使用 Laravel、Inertia SSR 與 Vite 最快的方式。

<a name="script-and-style-attributes"></a>
## 指令碼與樣式標籤屬性

<a name="content-security-policy-csp-nonce"></a>
### 內容安全政策（CSP）Nonce

如果您希望在指令碼與樣式標籤上加入 [nonce 屬性](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/nonce)作為[內容安全政策](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)的一部分，您可以在自訂[中介層](/docs/{{version}}/middleware)中使用 `useCspNonce` 方法產生或指定 nonce：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Vite;
use Symfony\Component\HttpFoundation\Response;

class AddContentSecurityPolicyHeaders
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        Vite::useCspNonce();

        return $next($request)->withHeaders([
            'Content-Security-Policy' => "script-src 'nonce-".Vite::cspNonce()."'",
        ]);
    }
}
```

呼叫 `useCspNonce` 方法之後，Laravel 會自動在所有產生的指令碼與樣式標籤上包含 `nonce` 屬性。

如果您需要在其他地方指定 nonce（包括 Laravel [入門套件](/docs/{{version}}/starter-kits)內附的 [Ziggy `@route` 指令](https://github.com/tighten/ziggy#using-routes-with-a-content-security-policy)），您可以使用 `cspNonce` 方法擷取它：

```blade
@routes(nonce: Vite::cspNonce())
```

如果您已有想要指示 Laravel 使用的 nonce，可以將 nonce 傳遞給 `useCspNonce` 方法：

```php
Vite::useCspNonce($nonce);
```

<a name="subresource-integrity-sri"></a>
### 子資源完整性（SRI）

如果您的 Vite 資訊清單包含資源的 `integrity` 雜湊，Laravel 會自動在它產生的任何指令碼與樣式標籤上加入 `integrity` 屬性，以強制執行[子資源完整性](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity)。根據預設，Vite 不會在其資訊清單中包含 `integrity` 雜湊，但您可以安裝 [vite-plugin-manifest-sri](https://www.npmjs.com/package/vite-plugin-manifest-sri) NPM 外掛來啟用它：

```shell
npm install --save-dev vite-plugin-manifest-sri
```

接著，您可以在 `vite.config.js` 檔案中啟用此外掛：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import manifestSRI from 'vite-plugin-manifest-sri';// [tl! add]

export default defineConfig({
    plugins: [
        laravel({
            // ...
        }),
        manifestSRI(),// [tl! add]
    ],
});
```

如有需要，您也可以自訂可找到 integrity 雜湊的資訊清單索引鍵：

```php
use Illuminate\Support\Facades\Vite;

Vite::useIntegrityKey('custom-integrity-key');
```

如果您想完全停用此自動偵測，可以將 `false` 傳遞給 `useIntegrityKey` 方法：

```php
Vite::useIntegrityKey(false);
```

<a name="arbitrary-attributes"></a>
### 任意屬性

如果您需要在指令碼與樣式標籤上包含額外屬性（例如 [data-turbo-track](https://turbo.hotwired.dev/handbook/drive#reloading-when-assets-change) 屬性），您可以透過 `useScriptTagAttributes` 與 `useStyleTagAttributes` 方法指定它們。通常，這些方法應從[服務提供者](/docs/{{version}}/providers)呼叫：

```php
use Illuminate\Support\Facades\Vite;

Vite::useScriptTagAttributes([
    'data-turbo-track' => 'reload', // Specify a value for the attribute...
    'async' => true, // Specify an attribute without a value...
    'integrity' => false, // Exclude an attribute that would otherwise be included...
]);

Vite::useStyleTagAttributes([
    'data-turbo-track' => 'reload',
]);
```

如果您需要依條件加入屬性，可以傳遞一個回呼，它會接收資源來源路徑、其 URL、其資訊清單區塊以及整個資訊清單：

```php
use Illuminate\Support\Facades\Vite;

Vite::useScriptTagAttributes(fn (string $src, string $url, array|null $chunk, array|null $manifest) => [
    'data-turbo-track' => $src === 'resources/js/app.js' ? 'reload' : false,
]);

Vite::useStyleTagAttributes(fn (string $src, string $url, array|null $chunk, array|null $manifest) => [
    'data-turbo-track' => $chunk && $chunk['isEntry'] ? 'reload' : false,
]);
```

> [!WARNING]
> 在 Vite 開發伺服器執行期間，`$chunk` 與 `$manifest` 引數會是 `null`。

<a name="advanced-customization"></a>
## 進階自訂

開箱即用，Laravel 的 Vite 外掛採用合理的慣例，應該適用於大多數應用程式；不過，有時您可能需要自訂 Vite 的行為。為了啟用額外的自訂選項，我們提供下列方法與選項，可用來取代 `@vite` Blade 指令：

```blade
<!doctype html>
<head>
    {{-- ... --}}

    {{
        Vite::useHotFile(storage_path('vite.hot')) // Customize the "hot" file...
            ->useBuildDirectory('bundle') // Customize the build directory...
            ->useManifestFilename('assets.json') // Customize the manifest filename...
            ->withEntryPoints(['resources/js/app.js']) // Specify the entry points...
            ->createAssetPathsUsing(function (string $path, ?bool $secure) { // Customize the backend path generation for built assets...
                return "https://cdn.example.com/{$path}";
            })
    }}
</head>
```

接著，您應該在 `vite.config.js` 檔案中指定相同的設定：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            hotFile: 'storage/vite.hot', // Customize the "hot" file...
            buildDirectory: 'bundle', // Customize the build directory...
            input: ['resources/js/app.js'], // Specify the entry points...
        }),
    ],
    build: {
      manifest: 'assets.json', // Customize the manifest filename...
    },
});
```

<a name="cors"></a>
### 開發伺服器跨來源資源共用（CORS）

如果您在從 Vite 開發伺服器擷取資源時，在瀏覽器中遇到跨來源資源共用（CORS）問題，您可能需要授予自訂來源存取開發伺服器的權限。Vite 搭配 Laravel 外掛時，不需任何額外設定即可允許下列來源：

- `::1`
- `127.0.0.1`
- `localhost`
- `*.test`
- `*.localhost`
- 專案 `.env` 中的 `APP_URL`

為專案允許自訂來源最簡單的方式，是確保應用程式的 `APP_URL` 環境變數與您在瀏覽器中造訪的來源相符。例如，如果您造訪 `https://my-app.laravel`，您應該更新 `.env` 使其相符：

```env
APP_URL=https://my-app.laravel
```

如果您需要更精細地控制來源（例如支援多個來源），您應該使用 [Vite 內建完整且彈性的 CORS 伺服器設定](https://vite.dev/config/server-options.html#server-cors)。例如，您可以在專案的 `vite.config.js` 檔案中，於 `server.cors.origin` 設定選項指定多個來源：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            refresh: true,
        }),
    ],
    server: {  // [tl! add]
        cors: {  // [tl! add]
            origin: [  // [tl! add]
                'https://backend.laravel',  // [tl! add]
                'http://admin.laravel:8566',  // [tl! add]
            ],  // [tl! add]
        },  // [tl! add]
    },  // [tl! add]
});
```

您也可以包含正規表示式模式，如果您想為特定頂層網域（例如 `*.laravel`）允許所有來源，這會很有用：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            refresh: true,
        }),
    ],
    server: {  // [tl! add]
        cors: {  // [tl! add]
            origin: [ // [tl! add]
                // Supports: SCHEME://DOMAIN.laravel[:PORT] [tl! add]
                /^https?:\/\/.*\.laravel(:\d+)?$/, //[tl! add]
            ], // [tl! add]
        }, // [tl! add]
    }, // [tl! add]
});
```

<a name="correcting-dev-server-urls"></a>
### 修正開發伺服器 URL

Vite 生態系統中的某些外掛假設以正斜線開頭的 URL 一律指向 Vite 開發伺服器。不過，由於 Laravel 整合的特性，情況並非如此。

例如，`vite-imagetools` 外掛在 Vite 提供您的資源時，會輸出如下列的 URL：

```html
<img src="/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520">
```

`vite-imagetools` 外掛預期輸出的 URL 會由 Vite 攔截，然後此外掛可以處理所有以 `/@imagetools` 開頭的 URL。如果您使用預期此行為的外掛，您將需要手動修正 URL。您可以在 `vite.config.js` 檔案中使用 `transformOnServe` 選項來執行這項操作。

在這個特定的範例中，我們會將開發伺服器 URL 加到所產生程式碼中所有 `/@imagetools` 出現的位置前面：

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { imagetools } from 'vite-imagetools';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            transformOnServe: (code, devServerUrl) => code.replaceAll('/@imagetools', devServerUrl+'/@imagetools'),
        }),
        imagetools(),
    ],
});
```

現在，當 Vite 提供資源時，它會輸出指向 Vite 開發伺服器的 URL：

```html
- <img src="/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520"><!-- [tl! remove] -->
+ <img src="http://[::1]:5173/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520"><!-- [tl! add] -->
```
