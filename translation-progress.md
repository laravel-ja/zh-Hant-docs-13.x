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

実測: 2026-12-22 JST / 総行数 100,691 行 / 完了 107/108 ファイル

| # | ファイル | 行数 | 状態 |
|---|----------|------|------|
| 1 | releases.md | 185 | 完了 |
| 2 | upgrade.md | 515 | 完了 |
| 3 | contributions.md | 178 | 完了 |
| 4 | installation.md | 337 | 完了 |
| 5 | configuration.md | 416 | 完了 |
| 6 | ai.md | 109 | 完了 |
| 7 | structure.md | 177 | 完了 |
| 8 | frontend.md | 175 | 完了 |
| 9 | starter-kits.md | 607 | 完了 |
| 10 | deployment.md | 255 | 完了 |
| 11 | lifecycle.md | 74 | 完了 |
| 12 | container.md | 815 | 完了 |
| 13 | providers.md | 218 | 完了 |
| 14 | facades.md | 366 | 完了 |
| 15 | routing.md | 1070 | 完了 |
| 16 | middleware.md | 549 | 完了 |
| 17 | csrf.md | 147 | 完了 |
| 18 | controllers.md | 811 | 完了 |
| 19 | requests.md | 973 | 完了 |
| 20 | responses.md | 1106 | 完了 |
| 21 | views.md | 300 | 完了 |
| 22 | blade.md | 2109 | 完了 |
| 23 | vite.md | 1180 | 完了 |
| 24 | urls.md | 368 | 完了 |
| 25 | session.md | 409 | 完了 |
| 26 | validation.md | 3325 | 完了 |
| 27 | errors.md | 497 | 完了 |
| 28 | logging.md | 592 | 完了 |
| 29 | artisan.md | 1046 | 完了 |
| 30 | broadcasting.md | 2149 | 完了 |
| 31 | cache.md | 817 | 完了 |
| 32 | collections.md | 4479 | 完了 |
| 33 | concurrency.md | 112 | 完了 |
| 34 | context.md | 453 | 完了 |
| 35 | contracts.md | 159 | 完了 |
| 36 | events.md | 1362 | 完了 |
| 37 | filesystem.md | 968 | 完了 |
| 38 | helpers.md | 3816 | 完了 |
| 39 | http-client.md | 991 | 完了 |
| 40 | images.md | 465 | 完了 |
| 41 | localization.md | 287 | 完了 |
| 42 | mail.md | 1656 | 完了 |
| 43 | notifications.md | 2031 | 完了 |
| 44 | packages.md | 477 | 完了 |
| 45 | processes.md | 687 | 完了 |
| 46 | queues.md | 3698 | 完了 |
| 47 | rate-limiting.md | 152 | 完了 |
| 48 | search.md | 317 | 完了 |
| 49 | strings.md | 4118 | 完了 |
| 50 | scheduling.md | 670 | 完了 |
| 51 | authentication.md | 843 | 完了 |
| 52 | authorization.md | 869 | 完了 |
| 53 | verification.md | 167 | 完了 |
| 54 | encryption.md | 81 | 完了 |
| 55 | hashing.md | 122 | 完了 |
| 56 | passwords.md | 256 | 完了 |
| 57 | database.md | 635 | 完了 |
| 58 | queries.md | 1776 | 完了 |
| 59 | pagination.md | 416 | 完了 |
| 60 | migrations.md | 1664 | 完了 |
| 61 | seeding.md | 156 | 完了 |
| 62 | redis.md | 519 | 完了 |
| 63 | mongodb.md | 107 | 完了 |
| 64 | eloquent.md | 2030 | 完了 |
| 65 | eloquent-relationships.md | 2652 | 完了 |
| 66 | eloquent-collections.md | 391 | 完了 |
| 67 | eloquent-mutators.md | 1150 | 完了 |
| 68 | eloquent-resources.md | 1308 | 完了 |
| 69 | eloquent-serialization.md | 249 | 完了 |
| 70 | eloquent-factories.md | 675 | 完了 |
| 71 | ai-getting-started.md | 37 | 完了 |
| 72 | ai-sdk.md | 3971 | 完了 |
| 73 | converse.md | 2995 | 完了 |
| 74 | mcp.md | 2561 | 完了 |
| 75 | boost.md | 497 | 完了 |
| 76 | agent-kit.md | 409 | 完了 |
| 77 | testing.md | 280 | 完了 |
| 78 | http-tests.md | 2239 | 完了 |
| 79 | console-tests.md | 225 | 完了 |
| 80 | dusk.md | 2687 | 完了 |
| 81 | database-testing.md | 304 | 完了 |
| 82 | mocking.md | 297 | 完了 |
| 83 | billing.md | 2650 | 完了 |
| 84 | cashier-paddle.md | 1583 | 完了 |
| 85 | envoy.md | 332 | 完了 |
| 86 | fortify.md | 753 | 完了 |
| 87 | folio.md | 341 | 完了 |
| 88 | head.md | 785 | 完了 |
| 89 | homestead.md | 854 | 完了 |
| 90 | horizon.md | 821 | 完了 |
| 91 | mix.md | 23 | 完了 |
| 92 | octane.md | 711 | 完了 |
| 93 | passport.md | 1431 | 完了 |
| 94 | pennant.md | 1210 | 完了 |
| 95 | pint.md | 292 | 完了 |
| 96 | precognition.md | 704 | 完了 |
| 97 | prompts.md | 1604 | 完了 |
| 98 | pulse.md | 834 | 完了 |
| 99 | reverb.md | 346 | 完了 |
| 100 | sail.md | 582 | 完了 |
| 101 | sanctum.md | 524 | 完了 |
| 102 | scout.md | 1450 | 完了 |
| 103 | socialite.md | 302 | 完了 |
| 104 | telescope.md | 513 | 完了 |
| 105 | valet.md | 560 | 完了 |
| 106 | documentation.md | 118 | 完了 |
| 107 | license.md | 20 | 原文維持 |
| 108 | readme.md | 7 | 完了 |
