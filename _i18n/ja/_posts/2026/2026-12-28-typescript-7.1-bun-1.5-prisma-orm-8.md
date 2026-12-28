---
title: "2026-12-28のJS: TypeScript 7.1、Bun 1.5、Prisma ORM 8"
author: "azu"
layout: post
date: 2026-12-28T12:08:22.000Z
category: JSer
tags:
- TypeScript
- Bun
- prisma
- database

---

JSer.info #784 - TypeScript 7.1がリリースされました。

- [Announcing TypeScript 7.1 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)

アンビエントモジュール宣言でのImport Attributes、`import source`/`import.source()`、`--target es2026`に対応しています。
また、`typescript/sync`/`typescript/async`などの新しいAPI、独自形式のファイルを型チェックするContent Mappersが追加されています。
そのほか、`--disableDynamicImportExtensionRewriting`の追加、実験的なWebAssemblyパッケージの公開、ビルドや型チェックのパフォーマンスとメモリ使用量の改善が含まれています。

---

Bun 1.5がリリースされました。

- [Bun 1.5 | Bun Blog](https://bun.com/blog/bun-v1.5)

破壊的な変更として、`Bun.serve()`と`bun build`のデフォルトが本番環境向けに変更され、`bun test`の非同期アサーションでは`await`が必須になっています。
`bun compile`は`bun build --compile --aot`のエイリアスとなり、`bun lint`はESLint/oxlintの設定を利用できるようになっています。
また、`bun check -i`による差分の型チェックに対応し、`bun test`で`vitest`パッケージをimportしたテストファイルを実行できるようになっています。
そのほか、`Bun.serve()`のHTTP/2対応、`Bun.Archive`のZip対応、`Bun.diff`の追加などが含まれています。

---

Prisma ORM 8がリリースされました。

- [Prisma ORM 8 is here, and it's a big deal](https://www.prisma.io/blog/prisma-orm-8)

スキーマを`contract.json`にコンパイルする方式へ変更され、SQLファイルに代わるマイグレーショングラフとTypeScriptでのマイグレーションが導入されています。
また、メソッドチェーン形式のクエリAPI、型付きJSONフィールド、`@@discriminator`/`@@base`によるモデルの継承、`@@fullTextIndex`による全文検索に対応しています。

----

<h1 class="site-genre">ヘッドライン</h1>

----

## Storybook 11
[storybook.js.org/blog/storybook-11/](https://storybook.js.org/blog/storybook-11/ "Storybook 11")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">storybook</span> <span class="jser-tag">ReleaseNote</span> <span class="jser-tag">AI</span></p>

Storybook 11リリース。
Node.js 22.12以上が必須となり、Create React AppプリセットとYarn Plug'n'Playのサポートを終了。
AIエージェント向けの公式スキルとClaude Code/Codexプラグイン、ヘッドレスで利用できる`storybook tools`コマンドを追加。
型安全なCSF 4のファクトリーAPI、変更されたストーリーを一覧で確認するUIレビューページを追加。

- [Migration guide | Storybook docs](https://storybook.js.org/docs/migration-guide "Migration guide | Storybook docs")

----

## Next.js 16.5 | Next.js
[nextjs.org/blog/next-16-5](https://nextjs.org/blog/next-16-5 "Next.js 16.5 | Next.js")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">Next.js</span> <span class="jser-tag">ReleaseNote</span></p>

Next.js 16.5リリース。
`use cache: remote`のキャッシュをデプロイ間で再利用する機能、`next build --analyze`、`prefetch="navigation"`を追加。
`next upgrade --ci`による自動更新の設定、実験的なGo Route Handlersと画像最適化のセーフモードを追加。
Turbopackのビルド性能とメモリ使用量を改善し、ディスクキャッシュの自動削除をデフォルトで有効化。


----

## Announcing TypeScript 7.1 RC - TypeScript
[devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/ "Announcing TypeScript 7.1 RC - TypeScript")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">TypeScript</span> <span class="jser-tag">ReleaseNote</span></p>

TypeScript 7.1 RCリリース。
アンビエントモジュール宣言でのImport Attributes、`import source`/`import.source()`、`--target es2026`をサポート。
`typescript/sync`/`typescript/async`などの新しいAPI、独自形式のファイルを型チェックするContent Mappersを追加。
Betaからは`--disableDynamicImportExtensionRewriting`の追加、実験的なWebAssemblyパッケージの公開など。
ビルドや型チェックのパフォーマンスとメモリ使用量を改善など


----

## pnpm 12.27.0 | pnpm
[pnpm.io/blog/releases/12.27.0](https://pnpm.io/blog/releases/12.27.0 "pnpm 12.27.0 | pnpm")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">pnpm</span> <span class="jser-tag">ReleaseNote</span> <span class="jser-tag">security</span></p>

pnpm 12.27.0リリース。
GitHub ReleasesからCLIツールをインストールする`gh-release:`プロトコルと`ghReleaseTools`設定を追加。
`aqua:`でgzip圧縮された実行ファイルと`.tar.xz`形式に対応、Windowsで実行ファイルが`.exe`のコマンドについて`node_modules/.bin`に`.exe`を追加するように変更など


----

## Node.js — Wednesday, December 9, 2026 Security Releases
[nodejs.org/en/blog/vulnerability/december-2026-security-releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases "Node.js — Wednesday, December 9, 2026 Security Releases")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">nodejs</span> <span class="jser-tag">security</span> <span class="jser-tag">ReleaseNote</span></p>

Node.js v26.15.0/v24.24.0/v22.24.0のセキュリティリリース。
HTTP/2の`respondWithFD()`によるクラッシュ、TLSの証明書検証の不備、`crypto.createPublicKey()`などでイベントループが停止する脆弱性を修正。
`maxSessionMemory`の制限回避、プロキシ認証情報の漏洩、Permission Modelの権限回避などを修正。
llhttp/OpenSSL/undici/zstdの依存関係を更新。


----

## Release pnpm 12.29 · pnpm/pnpm
[github.com/pnpm/pnpm/releases/tag/v12.29.0](https://github.com/pnpm/pnpm/releases/tag/v12.29.0 "Release pnpm 12.29 · pnpm/pnpm")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">pnpm</span> <span class="jser-tag">ReleaseNote</span></p>

pnpm 12.29.0リリース。
`pnpm install --filter`で直接依存を選択してインストールできるように、`crate:`の開発依存の実行ファイルのビルドに対応。
`rustup@tool:`のサポート、`dependenciesMeta.<name>.optional`で依存を任意にする設定を追加など


----

## Node.js — Node.js 26.15.1 fixes a critical vulnerability in JSON.parse
[nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability "Node.js — Node.js 26.15.1 fixes a critical vulnerability in JSON.parse")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">nodejs</span> <span class="jser-tag">security</span> <span class="jser-tag">ReleaseNote</span></p>

Node.js 26.xのセキュリティリリース。
Node.js 26.15.1で修正された`JSON.parse()`の重大な脆弱性について。
不正な入れ子のJSONによってメモリ破損が発生し、プロセスのクラッシュや任意コードの実行につながる。
Node.js 26.15.0以前の26系と27系の一部のalpha版が対象で、24系と22系は影響を受けない。


----

## Announcing TypeScript 7.1 - TypeScript
[devblogs.microsoft.com/typescript/announcing-typescript-7-1/](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/ "Announcing TypeScript 7.1 - TypeScript")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">TypeScript</span> <span class="jser-tag">ReleaseNote</span></p>

TypeScript 7.1リリース。
アンビエントモジュール宣言でのImport Attributes、`import source`/`import.source()`、`--target es2026`をサポート。
`typescript/sync`/`typescript/async`などの新しいAPI、独自形式のファイルを型チェックするContent Mappersを追加。
`--disableDynamicImportExtensionRewriting`の追加、実験的なWebAssemblyパッケージの公開など。
ビルドや型チェックのパフォーマンスとメモリ使用量を改善も含まれている。


----

## Release vite-plus v1.11.1 · voidzero-dev/vite-plus
[github.com/voidzero-dev/vite-plus/releases/tag/v1.11.1](https://github.com/voidzero-dev/vite-plus/releases/tag/v1.11.1 "Release vite-plus v1.11.1 · voidzero-dev/vite-plus")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">vite</span> <span class="jser-tag">CLI</span> <span class="jser-tag">Tools</span> <span class="jser-tag">security</span> <span class="jser-tag">ReleaseNote</span></p>

Vite+ 1.11.1リリース。
`vp check`/`vp fmt`/`vp lint`が`vite.config.ts`を実行せずに静的な`fmt`/`lint`設定を読み取るように変更。
パッケージマネージャーのダウンロード時にプロジェクトの`.npmrc`を参照しないように変更、キャッシュをレジストリごとに分離など


----

## Release mermaid@13.0.0 · mermaid-js/mermaid
[github.com/mermaid-js/mermaid/releases/tag/mermaid%4013.0.0](https://github.com/mermaid-js/mermaid/releases/tag/mermaid%4013.0.0 "Release mermaid@13.0.0 · mermaid-js/mermaid")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">JavaScript</span> <span class="jser-tag">library</span> <span class="jser-tag">diagram</span> <span class="jser-tag">ReleaseNote</span></p>

Mermaid v13.0.0リリース。
DOMに依存しない`@mermaid-js/core`と、図の種類ごとの`@mermaid-js/diagram-*`に分割する形で全面的に書き直された。
Node.jsやWeb Workerでの描画、ASCII/テキスト出力、必要な図だけをバンドルする構成に対応。
最小構成の`@mermaid-js/mermaid-base`と、プラグインやレイアウトエンジンを含む`@mermaid-js/mermaid-max`を提供する。


----

## Release v10.0.0 · TypeStrong/ts-loader
[github.com/TypeStrong/ts-loader/releases/tag/v10.0.0](https://github.com/TypeStrong/ts-loader/releases/tag/v10.0.0 "Release v10.0.0 · TypeStrong/ts-loader")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">TypeScript</span> <span class="jser-tag">webpack</span> <span class="jser-tag">ReleaseNote</span></p>

ts-loader v10.0.0リリース。
TypeScript 7.1.2以上/Node.js 22.12以上を必須とし、コンパイルと型チェックを`typescript/sync` APIへ移行。
`getCustomTransformers`/`happyPackMode`など7つのオプションを削除し、`thread-loader`のワーカー内での実行のサポート終了。
型チェックを伴うビルドのパフォーマンスを改善。
`declaration`有効時の再ビルドで変更のない宣言ファイルを再出力する問題、webpackの永続キャッシュと型エラーの不整合を修正。


----

## Announcing TanStack Hotkeys 1.0 | TanStack Blog
[tanstack.com/blog/announcing-tanstack-hotkeys-v1](https://tanstack.com/blog/announcing-tanstack-hotkeys-v1 "Announcing TanStack Hotkeys 1.0 | TanStack Blog")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">TanStack</span> <span class="jser-tag">library</span> <span class="jser-tag">accessibility</span> <span class="jser-tag">ReleaseNote</span></p>

TanStack Hotkeys 1.0リリース。
型安全なキーボードショートカットライブラリ。
`useHotkey`によるキーの組み合わせや連続入力の登録、`HotkeysProvider`によるスコープ管理に対応する。
キーボード配列やIME入力への対応、入力欄やダイアログとの競合回避、ショートカットの変更・記録、`aria-keyshortcuts`向けの出力などを提供する。


----

## Bun 1.5 | Bun Blog
[bun.com/blog/bun-v1.5](https://bun.com/blog/bun-v1.5 "Bun 1.5 | Bun Blog")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">Bun</span> <span class="jser-tag">TypeScript</span> <span class="jser-tag">ReleaseNote</span></p>

Bun 1.5リリース。
破壊的変更として、`Bun.serve()`と`bun build`のデフォルトを本番環境向けに変更、`bun test`の非同期アサーションで`await`が必須になった。
`bun compile`を`bun build --compile --aot`のaliasに変更、`bun lint`がESLint/oxlintの設定を利用できるように。
`bun check -i`による差分の型チェック、`bun test`が`vitest`パッケージをimportしたテストファイルを実行できるように。
`Bun.serve()`のHTTP/2対応、`Bun.Archive`のZip対応、`Bun.diff`の追加など。


----

## Rstest 1.0: Testing at the Speed of Rspack - Rstest
[rstest.rs/blog/announcing-1-0](https://rstest.rs/blog/announcing-1-0 "Rstest 1.0: Testing at the Speed of Rspack - Rstest")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">JavaScript</span> <span class="jser-tag">test</span> <span class="jser-tag">rspack</span> <span class="jser-tag">ReleaseNote</span></p>

Rspackを利用したJavaScriptテストフレームワークのRstest 1.0リリース。
JavaScript APIとReporter APIの安定化、テスト実行速度とメモリ使用量の改善。
`extends`によるRsbuild/Rslib/Rspackの設定再利用に対応している。
Browser Modeでの実ブラウザ上のコンポーネントテスト、`@rstest/playwright`によるE2Eテストをサポートする。


----

## Prisma ORM 8 is here, and it&#039;s a big deal
[www.prisma.io/blog/prisma-orm-8](https://www.prisma.io/blog/prisma-orm-8 "Prisma ORM 8 is here, and it&#039;s a big deal")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">prisma</span> <span class="jser-tag">ReleaseNote</span> <span class="jser-tag">TypeScript</span> <span class="jser-tag">database</span></p>

Prisma ORM 8リリース。
スキーマを`contract.json`にコンパイルする方式へ変更、SQLファイルに代わるマイグレーショングラフとTypeScriptでのマイグレーションを導入。
メソッドチェーン形式のクエリAPI、型付きJSONフィールド、`@@discriminator`/`@@base`によるモデルの継承、`@@fullTextIndex`による全文検索に対応など

- [Release v8.0.1 · prisma/orm · GitHub](https://github.com/prisma/orm/releases/tag/v8.0.1 "Release v8.0.1 · prisma/orm · GitHub")

----
<h1 class="site-genre">アーティクル</h1>

----

## Nudeps
[nudeps.dev/](https://nudeps.dev/ "Nudeps")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">npm</span> <span class="jser-tag"> Tools</span> <span class="jser-tag">JavaScript</span> <span class="jser-tag">module</span></p>

npmパッケージをバンドラーやCDNなしでブラウザから利用するためのツール。
依存パッケージを`client_modules/`のバージョン付きディレクトリにコピーし、Import Mapsを生成する。
npmのライフサイクルフックで依存関係の変更時に自動更新し、CSSや画像などのアセット、CommonJS、npm workspacesにも対応している。

- [Nudeps: bundler-like imports, none of the baggage • Lea Verou](https://lea.verou.me/blog/2026/nudeps/ "Nudeps: bundler-like imports, none of the baggage • Lea Verou")

----
<h1 class="site-genre">サイト、サービス、ドキュメント</h1>

----

## tinybrowser-dev/tinybrowser: A pretty tiny browser you can embed anywhere.
[github.com/tinybrowser-dev/tinybrowser](https://github.com/tinybrowser-dev/tinybrowser "tinybrowser-dev/tinybrowser: A pretty tiny browser you can embed anywhere.")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">browser</span> <span class="jser-tag">WebAssembly</span> <span class="jser-tag">playwright</span> <span class="jser-tag">Selenium</span> <span class="jser-tag">servo</span></p>

組み込み向けの実験的なヘッドレスブラウザ。
Chrome DevTools ProtocolとWebDriver Classic/BiDiに対応し、PlaywrightやSeleniumから操作できる。
JavaScriptエンジンにはQuickJS-ngを使用し、HTML/CSSレンダリングエンジンのBlitzなどを組み合わせて構築されている。
Web APIの実装は一部に限られ、描画は単発のスクリーンショットのみに対応している。

- [Introducing tinybrowser](https://ericc.ch/posts/introducing-tinybrowser/ "Introducing tinybrowser")
- [GitHub - DioxusLabs/blitz: A radically modular HTML/CSS rendering engine · GitHub](https://github.com/DioxusLabs/blitz "GitHub - DioxusLabs/blitz: A radically modular HTML/CSS rendering engine · GitHub")

----

## Paper – design, share, ship
[paper.design/](https://paper.design/ "Paper – design, share, ship")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">Design</span> <span class="jser-tag">Tools</span> <span class="jser-tag">MCP</span> <span class="jser-tag">AI</span> <span class="jser-tag">HTML</span> <span class="jser-tag">css</span></p>

HTML/CSSをベースにしたキャンバスでUIを作成するデザインツール。
デザインをコードとして出力でき、MCP経由でAIエージェントがキャンバスの読み書きやコードベースとの連携を行える。
エージェントを通じてデザイントークンやコンポーネントを同期し、APIやデータベースのデータをデザインに取り込める。


----

## Elyx — Design with your agents, right where you build
[elyx.design/](https://elyx.design/ "Elyx — Design with your agents, right where you build")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">Design</span> <span class="jser-tag">Tools</span> <span class="jser-tag">React</span> <span class="jser-tag">AI</span> <span class="jser-tag">macOS</span> <span class="jser-tag">windows</span> <span class="jser-tag">linux</span></p>

デザインをコードと同じように管理できるデザインエディタ。
プレーンテキスト形式の`.elyx`ファイルにデザインを定義して保存し、Gitによる変更管理やReactコンポーネントの読み込みに対応している。
CLIやAI Agentでの操作に対応している。


----
<h1 class="site-genre">ソフトウェア、ツール、ライブラリ関係</h1>

----

## Redux Waypoint | Full-stack React, powered by Redux.
[waypoint.reduxjs.org/](https://waypoint.reduxjs.org/ "Redux Waypoint | Full-stack React, powered by Redux.")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">React</span> <span class="jser-tag">redux</span> <span class="jser-tag">RSC</span> <span class="jser-tag">library</span></p>

Reduxを使ったReact向けのフルスタックフレームワーク。
ルートやコンポーネントに定義した`loader`をサーバーで実行し、取得結果をコンポーネントに渡す。
`<Form>`からサーバーアクションを実行し、成功時に`loader`を再実行して表示を更新する。
ネストしたルート、React Server Components、Viteによるビルドに対応している。

- [Introducing Redux Waypoint 🧭 | Redux Waypoint](https://waypoint.reduxjs.org/blog/introducing-redux-waypoint "Introducing Redux Waypoint 🧭 | Redux Waypoint")

----
<h1 class="site-genre">書籍関係</h1>

----

## WebAssembly from the Ground Up
[wasmgroundup.com/](https://wasmgroundup.com/ "WebAssembly from the Ground Up")
<p class="jser-tags jser-tag-icon"><span class="jser-tag">WebAssembly</span> <span class="jser-tag">JavaScript</span> <span class="jser-tag">compiler</span> <span class="jser-tag">book</span></p>

JavaScriptでコンパイラを作りながらWebAssemblyを学ぶ書籍。
何もしないWasmを作成してWebAssemblyの構造の解説、Waferという言語のコンパイラを実装し、WebAssemblyの命令セットやバイナリ形式を学ぶ。


----
