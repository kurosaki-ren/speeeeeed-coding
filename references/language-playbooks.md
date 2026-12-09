# 主要言語別の決定論的ファストパス

この文書は、リポジトリの判定ファイルから主要12言語のいずれかであると判明したときだけ読み込み、未掲載の言語や独自構成は[環境条件別の高速化戦術](environment-tactics.md)へフォールバックし、表中の「＋」は前段が成功（終了コード0または異常出力ゼロ）したときだけ後続を実行する連結として利用シェルの記法へ置き換え、全量テストが数秒（10秒以内）で完了する規模ではL4でもL5の全量テストを直接実行する。

## 12言語のL1〜L5標準手順・CLI対応表

整形・一括修正・軽量静的検査・テスト絞り込み・終了コード判定をLLMによる手書きや自己評価へ委ねず標準CLIへ逃がすことで、待機時間と手戻りを最小化する。

| 言語（判定ファイル） | L1 構造・定義検索 | L2 決定論整形・自動修正 | L3 軽量検査・増分準備 | L4 単体絞り込み・即停止 | L5 全量機械ゲート |
|---|---|---|---|---|---|
| TypeScript / JavaScript（`package.json`, `tsconfig.json`） | 型・シンボル定義と呼び出し元検索 | `prettier --write <path>` ＋ `eslint --fix <path>`（または `biome check --write <path>`） | `tsc --noEmit`（型検査のみ、出力生成省略） | `vitest run <file> -t <name> --bail 1` / `jest <file> -t <name> --bail` / `node --test <file>` | 静的・構文・規約検査 ＋ `tsc --noEmit` ＋ 全量テスト ＋ 必要時全体ビルド |
| Python（`pyproject.toml`, `requirements*.txt`） | 関数・クラス定義とインポート参照の検索 | `ruff format <path>` ＋ `ruff check --fix <path>` | `ruff check <path>` ＋ 静的型チェッカ（`pyright` / `mypy`） | `pytest <file> -k <expr> -x --ff` | `ruff check` ＋ 静的型検査 ＋ `pytest` 全量 |
| Go（`go.mod`） | `go doc <pkg.Sym>` ＋ 定義・参照検索 | `gofmt -w <path>`（または `goimports -w <path>`）／ `go fix ./...` | `go vet ./...`（バイナリ出力なしの型・静的検査） | `go test -failfast -run <Regex> ./<pkg>` | `gofmt -l <changed_files>`（要件・CI指定時は `gofmt -l .`）＋ `go vet ./...` ＋ `go test ./...`（必要時 `go build ./...`） |
| Rust（`Cargo.toml`） | クレート・トレイト・構造体定義の参照検索 | `cargo fmt` ＋ `cargo clippy --fix --allow-dirty` | `cargo check --all-targets`（コード生成を省いた型・借用検査） | `cargo test -p <pkg> <filter> -- --nocapture` | `cargo test --workspace`（要件・CI指定時のみ `cargo clippy --all-targets` や変更ファイルへの `rustfmt --check <files>` を追加） |
| Java / Kotlin（`pom.xml`, `build.gradle*`） | クラス・インターフェース参照検索 | 既存フォーマッタ（`spotlessApply` / `ktlintFormat` 等） | テスト実行を省く増分コンパイル（`mvn test-compile -T 1C` / `gradle compileTestJava` 等、対応時はデーモン維持） | 単一テスト指定（`mvn test -Dtest=Class#method` / `gradle test --tests Class.method --fail-fast`） | 整形・静的検査 ＋ 全量 `mvn test` / `gradle check` |
| C# / .NET（`*.sln`, `*.csproj`） | 名前空間・型・インターフェース参照検索 | `dotnet format --include <path>`（対象絞り込み時） | `dotnet build --no-restore`（再復元を省く増分ビルド） | `dotnet test --no-build --filter FullyQualifiedName~<Name>` | `dotnet format --verify-no-changes` ＋ `dotnet build` ＋ `dotnet test --no-build` |
| Dart / Flutter（`pubspec.yaml`） | クラス・ウィジェット・状態定義の参照検索 | `dart format <path>` ＋ `dart fix --apply` | `dart analyze` / `flutter analyze` | `dart test <file> --plain-name <name>` / `flutter test <file> --plain-name <name>` | `dart format --output=none --set-exit-if-changed .` ＋ `analyze` ＋ 全量 `test` |
| C / C++（`CMakeLists.txt`, `Makefile`, `meson.build`） | ヘッダ・シンボル定義と `compile_commands.json` 参照検索 | `clang-format -i <path>` ＋ `clang-tidy --fix -p <dir> <path>`（対応時） | 単一ターゲット増分ビルド（`cmake --build <dir> --target <target>`）＋ `clang-tidy -p <dir> <path>` | `ctest --test-dir <dir> -R <regex> --output-on-failure` | 整形検査 ＋ 全ターゲットビルド ＋ `ctest --test-dir <dir> --output-on-failure` |
| Swift（`Package.swift`, `*.xcodeproj`） | プロトコル・型・拡張定義の参照検索 | 導入済み整形・修正ツール（`swift-format` / `swiftlint --fix` 等） | `swift build --build-tests`（差分モジュール増分ビルド） | `swift test --filter <TestSuiteOrMethod>` | 整形・静的解析（導入時）＋ `swift build` ＋ `swift test` |
| Ruby（`Gemfile`, `*.gemspec`） | クラス・モジュール・定数定義の参照検索 | `bundle exec rubocop -A <path>` | `ruby -c <path>` ＋ 静的型検査（導入時 `steep` / `srb`） | `bundle exec rspec <file>:<line> --fail-fast` / `bundle exec rails test <file>:<line>` | `bundle exec rubocop` ＋ 型検査（導入時）＋ 全量テスト |
| PHP（`composer.json`） | 名前空間（PSR-4）とクラス・トレイト参照検索 | `composer exec php-cs-fixer -- fix <path>`（または `composer exec phpcbf -- <path>`、終了コード0/1は修正成功） | `php -l <path>` ＋ 静的解析（`composer exec phpstan -- analyse` / `psalm`） | `composer exec phpunit -- --filter <name> --stop-on-failure` / `composer exec pest -- --filter <name> --bail` | 整形検査 ＋ 静的解析 ＋ 全量テスト |
| GDScript / Godot（`project.godot`, `*.gd`） | `class_name`・`signal`・関数定義と `.tscn` ノード参照の検索（導入時は Godot LSP） | `gdformat <path>`（導入時） | `godot --headless --path . --check-only --script <file>` でエラー出力（`SCRIPT ERROR:` / `Parse Error:` 等）ゼロを確認 ＋ `gdlint <path>`（導入時） | ヘッドレス単体実行（導入テストランナーで対象ファイル・テスト名のみ絞込） | `gdformat --check .` ＋ `gdlint .`（導入時）＋ 全量ヘッドレステスト ＋ 必要時のエクスポート確認 |

## 運用上の注意

リポジトリに上表の各段階（L1〜L5）に対応する独自のタスクランナーやスクリプト定義（Makefile・package scripts・ワークスペース設定等）がある場合はその段階に限りそちらを優先し（全量定義しかないスクリプトでL4の絞り込み実行を置き換えない）、原因を切り分けずにキャッシュ削除やフル再構築へ戻さない。
L5の追加リント・整形検査はタスク要件やCIで求められた場合のみ実行し、整形確認は原則として変更ファイルのみを対象にして未変更行の既存差分で再試行ループに入らないようにする（また、遅い全量テストを編集着手前に実行しない）。
