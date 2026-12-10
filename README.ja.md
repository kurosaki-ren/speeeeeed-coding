# speeeeeed-coding

[English](README.md) | **日本語**

`speeeeeed-coding` は、トークン削減よりも**壁時計時間（着手から検証済み完了までの実所要時間）と手戻りの最短化**を優先する、決定論的な AI コーディング用スキルです。全 6 段階（`L0`〜`L5`）の普遍的な `IF -> 行動` ルールと既存 CLI への委譲を組み合わせることで、待機時間と手戻りを減らします。

## できること

- **壁時計ボトルネックへの集中**: 最も遅い工程（`L0`〜`L5`）1 層だけに手を入れ、既存コードベースでは **Stabilization** を既定モードとして進め、停滞時は 4 パターンのサーキットブレーカーで即座に再試行ループを打ち切ります。
- **2 つの実行モード**: **Stabilization**（既定：影響範囲の絞り込み＋統合前の単発 L5 機械ゲート）と、**Exploratory PDCA**（試作の明示指示時のみ：最小実装＋並列スパイク＋10 秒スモーク確認）を切り替えます。
- **外部依存ゼロ**: 外部のコードグラフ基盤や特定言語の専用ランタイムに依存しない、プレーンな Markdown ルール集です。

## インストール

`skills` CLI または `git clone` で導入できます（Agent Skills 非対応環境では `SKILL.md` を直接システム／タスク指示として渡してください）。

```bash
npx skills add kurosaki-ren/speeeeeed-coding
```

手動でスキルディレクトリへクローンする場合:

```bash
git clone https://github.com/kurosaki-ren/speeeeeed-coding.git <skills-dir>/speeeeeed-coding
```

## 使い方と 1 ターン目の `rg` ハング対策

1. エージェントに `SKILL.md` を読み込ませます。`L0`〜`L5` の `IF -> 行動` ルールに従って動作し、ボトルネック診断や非標準環境への適応が必要な場面のみ [references/diagnostics-and-tactics.md](references/diagnostics-and-tactics.md) を参照します。
2. **`rg`（ripgrep）の導入推奨**: `L1` のコード調査では `rg` を最優先し、未導入時は自動で `git grep` や OS 標準検索へフォールバックします。規模を問わず `rg` を入れておくと探索が大きく速くなります（下記の計測結果参照）。
3. **非 TTY 環境での 1 ターン目 `rg` ハング防止ティップス**: 一部のエージェントは 1 ターン目で `read_file(SKILL.md)` と初回の検索コマンドを並列実行するため、`SKILL.md` を読み終える前に `rg` が走ることがあります。Windows のエージェントランナー等、非 TTY サブシェルで動作する環境では、グローバルの `AGENTS.md` または `CLAUDE.md` に次の 1 行を入れておくと、初回ターンから `rg` が stdin 待ちで止まる事故を防げます。

   ```text
   Always pass an explicit path to rg (e.g. rg -n "<pattern>" .).
   ```

## 実測ベンチマーク

`cli/cli`（Go `1,133` ファイル / `331` パッケージ）に対し、`AliasConfig.Has` 追加・`gh alias exists` 新設・`AliasConfig.Delete` シグネチャ変更を 1 セッションで行い、外部評価スクリプトと実ビルド・単体テストで採点した結果です（Gemini-4-hydrogen、各条件 `N=1`）。

| 条件 | 判定 | 壁時計時間 | ターン数 | ツール呼出 | ファイル読込 | 出力トークン |
|---|---|---:|---:|---:|---:|---:|
| Skill なし | PASS | 293s | 30 | 67 | 23 | 22,902 |
| `karpathy-guidelines` (`multica-ai/andrej-karpathy-skills`) | PASS | 270s (-7.8%) | 33 | 53 | 19 | 15,589 |
| **`speeeeeed-coding`** | **PASS** | **175s (-40.3%)** | **23** | **51** | **16** | 19,632 |

- **速度と慎重さのトレードオフ**: `karpathy-guidelines` は「速度より慎重さ優先」の設計どおり出力トークンを抑える（Skill なし比 `-31.9%`）一方でターン数は増え（`33` ターン、`270s`）、`speeeeeed-coding` は直列往復を `23` ターンまで減らして **`karpathy-guidelines` 比でも 35.2% 高速（`175s` 対 `270s`）** に完了しています。
- **`rg` 対 `git grep` フォールバック**（同一 `cli/cli` タスク、`N=1`）: `rg` 利用時 `178s`（`23` ターン、`rg` 10 回）対 `git grep` フォールバック時 `216s`（`28` ターン、`git grep` 17 回）で、壁時計時間が **-17.6%** 短縮しました。
- **同条件 4 並列 L5 ゲート最適化検証**（同一 `cli/cli` タスク、`N=1`）: `Auto-Fix-First & Stop-on-Zero` ルールの追加により、同時計測ベースラインの `305s`（`27` ターン、`54` ツール、`21,602` 出力トークン）から **`168s`（`-44.9%`、`19` ターン、`33` ツール、`14,296` 出力トークン）** へ短縮しました。

## ファイル構成

| ファイル | 役割 | 読込タイミング |
|---|---|---|
| `SKILL.md` | 既定の Stabilization モード、`L0`〜`L5` 決定論ルール、サーキットブレーカー、参照トリガ | スキル適用時に毎回読込 |
| `references/diagnostics-and-tactics.md` | 計測指標、単一ボトルネック診断、400 行レビュー上限、非標準環境向けフォールバック | 停滞診断や非標準構成への適応時のみ |
| `README.md` | 英語版の導入手順・1 ターン目 `rg` ティップス・ベンチマーク概要 | 導入時のみ（タスク実行中は非読込） |
| `README.ja.md` | 日本語版の導入手順・1 ターン目 `rg` ティップス・ベンチマーク概要 | 導入時のみ（タスク実行中は非読込） |

## ライセンス

MIT License
