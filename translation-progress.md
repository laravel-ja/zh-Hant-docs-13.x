# 繁体字中国語（zh-Hant）翻訳 進捗管理

- 対象リポジトリ: `~/works/zh-Hant-docs13.x`（github.com/laravel-ja/zh-Hant-docs-13.x）
- 原文: `original-en/*.md`（108ファイル・100,691行） / 訳文: `translation-zh-Hant/*.md`
- 進捗の正はこのファイル。状態が進んだファイルは行を1行書き換える（行の追加・履歴の蓄積はしない）。

## ルール（確定）

- 行合わせ不変条件: 訳文は原文と「1行＝1行・同行数・同構造」。構造は `scripts/pre-commit`（structure-to-string.awk）で機械検証する。
- 見出し（`#`〜`######`）: 訳文を書く。アンカー `<a name="..."></a>` は英語のまま。
- コードブロック・コード行（インデント行・```フェンス内）・`<` 始まり行（HTMLタグ）は訳さず原文のまま。
- リンク: `[表示テキスト](URL)` の URL は原文のまま、表示テキストだけ訳す。`#アンカー` は英語のまま。
- インラインコード `` `...` ``・`{...}`・`$` 記法・クラス/メソッド名・ファイルパスは訳さない。
- `> ` 引用・`{note}`/`{tip}` 等のアドモニション記法・表の区切り行は構造を保つ。
- 表記は繁体字（zh-Hant・台湾で通用する用語）で統一。用語は `terminology-zh-Hant.txt` を正とする。
- `license.md` は条文のため原文維持（訳さない）。
- 進捗判定: 原文と訳文が1バイトも同じファイルは「未訳」。少しでも差分があれば「仮訳（検証待ち）」。親が構造検証を通したものだけ「完了」へ進める。

## 進捗

実測: 2026-12-22 JST / 総行数 100,691 行 / 完了 20/108 ファイル

| # | ファイル | 行数 | 状態 |
|---|----------|------|------|
| 1 | releases.md | 185 | 未訳 |
| 2 | upgrade.md | 515 | 未訳 |
| 3 | contributions.md | 178 | 未訳 |
| 4 | installation.md | 337 | 未訳 |
| 5 | configuration.md | 416 | 未訳 |
| 6 | ai.md | 109 | 未訳 |
| 7 | structure.md | 177 | 未訳 |
| 8 | frontend.md | 175 | 未訳 |
| 9 | starter-kits.md | 607 | 未訳 |
| 10 | deployment.md | 255 | 未訳 |
| 11 | lifecycle.md | 74 | 未訳 |
| 12 | container.md | 815 | 未訳 |
| 13 | providers.md | 218 | 未訳 |
| 14 | facades.md | 366 | 未訳 |
| 15 | routing.md | 1070 | 未訳 |
| 16 | middleware.md | 549 | 未訳 |
| 17 | csrf.md | 147 | 未訳 |
| 18 | controllers.md | 811 | 未訳 |
| 19 | requests.md | 973 | 未訳 |
| 20 | responses.md | 1106 | 未訳 |
| 21 | views.md | 300 | 未訳 |
| 22 | blade.md | 2109 | 完了 |
| 23 | vite.md | 1180 | 未訳 |
| 24 | urls.md | 368 | 未訳 |
| 25 | session.md | 409 | 未訳 |
| 26 | validation.md | 3325 | 完了 |
| 27 | errors.md | 497 | 未訳 |
| 28 | logging.md | 592 | 未訳 |
| 29 | artisan.md | 1046 | 未訳 |
| 30 | broadcasting.md | 2149 | 完了 |
| 31 | cache.md | 817 | 未訳 |
| 32 | collections.md | 4479 | 完了 |
| 33 | concurrency.md | 112 | 未訳 |
| 34 | context.md | 453 | 未訳 |
| 35 | contracts.md | 159 | 未訳 |
| 36 | events.md | 1362 | 未訳 |
| 37 | filesystem.md | 968 | 未訳 |
| 38 | helpers.md | 3816 | 完了 |
| 39 | http-client.md | 991 | 未訳 |
| 40 | images.md | 465 | 未訳 |
| 41 | localization.md | 287 | 未訳 |
| 42 | mail.md | 1656 | 完了 |
| 43 | notifications.md | 2031 | 完了 |
| 44 | packages.md | 477 | 未訳 |
| 45 | processes.md | 687 | 未訳 |
| 46 | queues.md | 3698 | 完了 |
| 47 | rate-limiting.md | 152 | 未訳 |
| 48 | search.md | 317 | 未訳 |
| 49 | strings.md | 4118 | 完了 |
| 50 | scheduling.md | 670 | 未訳 |
| 51 | authentication.md | 843 | 未訳 |
| 52 | authorization.md | 869 | 未訳 |
| 53 | verification.md | 167 | 未訳 |
| 54 | encryption.md | 81 | 未訳 |
| 55 | hashing.md | 122 | 未訳 |
| 56 | passwords.md | 256 | 未訳 |
| 57 | database.md | 635 | 未訳 |
| 58 | queries.md | 1776 | 完了 |
| 59 | pagination.md | 416 | 未訳 |
| 60 | migrations.md | 1664 | 完了 |
| 61 | seeding.md | 156 | 未訳 |
| 62 | redis.md | 519 | 未訳 |
| 63 | mongodb.md | 107 | 未訳 |
| 64 | eloquent.md | 2030 | 完了 |
| 65 | eloquent-relationships.md | 2652 | 完了 |
| 66 | eloquent-collections.md | 391 | 未訳 |
| 67 | eloquent-mutators.md | 1150 | 未訳 |
| 68 | eloquent-resources.md | 1308 | 未訳 |
| 69 | eloquent-serialization.md | 249 | 未訳 |
| 70 | eloquent-factories.md | 675 | 未訳 |
| 71 | ai-getting-started.md | 37 | 未訳 |
| 72 | ai-sdk.md | 3971 | 完了 |
| 73 | converse.md | 2995 | 完了 |
| 74 | mcp.md | 2561 | 完了 |
| 75 | boost.md | 497 | 未訳 |
| 76 | agent-kit.md | 409 | 未訳 |
| 77 | testing.md | 280 | 未訳 |
| 78 | http-tests.md | 2239 | 完了 |
| 79 | console-tests.md | 225 | 未訳 |
| 80 | dusk.md | 2687 | 完了 |
| 81 | database-testing.md | 304 | 未訳 |
| 82 | mocking.md | 297 | 未訳 |
| 83 | billing.md | 2650 | 完了 |
| 84 | cashier-paddle.md | 1583 | 未訳 |
| 85 | envoy.md | 332 | 未訳 |
| 86 | fortify.md | 753 | 未訳 |
| 87 | folio.md | 341 | 未訳 |
| 88 | head.md | 785 | 未訳 |
| 89 | homestead.md | 854 | 未訳 |
| 90 | horizon.md | 821 | 未訳 |
| 91 | mix.md | 23 | 未訳 |
| 92 | octane.md | 711 | 未訳 |
| 93 | passport.md | 1431 | 未訳 |
| 94 | pennant.md | 1210 | 未訳 |
| 95 | pint.md | 292 | 未訳 |
| 96 | precognition.md | 704 | 未訳 |
| 97 | prompts.md | 1604 | 完了 |
| 98 | pulse.md | 834 | 未訳 |
| 99 | reverb.md | 346 | 未訳 |
| 100 | sail.md | 582 | 未訳 |
| 101 | sanctum.md | 524 | 未訳 |
| 102 | scout.md | 1450 | 未訳 |
| 103 | socialite.md | 302 | 未訳 |
| 104 | telescope.md | 513 | 未訳 |
| 105 | valet.md | 560 | 未訳 |
| 106 | documentation.md | 118 | 未訳 |
| 107 | license.md | 20 | 原文維持 |
| 108 | readme.md | 7 | 未訳 |
