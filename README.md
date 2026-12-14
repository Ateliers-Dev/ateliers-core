# Ateliers.Core

[![NuGet Version](https://img.shields.io/nuget/v/Ateliers.Core)](https://www.nuget.org/packages/Ateliers.Core/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Ateliers エコシステムのコア機能を提供する .NET ライブラリです。

## 概要

Ateliers.Core は、ロギング、実行コンテキスト管理、ログリーダーなどの共通機能を提供します。
他の Ateliers プロジェクト（MCP, VoiceEngine 等）の基盤として設計されています。

## 主な機能

### ロギング

- 複数の出力先（コンソール、ファイル、メモリ）
- ログレベル管理（Trace, Debug, Information, Warning, Error, Critical）
- カテゴリによるログの分類
- 相関IDによるログの追跡
- ログ保持ポリシー（自動クリーンアップ）
- 依存性注入（DI）サポート

### 実行コンテキスト

- 相関IDの自動管理
- スコープベースの管理（using ステートメント対応）
- ネストされたスコープのサポート
- 非同期処理対応（async/await）
- 依存性注入（DI）サポート

### ログリーダー

- 相関IDによるフィルタリング
- カテゴリによるフィルタリング
- ログセッションの読み取り

## インストール

Ateliers.Core は2つのフィードで配布しています。

| フィード | 置く版 | 公開のしかた |
| --- | --- | --- |
| Ateliers の自前フィード（Cloudflare R2 + Sleet） | プレリリース（`0.3.0-alpha.1` など）と正式版 | このリポジトリで `v<版>` のタグを push（自動） |
| nuget.org | 正式版 | このリポジトリの Publish to nuget.org（手動実行） |

### 自前フィードから使う

ソリューションの直下に `nuget.config` を置き、`Ateliers.*` を自前フィードに割り当てます。
書き方とフィードの URL の扱いは [利用側の nuget.config](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/consumer-nuget-config.md) を参照してください（認証は不要です）。

```xml
<PackageReference Include="Ateliers.Core" Version="0.3.0-preview.*" />
```

### nuget.org から使う

```bash
dotnet add package Ateliers.Core
```

パッケージマネージャーコンソールの場合:

```powershell
Install-Package Ateliers.Core
```

## クイックスタート

```csharp
using Ateliers.DependencyInjection;
using Ateliers.Logging.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();

// 実行コンテキストとロギングを登録
services.AddAteliersExecutionContext();
services.AddAteliersLogging(logging =>
{
    logging
        .SetCategory("App")
        .SetMinimumLevel(LogLevel.Information)
        .AddConsole()
        .AddFile();
});

var serviceProvider = services.BuildServiceProvider();
```

## ドキュメント

- [ロギング使用方法](src/Ateliers.Core/Logging/USAGE.md)
- [実行コンテキスト使用方法](src/Ateliers.Core/Context/USAGE.md)

## 対応環境

- **.NET**: 10.0 以降
- **C#**: 14.0 以降

## Ateliers エコシステム

- **Ateliers.Core** (このリポジトリ) - コア機能
- **[Ateliers.Ai.Mcp.Core](https://github.com/yuu-git/ateliers-ai-mcp-core)** - MCP 機能の基礎
- **[Ateliers.Ai.Mcp.Tools](https://github.com/yuu-git/ateliers-ai-mcp-tools)** - MCP ツール集
- **[Ateliers.Ai.Mcp.Servers](https://github.com/yuu-git/ateliers-ai-mcp-servers)** - MCP サーバー集

## パッケージの公開

| workflow | 動くとき | すること |
| --- | --- | --- |
| `CI/CD Pipeline`（[ci-cd.yml](.github/workflows/ci-cd.yml)） | main への push と PR、`v` で始まるタグの push | ビルド・テストと、build → `pack --no-build` でパッケージを作れることの確認。`v<版>` のタグの push では、そのあとで R2 の自前フィードに公開する |
| `Publish to nuget.org`（[ci-cd-nuget.org.yml](.github/workflows/ci-cd-nuget.org.yml)） | 手動実行のみ | 指定したタグを build・テスト・pack し、nuget.org に push して GitHub Release を作る |

### 自前フィード（タグで公開）

1. csproj の `Version`（例 `0.3.0-alpha.1`）を決めて main にマージし、CI が通っていることを確かめる。
2. `v` を付けた同じ版のタグ（例 `v0.3.0-alpha.1`）を main のコミットに付けて push する。
3. CI/CD Pipeline がテストと pack の確認をしたあと、`publish-feed` が [Ateliers-Dev/ateliers-nuget-feed-workflows](https://github.com/Ateliers-Dev/ateliers-nuget-feed-workflows) の reusable workflow（`@v1`）を呼び、バケット `ateliers-nuget-feed` の `ateliers/` に公開する。公開した ID と版、匿名 restore の確認結果は、この実行の Summary に出る。

次のときは公開せずに止まります。

- タグが `v<版>` の形でない、またはタグの版が csproj の `Version` と違う
- タグのコミットが main に入っていない
- Organization secrets の `NUGET_FEED_R2_*` がこのリポジトリに渡っていない（エラーは「Environment r2-production の Secret が足りません」と出る）
- ID が `Ateliers.` で始まらない、Atelier Yuu のフィードに同じ ID がある、同じ ID と版がもうある

一度公開した ID と版は上書きできません。直すときは新しい版とタグで出します。正式版のタグ（例 `v0.3.0`）も、R2 の自前フィードには自動で公開されます。

フィードの場所と許可する ID の接頭辞は [.github/nuget-feed.config.json](.github/nuget-feed.config.json) に書いてあります。ateliers-nuget-feed の `feed.config.json` と同じ内容にしてください（フォルダや接頭辞を変えるときは両方を直します）。

### R2 の資格情報

このリポジトリには Environment も PAT も要りません。R2 の資格情報は Ateliers-Dev の Organization secrets から渡します。

| Organization secret | 中身 |
| --- | --- |
| `NUGET_FEED_R2_ACCOUNT_ID` | Cloudflare のアカウント ID |
| `NUGET_FEED_R2_ACCESS_KEY_ID` | producer 用 R2 トークンの Access Key ID |
| `NUGET_FEED_R2_SECRET_ACCESS_KEY` | producer 用 R2 トークンの Secret Access Key |
| `NUGET_FEED_R2_PUBLIC_BASE_URI` | フィードの公開 URL の根（r2.dev の URL、末尾 `/`、フォルダ名なし） |

producer 用の R2 トークンは、Object Read & Write で対象をバケット `ateliers-nuget-feed` だけに絞ったものです。フィード側（ateliers-nuget-feed）のトークンとは別で、バックアップ用バケット `ateliers-nuget-feed-backup` には書けません。各 Secret の Repository access は、公開する producer のリポジトリ（今はこのリポジトリだけ）に絞ります。

reusable workflow は job に Environment `r2-production` を指定しているので、初回の実行でこのリポジトリにも同じ名前の Environment が自動で作られます。この Environment に Secret を入れないでください（入れると Organization secrets より優先されます）。

### 自前フィード（手動で公開）

タグを付けずに試したいときは、[Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) の Actions で **Publish** を手動で実行します。既定値は source-repository `Ateliers-Dev/ateliers-core`、source-ref `main`、project `src/Ateliers.Core/Ateliers.Core.csproj`。version を空にすると、csproj の `Version` のプレリリース部分を外して `-preview.<実行番号>` を付けた版で公開されます。

詳しくはフィード側の [運用手順](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/operations.md) と [決定記録](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/decisions.md) を参照してください。

### nuget.org（正式版）

1. csproj の `Version` を正式版にして main にマージし、CI が通っていることを確かめる。
2. `v0.3.0` のようなタグを付けて push する（R2 の自前フィードへの公開は上のとおり自動で始まるが、nuget.org への公開は始まらない）。
3. このリポジトリの Actions で **Publish to nuget.org** を実行し、tag にそのタグを入れる。
4. Environment `nuget-org` に Required reviewers が設定されていれば、承認後にテスト・pack を経て nuget.org へ push され、GitHub Release が作られる（プレリリース版のタグなら Pre-release）。

使う前に、このリポジトリに Environment `nuget-org`（Required reviewers にユウさん、Deployment branches and tags は Tag の規則 `v*`）を作り、その Environment の Secret `NUGET_API_KEY` に、`Ateliers.Core` に絞った push 用の nuget.org API キー（有効期限付き）を入れます。以前のキー「Ateliers AI MCP Packages」は 2026-12-07 に期限切れになっています。初めて出す前に、nuget.org で `Ateliers.Core` の owner が Ateliers 側のアカウントになっていることも確かめてください。

## ライセンス

このプロジェクトは [MIT License](LICENSE) の下でライセンスされています。

## 貢献

貢献を歓迎します！Issue や Pull Request をお気軽にお送りください。

## サポート

- **Issues**: [GitHub Issues](https://github.com/yuu-git/ateliers-core/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yuu-git/ateliers-core/discussions)

## 著者

- **yuu-git** - [GitHub](https://github.com/yuu-git)

## リリースノート

リリースノートは [CHANGELOG.md](CHANGELOG.md) を参照してください。
