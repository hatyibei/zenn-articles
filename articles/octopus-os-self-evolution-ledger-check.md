---
title: "自己進化ハーネスOctopus OSの「追記専用」台帳、書き換えた行もエラーなしで読めた"
emoji: "🐙"
type: "tech"
topics: ["ai", "agent", "security", "rust", "llm"]
published: true
---

![](/images/octopus-os-self-evolution-ledger-check/thumbnail.jpg)

自己進化ハーネス「Octopus OS」の v0.1.1 を、手元の検証用 Linux（以下 box）で2回試し、監査の台帳とサンドボックスの設定をコードで確かめました。ハーネスを作る話ではなく、既製のハーネスを本番に置く前に、その記録と隔離を疑う話です。

意外だったのは台帳です。公式 README が「追記専用台帳」と呼ぶ `movements.jsonl` には、行どうしをつなぐハッシュが見つかりませんでした。3行の台帳の真ん中の行を、行数も番号も変えずに書き換えても、ライブラリで読み直すとエラーは出ず、書き換えた値がそのまま読めます（動いているランタイムでは未確認）。

2026-12-18 時点でスターは 1,540（12/11 は 1,388）、最新リリースは v0.1.2 と更新が続いていますが、この読み直しのコード（durable_ledger.rs）は、僕が実験に使ったコミットからその時点の main まで差分 0 行です。ハッシュの有無を手元で確かめる `rg` 1行と、本番に置く前のチェックリスト7項目を持ち帰りに置きます。

こんにちは、八兵衛です。FDE としてエージェントの本番運用に関わっています。「自己進化」と聞くと、ワクワクより先に「その記録、誰が守るの？」が気になる性分です。

:::message
触ったのは僕の box のローカルコピーだけで、他人のシステムには何もしていません。書き換えの細かいやり方は載せません。スクショは端末出力の画像で、一部の長い ID は途中を省いています。`$` 行の一部（`count sandbox_mode …` など）は、コマンドではなく表示内容の見出しです。

先に白状すると、AppArmor のない box ではタスクを投げる `exec` で止まり、モデルの返事までは届いていません。以下は、コードを読んだことと、ライブラリを直接呼んだ実験の話です。
:::

## 前提: 作者の主張と、「自己進化」の中身

きっかけは[この投稿](https://x.com/miu21590/status/2129996236925084013)（12/8 02:47 JST、12/9 09:33 ごろで表示 111,872）です。[Octopus OS](https://github.com/miuuyy/Octopus-SI-OS)（MIT）を「self-evolving harness built for autonomy」と紹介し、架空の第三次世界大戦に対応した、初めてお金を稼いだ、未解決の数学問題を34問解いた、100+ agents で動く、と続きます。どれも**作者の主張**で、リポジトリに根拠は見つかりませんでした。嘘だとは言いません。僕には確かめられなかった、というだけです。

仕組みは docs の見出しそのままで、「Self-modification is file editing」（REGISTRY_DESCRIPTORS.md 104行）。目標も権限もツールも JSON のファイルで、その置き場（レジストリ）に書ける権限を持つランは、普通のファイルツールでそこに書けます。

魔法ではなく、権限設計の話でした。

だから気になるのは2つ。記録（台帳）は信用できるか。サンドボックスの設定まで書き換えられるのか。

## 確かめ1: 「追記専用」の台帳は、ハッシュでつながっているか

境界を越えた動きは、拒否も含めて `ledger/movements.jsonl` に1行ずつ残ります。docs いわく「The log is append-only. It is your audit trail」（security-model.md 70〜74行）。

「追記のみ」って、誰が保証しているんでしょう？

1行の項目は seq、lamport、recorded_at_unix_ms、trace、kind、from、to、artifact、invocation_metadata の9つ（octopus-ledger の lib.rs 750〜761行）で、前の行のハッシュを持つ項目がありません。

### 手元で確かめる（rg 1行）

[リポジトリ](https://github.com/miuuyy/Octopus-SI-OS)を clone して、根元で打ちます。僕が打ったのは clone 版 9029c561 です。durable_ledger.rs と octopus-ledger-index の sqlite.rs は 2026-12-18 時点の main でも差分 0 行、行の項目を決める octopus-ledger は 12/11 07:25 JST 時点の main まで変化なしでした。

```sh
$ rg -n -i "prev_hash|previous_hash|hash_chain|chain" crates/octopus-ledger crates/octopus-ledger-store crates/octopus-ledger-index --type rust
crates/octopus-ledger-store/src/durable_ledger.rs:1383:        for (i, row) in rows.iter().enumerate().chain(rows.iter().enumerate().rev()) {
```

ヒットはイテレータの `.chain(` 1か所だけ。行どうしをつなぐハッシュチェーンは見つかりませんでした。

### 3行の台帳をいじって、読み直す

一時ディレクトリに3行の台帳（artifact を持たない最小の行）を作り、ファイルを直接いじってから、ライブラリの `DurableLog::replay` と `DurableLog::open` で読み直しました。

| | いじり方 | 読み直した結果 |
|---|---|---|
| A | 元のまま（対照） | 3行、seq 0,1,2 |
| B | 真ん中の行の宛先と時刻を書き換え | 3行。書き換えた値がそのまま読める |
| C | 真ん中の行を削除 | 2行、seq 0,2。飛び番でもエラーなし |
| D | 最後の行を削除 | 2行 |
| E | 真ん中を削除して seq を詰める | 2行、seq 0,1 |

対照の A を含む5パターンすべて、replay も open もエラーなしでした。

![台帳の行を書き換え・削除しても replay と open が通り、blob の改ざんテストは止まる端末出力](/images/octopus-os-self-evolution-ledger-check/02_ledger_tamper.png)

ただし、読み口はこの2つだけです。docs には、メモリ上の kernel index は「A shrunk or non-contiguous log is a typed refusal」（短くなった台帳や、番号が飛んだ台帳は拒む。LEDGER_INDEX.md 104〜105行）とあります。この index は通していないので、動いているランタイムなら、行数が減る C〜E は止まるかもしれません。未確認です。

それでも B は残ります。行数も番号も変えずに中身だけ変えた行は、番号や行数の検査では拾えません。拾うには行どうしをつなぐハッシュのような仕組みが要りますが、それが見つかりませんでした。

対照に、同じクレートの既存テストでは、blob を書き換えると `BlobIntegrity` で読み出しが止まります。ハッシュで守られているのは artifact の中身で、台帳の行ではありません。

台帳は普通のファイルで（僕の box では `-rw-r--r--`、所有者は僕）、Home を置いた OS ユーザーなら直接書き換えられます。`file.write` ツールの書き込み先に Home/ledger はありませんが、self_improvement の EE（権限の範囲を決める実行環境）テンプレートは `host_filesystem_root` を含むので、権限の上では台帳に届く道もありそうです（ランでは未確認）。

作者を責める話ではないです。docs は「One Home, one operator」と、マルチテナントの境界ではないことを言い切っています（security-model.md 137行）。本番の監査ログとして頼るなら、守るのは運用側の仕事です。

## 確かめ2: sandbox_mode は書き換えられるか

先に言うと、こちらはおおむね文書どおりでした。意外だったのは台帳のほうです。

OS のサンドボックス（Linux は AppArmor）は権限とは別の2層目で、既定は `sandbox_mode: "enforced"`。試用 Home の58ファイル（tool 40、interface 18）はすべて enforced でした。

`exec` のとき、Octopus はクライアント用にツールやインターフェースの「写し」を作ります。写しが元より緩くならないかを見る検査が `narrows()`（process_authority.rs 192行）です。Rust 1.96 以上（Cargo.toml の rust-version。僕は 1.96.1）で、同じファイルの tests に次のテストを足して打ちました。

```rust
#[test]
fn trial_sandbox_mode_narrows() {
    use super::ProcessSandboxMode::{Disabled, Enforced};
    for (orig, copy) in [(Enforced, Enforced), (Enforced, Disabled), (Disabled, Enforced), (Disabled, Disabled)] {
        let o = ProcessAuthoritySpec { sandbox_mode: orig, ..ProcessAuthoritySpec::default() };
        let c = ProcessAuthoritySpec { sandbox_mode: copy, ..ProcessAuthoritySpec::default() };
        println!("[narrows] original={orig:?} copy={copy:?} -> copy accepted as narrower: {}", c.narrows(&o));
    }
}
```

```sh
$ cargo test -p octopus-descriptors --lib trial_sandbox_mode_narrows -- --nocapture
[narrows] original=Enforced copy=Enforced -> copy accepted as narrower: true
[narrows] original=Enforced copy=Disabled -> copy accepted as narrower: false
[narrows] original=Disabled copy=Enforced -> copy accepted as narrower: true
[narrows] original=Disabled copy=Disabled -> copy accepted as narrower: true
```

false は「元が enforced、写しが disabled」の1行だけ。写しで緩める形は、`narrows()` の検査で止まります！

![narrows の検査4通りの結果と、file.write と self_improvement の root slot](/images/octopus-os-self-evolution-ledger-check/03_sandbox_narrows.png)

問題は「元」のほうです。

`file.write` の書き込み先にも self_improvement の EE テンプレートにも、`registry_tool_root` と `registry_interface_root` が入っています。disabled にした元のディスクリプタを拒む検査は、僕が読んだ範囲（descriptors、tool-registry、verifiers、interface-transport）では見つからず、docs もディスクリプタで disabled を選べると書いています（security-model.md 47行）。つまり仕様です。

12/9 に、止めた試用 Home で58か所を手で disabled にしたときは、再起動後の status が failures 0 でした。12/11 に1ファイルだけ書き換えて doctor を回そうとしたら、Octopus より先に、僕の作業環境の自動安全チェックに止められました笑。承認は求めず、そこでやめています。

大事な未確認が1つ。**ランが実際に `file.write` でそれをやれるかは、確かめていません。** ランが動いていないからです。言えるのは「権限の上ではレジストリに書ける道がある」「写しの検査は元の書き換えを見ていないように読める」までです。

## 持ち帰り: 本番運用（FDE）の目で見たチェックリスト

ここからは僕の意見です。grant（権限）を到着のたびにモデルの外側で組み立てて強制する作り（README 161行）は、本番でいちばん欲しい性質です！そのうえで、自分の設定を書き換えられるエージェントなら、Octopus に限らず次の問いが立つと思います。

1. 設定の置き場（レジストリ）に書ける権限を、どの環境・どのランに渡しているか。docs も、信頼できない入力を読む環境には、意図がない限りレジストリのパスを渡すな、と書いています
2. 写しだけでなく「元」の設定ファイルの変更を、差分で追えるか
3. サンドボックスを切った設定がいくつあるか、数えられるか
4. 監査ログは、行を書き換えられたり消されたりしたら気づけるか。気づけないなら、外に控えがあるか
5. 「完了」の検証器は何を確かめているか。作者自身が「A mark is only as strong as its verifier.」と書いています
6. ロールバックで戻る範囲はどこまでか。Octopus は「Rollback restores the bundle, not Home state.」（development.md 395行）で、自己改変の結果がたまる Home は戻りません
7. 隔離の前提（Linux なら AppArmor）が、本番の環境にあるか

4 は、上の `rg` と同じ要領で、台帳を書くコードに前の行のハッシュを持つ項目があるかを探すのが入口です（僕が打ったのは Octopus に対してだけです）。3 は、数えた結果の例が「つまずいたこと」のスクショです。

控えとしては、台帳の行数とその行数ぶんの sha256 を Home の外に定期的に残す案を考えていますが、まだ試していません。

## つまずいたこと

いちばん大きいのは、モデルの返事まで届かなかったことです。

Linux 版の隔離には AppArmor 4.0+ が要ります（linux.md 3〜7行、security-model.md 29〜33行）が、僕の box（Debian 13、Linux 6.12.115+。Octopus は v0.1.1 の Linux x64 ビルド済み tar.gz）のカーネルにはありません。12/11 の 07:27:24 に `exec` を打つと、07:29:28 に rc=1。「chat interface socket … did not appear within 120000ms」で、起動ログには「is in coma」が657行並びました。

![AppArmor のない box で exec が止まり、写しが 58→116 すべて enforced だった端末出力](/images/octopus-os-self-evolution-ledger-check/01_exec_stops.png)

ただ、止まり方は好印象でした。`exec` の前後で `sandbox_mode` を持つファイルは 58 → 116 に増え、116 すべて enforced。隔離を黙って弱めて先へ進むことはありませんでした！

- **doctor は通るのに**: 12/9 は doctor が PASS でも、同じ止まり方でした
- **Rust のバージョン**: box の Rust は 1.85 で、rust-version 1.96 に足りません。1.96.1 を別の場所に入れ、2クレートのテストだけビルドしました（約25秒）
- **disabled にしても通らない**: 12/9 に58か所を disabled にしても、exec が新しく作る写しは enforced でした

## 使えない場面

- **「自己進化は本当に動くのか」の判断**: 返事まで通していないので、材料になりません。既定の Gemini 4 Neon は Antigravity のアカウントがなく、Codex もサインインしていません
- **macOS や、AppArmor のある Linux**: 未確認です
- **実際の台帳**: 試用 Home の `movements.jsonl` は 0行のまま。実験はライブラリの `replay` と `open` の直呼びで、動いているランタイムが書いた行も、ランタイム側の検査（kernel index など）も見ていません
- **新しい版**: v0.1.2 は動かしていません。2026-12-18 時点の main と比べたのは台帳まわりの durable_ledger.rs・sqlite.rs・ledger-recovery.md（差分 0 行）だけで、サンドボックスまわりは 12/11 07:25 JST 時点の main までです

## まとめ

「追記専用台帳」には行どうしをつなぐハッシュが見つからず、手元の3行の台帳では、行数も番号も変えずに中身を書き換えた行が、ライブラリの読み直しでエラーなしにそのまま読めました。削除の3通りも読み直しは通りましたが、ランタイム側の検査なら止まるかもしれません（未確認）。

サンドボックスは、写しで緩める形は `narrows()` で止まりますが、元のディスクリプタを書き換える道は、権限の上では開いて見えます（ランでは未確認）。

「追記専用」は書き方の約束で、行の中身が変わったことまでは教えてくれない。これが僕の読みです。

冒頭の「その記録、誰が守るの？」の答えは、今のところ「運用する自分」でした。

AppArmor のある環境で返事まで通すのは、次の宿題です！
