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
| nuget.org | 正式版 | このリポジトリの `Publish to nuget.org`（手動実行のみ） |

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

このリポジトリの workflow は次のとおりです。R2 への書き込みはこのリポジトリからは行わず、R2 の資格情報もここには置きません。

| workflow | 動くとき | すること |
| --- | --- | --- |
| `CI/CD Pipeline`（[ci-cd.yml](.github/workflows/ci-cd.yml)） | master への push と PR | ビルド・テストと、build → `pack --no-build` でパッケージを作れることの確認 |
| `Publish to nuget.org`（[ci-cd-nuget.org.yml](.github/workflows/ci-cd-nuget.org.yml)） | 手動実行のみ | 指定したタグを build・テスト・pack し、nuget.org に push して GitHub Release を作る |

### 自前フィード（プレリリース）

1. 変更を master にマージし、CI が通っていることを確かめる。
2. [Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) の Actions で **Publish** を実行する。既定値は source-repository `Ateliers-Dev/ateliers-core`、source-ref `master`、project `src/Ateliers.Core/Ateliers.Core.csproj`。
3. version を空にすると、csproj の `Version` のプレリリース部分を外して `-preview.<実行番号>` を付けた版で公開される。一度公開した ID と版は上書きできない。

詳しくはフィード側の [運用手順](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/operations.md) を参照してください。

### nuget.org（正式版）

1. csproj の `Version` を正式版にして master にマージし、`v0.3.0` のようなタグを付けて push する（タグを push しても公開は始まらない）。
2. Actions の **Publish to nuget.org** を Run workflow から実行し、tag にそのタグを入れる。
3. Environment `nuget-org` に Required reviewers を設定していれば、承認後に公開される。

使う前に Settings で次を用意します。

- **Environments → New environment** で `nuget-org` を作り、Required reviewers に公開を承認する人を入れる。Deployment branches and tags は「Selected branches and tags」にして、`master` だけを許可する（workflow は master から実行し、公開するタグは入力で指定する）。
- その Environment の **Environment secrets** に `NUGET_API_KEY`（nuget.org で `Ateliers.Core` に絞った push 用のキー、有効期限付き）を入れる。リポジトリ全体の Secret には置かない。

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
