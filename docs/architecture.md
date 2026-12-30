# Architecture

## 設計の出発点

n800 は Intel 8080 を対象とする Rust 製のエミュレータである。先行する n80、n88 に比べ、CPU内部のデータ移動を構成要素間の転送として表現している。

現在の設計には、CPU内部のデータパスを追跡可能にする意図が読み取れる。これは実機の回路やTステートを完全に再現していることを意味しない。

## 現在の構成（2023-02-06 時点の実装）

| モジュール | 責務・構成 |
| --- | --- |
| `src/bits.rs` | ビット信号に関する共通trait |
| `src/bus.rs` | データバス、アドレスバス、読み出し・ロードのtrait |
| `src/register.rs` | 8ビットレジスタ、レジスタペア、マスク付きアクセス |
| `src/alu.rs` | ALU trait、演算器、状態フラグ |
| `src/memory.rs` | メモリtraitとRAM実装 |
| `src/processor.rs` | プロセッサ側の機能別trait |
| `src/instruction.rs` | 転送やメモリアクセスを表す汎用命令の実験的実装 |
| `src/processor/i8080.rs` | i8080固有のレジスタ構成、デコード、制御、実行ループ |

```mermaid
flowchart TD
    CTRL["命令デコード・制御"]
    REGS["レジスタ群<br/>A/F, BC, DE, HL, PC, SP, WZ, Tmp, Inst"]
    DB["8ビット データバス"]
    AB["16ビット アドレスバス"]
    ALU["ALU"]
    MEM["Memory"]
    CTRL -. 制御 .-> REGS
    CTRL -. 制御 .-> ALU
    CTRL -. 制御 .-> MEM
    REGS <--> DB
    DB <--> ALU
    ALU -. フラグ更新 .-> REGS
    REGS --> AB
    AB --> MEM
    DB <--> MEM
```

概念図。実際の8080回路図、信号タイミング図、クロック精度の保証ではない。

## 保存したい設計特性

- レジスタ間の信号を共有バス経由で表現する。
- ALUの演算結果と状態フラグを値として扱い、フラグの保持・更新責任をCPU側に残す。
- PC・SPも8ビットレジスタのペアとして操作できる構造を維持する。
- メモリの実体を交換可能にする。

これらは現時点の設計から読み取った方向性であり、公開APIや実装方法を永続的に固定する決定ではない。

## 未決定事項

### 再現粒度

- 命令単位の意味論（当面の検証対象）
- バス転送単位のマイクロ操作
- M-cycle / T-state、外部バス信号まで含む再現

後二者の精度やスケジューリング方式は未確定。現状の `execute()` をそのまま1クロックと解釈してはならない。

### メモリの所有権

2023-02-06 の変更で、CPUが所有するRAMから `Arc<Mutex<M>>` に移行した。
交換可能なメモリは有用だが、共有主体・同期要件・外部機器の接続方式は未確定。

単一CPU・単一スレッドの検証では、直接所有、借用、あるいは必要に応じた `Rc<RefCell<M>>` 等も候補。複数スレッドの設計が必要なら別途理由を明確にする。
現在の所有モデルを変える場合は、既存のバスとメモリの責務を保存できるか検討する。

### 命令の表現

現状では i8080 の命令デコードと実行が `I8080Console::execute()` に結合されている。
汎用 `Instruction<P>` trait は別途存在するが、移行が完了していない。
統合するか、命令デコードとマイクロ操作を分離するか、直接実行型を維持するかは未確定。

### 命令単位の互換性

- CALL と RST は次の命令を指す PC を PUSH と同じデータパスでスタックへ積む。SP を先にデクリメントして上位バイトを格納し、次に下位バイトを格納する。RET は逆順に読み出す。
- ALU は結果とフラグ候補を返し、CPU が命令ごとに保持するフラグを選ぶ。8080 の減算では CY に借りを、AC に下位ニブルの加算器からの桁上がりを記録する。8080 の ANA/ANI の AC には両オペランドの bit 3 の OR を使う。 [Intel 8080 Assembly Language Programming Manual, Rev. C](https://mark-ogden.uk/files/intel/publications/98-004C%208080%20Assembly%20Language%20Programming%20Manual-Jan76.pdf)、[Intel 8080/8085 Assembly Language Programming Manual, §1](https://bitsavers.trailing-edge.com/components/intel/MCS80/9800301D_8080_8085_Assembly_Language_Programming_Manual_May81.pdf#page=22)
- 8080 の非公式オペコード `CB` は JMP、`D9` は RET、`DD`・`ED`・`FD` は CALL として扱う。 [MAME の 8080 デコーダ](https://github.com/mamedev/mame/blob/master/src/devices/cpu/i8085/i8085.cpp)

### 外部I/O・割り込み

IN/OUT は標準入出力の仮実装、EI/DI は空実装。
ポートI/O、割り込み要求、割り込み許可状態、HALTからの復帰、EIの遅延効果などは、Intel 8080 の仕様と検証に基づいて設計する。

- IN/OUT の第2バイトは8ビットのデバイス番号で、転送先または転送元は A。フラグは保持する。 [Intel 8080 Assembly Language Programming Manual, Rev. C, pp. 38–39](https://mark-ogden.uk/files/intel/publications/98-004C%208080%20Assembly%20Language%20Programming%20Manual-Jan76.pdf)
- EI で有効化した割り込みの受付は次の命令の終了後。割り込み応答と HALT 復帰はシステムマニュアル第2章の Interrupt Sequences と Halt Sequences、バス・タイミングは同章の表2-1と図2-4・2-5を参照する。 [Intel 8080 データシート](https://mark-ogden.uk/files/intel/publications/8080%20Microprocessor.pdf#page=2)、[Intel 8080 Microcomputer Systems User’s Manual](https://www.bitsavers.org/components/intel/MCS80/98-153B_Intel_8080_Microcomputer_Systems_Users_Manual_197509.pdf#page=19)

## 関連する先行実装

- [n80](https://github.com/nishinoyama/n80): 列挙型の命令デコーダ、機械語による総和計算テスト。ALU再設計によりCPU本体はデフォルトブランチで無効化。
- [n88](https://github.com/nishinoyama/n88): CPU状態を消費して次の状態を返す設計。汎用traitの参考になるが、i8080の実行本体は未完成。

先行実装は参考資料であって、機械的に統合することを前提としない。
