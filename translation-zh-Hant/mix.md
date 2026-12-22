# Laravel Mix

- [簡介](#introduction)

<a name="introduction"></a>
## 簡介

> [!WARNING]
> Laravel Mix 是舊版套件，已不再積極維護。您可以改用 [Vite](/docs/{{version}}/vite) 作為現代化的替代方案。

[Laravel Mix](https://github.com/laravel-mix/laravel-mix) 是由 [Laracasts](https://laracasts.com) 創辦人 Jeffrey Way 所開發的套件，提供流暢的 API，可使用數種常見的 CSS 與 JavaScript 預處理器，為您的 Laravel 應用程式定義 [webpack](https://webpack.js.org) 建置步驟。

換句話說，Mix 讓編譯與壓縮應用程式的 CSS 與 JavaScript 檔案變得輕而易舉。透過簡單的方法串接，您就能流暢地定義資源管線。例如：

```js
mix.js('resources/js/app.js', 'public/js')
    .postCss('resources/css/app.css', 'public/css');
```

如果您曾對開始使用 webpack 與資源編譯感到困惑且不知所措，您一定會喜歡 Laravel Mix。不過，在開發應用程式時，您並非必須使用它；您可以自由使用任何想要的資源管線工具，甚至完全不使用。

> [!NOTE]
> 在全新安裝的 Laravel 中，Vite 已取代 Laravel Mix。如需 Mix 的說明文件，請造訪 [Laravel Mix 官方網站](https://laravel-mix.com/)。如果您想改用 Vite，請參閱我們的 [Vite 遷移指南](https://github.com/laravel/vite-plugin/blob/main/UPGRADE.md#migrating-from-laravel-mix-to-vite)。
