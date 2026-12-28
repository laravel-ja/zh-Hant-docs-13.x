# 前端

- [簡介](#introduction)
- [使用 PHP](#using-php)
    - [PHP 與 Blade](#php-and-blade)
    - [Livewire](#livewire)
    - [入門套件](#php-starter-kits)
- [使用 React、Svelte 或 Vue](#using-react-svelte-or-vue)
    - [Inertia](#inertia)
    - [入門套件](#inertia-starter-kits)
- [資源綑綁](#bundling-assets)

<a name="introduction"></a>
## 簡介

Laravel 是一個後端框架，提供您建置現代化網頁應用程式所需的所有功能，例如[路由](/docs/{{version}}/routing)、[驗證](/docs/{{version}}/validation)、[快取](/docs/{{version}}/cache)、[佇列](/docs/{{version}}/queues)、[檔案儲存](/docs/{{version}}/filesystem)等。不過，我們認為為開發人員提供絕佳的全端體驗十分重要，其中包括建置應用程式前端的強大做法。

使用 Laravel 建置應用程式時，處理前端開發主要有兩種方式；您要選擇哪一種，取決於您想利用 PHP 還是使用 React、Svelte 與 Vue 等 JavaScript 框架來建置前端。我們將在下方討論這兩個選項，讓您能就最適合應用程式的前端開發方式做出明智的決定。

<a name="using-php"></a>
## 使用 PHP

<a name="php-and-blade"></a>
### PHP 與 Blade

過去，大多數 PHP 應用程式使用簡單的 HTML 範本，並穿插 PHP `echo` 陳述式，將請求期間從資料庫擷取的資料渲染到瀏覽器：

```blade
<div>
    <?php foreach ($users as $user): ?>
        Hello, <?php echo $user->name; ?> <br />
    <?php endforeach; ?>
</div>
```

在 Laravel 中，這種渲染 HTML 的方式仍然可以透過[視圖](/docs/{{version}}/views)與 [Blade](/docs/{{version}}/blade) 來達成。Blade 是一種極為輕量的範本語言，提供方便簡短的語法來顯示資料、迭代資料等：

```blade
<div>
    @foreach ($users as $user)
        Hello, {{ $user->name }} <br />
    @endforeach
</div>
```

以這種方式建置應用程式時，表單提交與其他頁面互動通常會從伺服器接收到一份全新的 HTML 文件，並由瀏覽器重新渲染整個頁面。即使在今日，許多應用程式可能非常適合以這種方式，使用簡單的 Blade 範本建構前端。

<a name="growing-expectations"></a>
#### 日益提高的期待

然而，隨著使用者對網頁應用程式的期待日益成熟，許多開發人員發現必須建置更具動態性的前端，讓互動感受更加精緻。有鑑於此，有些開發人員選擇開始使用 React、Svelte 與 Vue 等 JavaScript 框架來建置應用程式的前端。

其他偏好堅守自己熟悉的後端語言的開發人員，則開發出一些解決方案，讓他們在主要仍使用自己所選後端語言的情況下，也能建構現代化的網頁應用程式 UI。例如，在 [Rails](https://rubyonrails.org/) 生態系統中，這促使了 [Turbo](https://turbo.hotwired.dev/) [Hotwire](https://hotwired.dev/) 與 [Stimulus](https://stimulus.hotwired.dev/) 等程式庫的誕生。

在 Laravel 生態系統中，主要使用 PHP 來建立現代化、動態前端的需求，促成了 [Laravel Livewire](https://livewire.laravel.com) 與 [Alpine.js](https://alpinejs.dev/) 的誕生。

<a name="livewire"></a>
### Livewire

[Laravel Livewire](https://livewire.laravel.com) 是一個用來建置由 Laravel 驅動的前端的框架，這些前端感覺充滿動態、現代且生動，就像使用 React、Svelte 與 Vue 等現代 JavaScript 框架建置的前端一樣。

使用 Livewire 時，您會建立 Livewire「元件」，這些元件會渲染 UI 的獨立部分，並公開可從應用程式前端呼叫及與之互動的方法與資料。例如，一個簡單的「Counter」元件可能如下所示：

```php
<?php

use Livewire\Component;

new class extends Component
{
    public $count = 0;

    public function increment()
    {
        $this->count++;
    }
};
?>

<div>
    <button wire:click="increment">+</button>
    <h1>{{ $count }}</h1>
</div>

```

如您所見，Livewire 讓您能撰寫像 `wire:click` 這樣的新 HTML 屬性，將 Laravel 應用程式的前端與後端連接起來。此外，您可以使用簡單的 Blade 運算式來渲染元件目前的狀態。

對許多人而言，Livewire 徹底改變了使用 Laravel 進行前端開發的方式，讓他們能在建構現代化、動態網頁應用程式的同時，繼續待在 Laravel 的舒適圈中。一般而言，使用 Livewire 的開發人員也會利用 [Alpine.js](https://alpinejs.dev/) 將 JavaScript「灑」在前端真正需要的地方，例如用來渲染對話方塊視窗。

如果您剛接觸 Laravel，我們建議您先熟悉[視圖](/docs/{{version}}/views)與 [Blade](/docs/{{version}}/blade) 的基本用法。接著，請參閱官方的 [Laravel Livewire 說明文件](https://livewire.laravel.com/docs)，了解如何透過互動式的 Livewire 元件讓應用程式更上一層樓。

<a name="php-starter-kits"></a>
### 入門套件

如果您想使用 PHP 與 Livewire 來建置前端，可以利用我們的 [Livewire 入門套件](/docs/{{version}}/starter-kits) 來快速啟動應用程式的開發。

<a name="using-react-svelte-or-vue"></a>
## 使用 React、Svelte 或 Vue

雖然使用 Laravel 與 Livewire 也能建置現代化的前端，但許多開發人員仍偏好運用 React、Svelte 或 Vue 等 JavaScript 框架的威力。這讓開發人員得以善用透過 NPM 取得的豐富 JavaScript 套件與工具生態系統。

然而，若沒有額外的工具，將 Laravel 與 React、Svelte 或 Vue 搭配使用，將使我們必須解決各種複雜的問題，例如用戶端路由、資料填入與身分驗證。用戶端路由通常可以透過使用 [Next](https://nextjs.org/) 與 [Nuxt](https://nuxt.com/) 等有主見的 React / Svelte / Vue 框架來簡化；不過，將 Laravel 這類後端框架與這些前端框架搭配時，資料填入與身分驗證仍然是既複雜又繁瑣的問題。

此外，開發人員還得維護兩個獨立的程式碼儲存庫，往往需要在這兩個儲存庫之間協調維護、發佈與部署。雖然這些問題並非無法克服，但我們認為這不是一種有效率或令人愉快的應用程式開發方式。

<a name="inertia"></a>
### Inertia

幸運的是，Laravel 提供了兩全其美的方案。[Inertia](https://inertiajs.com) 搭起了 Laravel 應用程式與現代化 React、Svelte 或 Vue 前端之間的橋梁，讓您可以使用 React、Svelte 或 Vue 建置功能完整的現代化前端，同時運用 Laravel 的路由與控制器來處理路由、資料填入及身分驗證——全都在單一程式碼儲存庫中完成。透過這種方式，您可以完整享有 Laravel 與 React / Svelte / Vue 雙方的強大功能，而不需犧牲任一工具的能力。

在 Laravel 應用程式中安裝 Inertia 之後，您會像平常一樣撰寫路由與控制器。不過，您不會從控制器傳回 Blade 範本，而是傳回 Inertia 頁面：

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Inertia\Inertia;
use Inertia\Response;

class UserController extends Controller
{
    /**
     * Show the profile for a given user.
     */
    public function show(string $id): Response
    {
        return Inertia::render('users/show', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

一個 Inertia 頁面對應到一個 React、Svelte 或 Vue 元件，通常儲存在應用程式的 `resources/js/pages` 目錄中。透過 `Inertia::render` 方法提供給頁面的資料，將會用來填入頁面元件的「props」：

```jsx
import Layout from '@/layouts/authenticated';
import { Head } from '@inertiajs/react';

export default function Show({ user }) {
    return (
        <Layout>
            <Head title="Welcome" />
            <h1>Welcome</h1>
            <p>Hello {user.name}, welcome to Inertia.</p>
        </Layout>
    )
}
```

如您所見，Inertia 讓您在建置前端時能運用 React、Svelte 或 Vue 的完整威力，同時在由 Laravel 驅動的後端與由 JavaScript 驅動的前端之間，提供一座輕量的橋梁。

#### 伺服器端渲染

如果您因為應用程式需要伺服器端渲染而對採用 Inertia 有所顧慮，請別擔心。Inertia 提供[伺服器端渲染支援](https://inertiajs.com/server-side-rendering)。而且，當您透過 [Laravel Cloud](https://cloud.laravel.com) 或 [Laravel Forge](https://forge.laravel.com) 部署應用程式時，要確保 Inertia 的伺服器端渲染程序持續運作，可說是輕而易舉。

<a name="inertia-starter-kits"></a>
### 入門套件

如果您想使用 Inertia 與 React / Svelte / Vue 建置前端，可以利用我們的 [React、Svelte 或 Vue 應用程式入門套件](/docs/{{version}}/starter-kits) 來快速啟動應用程式的開發。所有這些入門套件都會使用 Inertia、React / Svelte / Vue、[Tailwind](https://tailwindcss.com) 與 [Vite](https://vitejs.dev) 為應用程式的後端與前端身分驗證流程搭建骨架，讓您能立即開始打造下一個絕佳構想。

<a name="bundling-assets"></a>
## 資源綑綁

無論您選擇使用 Blade 與 Livewire，或是 React / Svelte / Vue 與 Inertia 來開發前端，您很可能都需要將應用程式的 CSS 綑綁成可供正式環境使用的資源。當然，如果您選擇使用 React、Svelte 或 Vue 建置應用程式的前端，還需要將元件綑綁成瀏覽器可用的 JavaScript 資源。

預設情況下，Laravel 使用 [Vite](https://vitejs.dev) 來綑綁您的資源。Vite 提供快如閃電的建置時間，並在本機開發期間提供幾乎即時的熱模組替換（HMR）。在所有新的 Laravel 應用程式中，包括使用我們[入門套件](/docs/{{version}}/starter-kits)的應用程式，您都會找到一個 `vite.config.js` 檔案，它會載入我們輕量的 Laravel Vite 外掛，讓 Vite 與 Laravel 應用程式搭配使用成為一大樂事。

開始使用 Laravel 與 Vite 最快的方式，就是使用我們的[應用程式入門套件](/docs/{{version}}/starter-kits) 來開始開發應用程式，這些套件會提供前端與後端的身分驗證骨架，快速啟動您的應用程式。

> [!NOTE]
> 如需在 Laravel 中使用 Vite 的更詳細說明文件，請參閱我們[關於綑綁與編譯資源的專屬說明文件](/docs/{{version}}/vite)。
