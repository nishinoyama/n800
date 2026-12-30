# Development status

更新: 2026-12-30  
修正の起点は `6f4647b`。比較調査の対象は [98f78b7](https://github.com/nishinoyama/n800/commit/98f78b76fff174cba804153e50e71a3aff215be0)。

## 再開時の判断

本プロジェクト（n800）を3つの先行実装の中から再開対象に選択した。

[9181637](https://github.com/nishinoyama/n800/tree/9181637e192b6c6a0e866513bc7eef1e0443d19e) のレジスタ転送trait実装を参照し、`6f4647b` を起点に修正した。

## 実装状況

| 項目 | 状況 |
| --- | --- |
| レジスタ・バスの抽象化 | あり |
| ALU（加減算・論理・回転・DAA） | 8ビット加減算を全入力と Carry / Borrow 入力で検証。BCD 加算後の DAA とフラグ更新の代表例を検証 |
| 命令デコード・ディスパッチ | STAX、DCX、PUSH/POP、非公式 RET の誤ディスパッチを修正。全256オペコードの検証は未実施 |
| メモリ・レジスタ間転送 | 64 KiB RAM、LXI・SHLD/LHLD のバイト順、アドレス折り返しを検証 |
| 分岐・スタック | CALL/RET、RST、PUSH/POP（PSW含む）のバイト順と SP 更新を検証 |
| 命令実行ループ・HALT | あり。終了条件・割り込み連携は未検証 |
| ポートI/O | 標準入出力による仮実装 |
| 割り込み | EI/DI が空実装。未完成 |
| マイクロ操作・サイクル精度 | 未確定・未検証 |
| 完全なi8080互換性 | 未達成 |

## 残っている問題

| 優先度 | 箇所 | 問題・検証すべき点 |
| --- | --- | --- |
| P2 | `enable_interrupt`, `disable_interrupt` | 空実装 |
| P2 | `input`, `output` | ポート番号に基づく交換可能なI/Oモデルがない |

## 検証結果

Rust 1.95.0 で依存を取得し、修正前の `cargo check --all-targets` で旧APIとtrait実装の不整合を再現した。修正後は `cargo fmt -- --check`、`cargo check --all-targets`、`cargo test`（18件）、`cargo clippy --all-targets` が成功した。既存のコンパイラ・Clippy 警告は残っている。

同じ4コマンドを GitHub Actions の [Rust CI](../.github/workflows/rust.yml) で自動実行する。対象は `master` 宛ての PR と `master` への push。CI はローカル検証と同じ Rust 1.95.0 を使用する。

外部の CPU Exerciser は未実行。命令結果を実機と照合する際は、Intel 8080A 実機4個の CRC を記録した Processor Results #9 が参照値になる。 [8080/8085 CPU Exerciser, pp. 3–4](https://altairclone.com/downloads/cpu_tests/8080_8085%20CPU%20Exerciser.pdf)

## 推奨する再開手順

- [x] 依存crateを取得し、元のHEADの `cargo check --all-targets` でテストターゲットのコンパイルエラーを再現
- [x] 9181637との差分を調べ、転送traitを復元してテストを現在のメモリAPIに移行
- [x] 64 KiB RAMとアドレスの折り返しを検証
- [x] `execute()` を使い、PC・SP・レジスタ・フラグ・メモリを観測できる単体テストを追加
- [x] 転送、CALL/RET、RST、PUSH/POP の小プログラムを回帰テスト化
- [ ] 256オペコードのデコードと長さ・命令効果を整理（明記された仕様と非公式オペコードの扱いを区別）
- [x] 8ビット加減算を全入力と Carry / Borrow 入力で検証
- [ ] フラグ保持や論理・回転・DAA の入力範囲を追加検証
- [ ] どういう粒度で実機のタイミングを再現するか決定
- [ ] 外部I/O・割り込み・サイクル精度を必要に応じて実装

命令実装の拡大より先に、現状の命令が正しく動作することを計測可能にする。
