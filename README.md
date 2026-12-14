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
| Ateliers の自前フィード（Cloudflare R2 + Sleet） | プレリリース（`0.3.0-preview.12` など） | [Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) の Publish |
| nuget.org | 正式版 | [Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) の Publish to nuget.org |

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

公開はどちらのフィードも [Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) の workflow で行います。このリポジトリからは公開せず、R2 の資格情報も nuget.org の API キーもここには置きません。

| workflow | 置き場所 | 動くとき | すること |
| --- | --- | --- | --- |
| `CI/CD Pipeline`（[ci-cd.yml](.github/workflows/ci-cd.yml)） | このリポジトリ | main への push と PR、`v` で始まるタグの push | ビルド・テストと、build → `pack --no-build` でパッケージを作れることの確認。タグの push では、そのあとでフィード側の Publish を起動する |
| `Publish` | ateliers-nuget-feed | このリポジトリのタグの push（上の workflow が起動）と手動実行 | 指定したブランチかタグを pack し、R2 の自前フィードに公開する |
| `Publish to nuget.org`（[nuget-org.yml](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/.github/workflows/nuget-org.yml)） | ateliers-nuget-feed | 手動実行のみ | 指定したタグを build・pack し、nuget.org に push する |

### 自前フィード（タグで公開）

1. csproj の `Version`（例 `0.3.0-alpha.1`）を決めて main にマージし、CI が通っていることを確かめる。
2. `v` を付けた同じ版のタグ（例 `v0.3.0-alpha.1`）を main のコミットに付けて push する。
3. CI/CD Pipeline がテストと pack の確認をしたあと、フィード側の **Publish** をその版で起動する。起動した実行へのリンクは、この実行の Summary に出る。公開の結果はフィード側の実行で確かめる。

次のときは Publish を起動せずに止まります。

- タグが `v<版>` の形でない、またはタグの版が csproj の `Version` と違う
- タグのコミットが main に入っていない
- Environment `nuget-feed-dispatch` に Secret `NUGET_FEED_DISPATCH_TOKEN` がない

一度公開した ID と版は上書きできません。同じ版を出し直すことはできないので、直すときは新しい版とタグで出します。正式版のタグ（例 `v0.3.0`）も、R2 の自前フィードには自動で公開されます。

起動に使うトークンは、ateliers-nuget-feed だけを対象にした fine-grained PAT で、権限は Actions: write だけです（R2 の資格情報はここには置きません）。作り方は下の「起動用トークンの設定」を参照してください。

### 自前フィード（手動で公開）

タグを付けずに試したいときは、[Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) の Actions で **Publish** を手動で実行します。既定値は source-repository `Ateliers-Dev/ateliers-core`、source-ref `main`、project `src/Ateliers.Core/Ateliers.Core.csproj`。version を空にすると、csproj の `Version` のプレリリース部分を外して `-preview.<実行番号>` を付けた版で公開されます。

詳しくはフィード側の [運用手順](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/operations.md) を参照してください。

### 起動用トークンの設定

1. GitHub の Settings → Developer settings → Fine-grained tokens で、Resource owner `Ateliers-Dev`、Repository access は `Ateliers-Dev/ateliers-nuget-feed` だけ、Repository permissions は **Actions: Read and write** だけ（Metadata: Read は自動で付く）、有効期限付きのトークンを作る。Organization が承認を求める設定なら承認する。
2. このリポジトリの Settings → Environments で `nuget-feed-dispatch` を作り、Deployment branches and tags に Tag の規則 `v*` を加える。
3. その Environment の Secret に `NUGET_FEED_DISPATCH_TOKEN` としてトークンを入れる。
4. トークンの期限が切れたら作り直して入れ替える。

### nuget.org（正式版）

1. csproj の `Version` を正式版にして main にマージし、CI が通っていることを確かめる。
2. `v0.3.0` のようなタグを付けて push する（R2 の自前フィードへの公開は上のとおり自動で始まるが、nuget.org への公開は始まらない）。
3. [Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) の Actions で **Publish to nuget.org** を実行する。入力は source-repository `Ateliers-Dev/ateliers-core`、source-ref にそのタグ、project `src/Ateliers.Core/Ateliers.Core.csproj`。
4. フィード側の Environment `nuget-org` に Required reviewers が設定されていれば、承認後に nuget.org へ push される。

この workflow はテストを実行せず、GitHub Release も作りません。テストは手順 1 の CI で確かめ、Release が必要ならこのリポジトリで別に作ります。

Publish to nuget.org は、ateliers-nuget-feed のリポジトリ変数 `NUGET_ORG_PUBLISH_ENABLED` が `true` になるまで動きません。有効にする手順（Environment `nuget-org`、Secret `NUGET_API_KEY` など）はフィード側の [運用手順](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/operations.md#nugetorg-への正式版) を参照してください。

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
