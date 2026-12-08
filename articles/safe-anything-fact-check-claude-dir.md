---
title: "Xで見かけたsafe-anythingを追試、67件は旧版で再現し最新版は104件だった【2026/12】"
emoji: "🧪"
type: "tech"
topics: ["security", "claudecode", "rust", "ai", "github"]
published: true
---

![](/images/safe-anything-fact-check-claude-dir/thumbnail.jpg)

Xで見かけた監査ツール safe-anything の「1,195ファイルを0.03秒でスキャン」を、手元の Linux で追試しました。
README の 1,195ファイル・67件は、README の計測日（11/22、UTC）に出た旧版（v1.0.2）でぴったり再現！ でも最新版（v1.2.1）は104件。自分の `~/.claude` にかけた55件は、入れているプラグイン由来が1件だけでした。
知らないスキャナーを隔離して回すラッパーと手順、チェックリストを置いておきます。

こんにちは、八兵衛です。火曜は、話題のセキュリティツールや設定を試す回です！

先に正直に書いておくと、追試したのは 2026-12-04（金）の朝です。公開前の見直しが終わらず、出すのが今日（12/8）になりました。

なので今朝、2つだけ確かめ直しています。最新リリースは 2026-12-08 07:23 JST 時点でも v1.2.1 のまま。README の計測の表も同じ数字でした。スキャン自体は回し直していません。

## 1. 元のポストと、確かめたかったこと

https://x.com/Tyr_Nippon/status/2128291673553989777

2026-12-03 09:54 JST のポストです。「1コマンド＆0.03秒で丸ごとセキュリティ監査」「1,195ファイルを0.03秒でスキャン」、アップロードも不要、という紹介でした。

数字は [README](https://github.com/erkamyaman/safe-anything) と同じで、引用に見えます（投稿した方がご自身で測ったかは未確認）。なので照合先は README にしました。

README の計測条件は Apple M4、`--offline`、2026-11-22。Juice Shop（わざと脆弱に作ってある学習用アプリ）が 1,195ファイル・67件で、時間は 0.03〜0.13秒。版の記載はありません。

確かめたいのは3つ。67件は今も出るのか。「アップロード不要」は本当か。自分の点検に使えるか。ツールや紹介した方を責める話ではなく、「その数字は、どの版の、どの条件のものか」を確かめた記録です。

## 2. 追試の条件

- 計測した日: 2026-12-04（金）07:32〜07:36 JST。この記事の件数と時間は、すべてこの日のものです
- 環境: 検証用の Linux（以下 box）。Debian GNU/Linux 13、x86_64、vCPU 8、メモリ 15GiB。Claude Code 2.1.330、bubblewrap 0.12.0
- 版: [公式リリース](https://github.com/erkamyaman/safe-anything/releases)のバイナリ。2026-11-22 に出た v1.0.2 と、2026-12-02 に出た v1.2.1（日付は UTC）。sha256 は SHA256SUMS と一致。以下、v1.2.1 を「最新版」と書きます
- 対象: README の表のうち7リポジトリ（12/4 の朝に depth 1 でクローン。以下「12/4 の HEAD」）と、Juice Shop の 11/22 時点のスナップショット（12fc33f）
- 測り方: `--offline` で各5回、時間はツール自身の表示（`elapsed_ms`）の中央値

12/4 の時点で、作成から12日目の新しいツールでした（GitHub のスターは 12/4 朝に 991、12/8 朝に 1,060）。なので、**最初から箱に入れて動かしました**。bwrap（bubblewrap。Linux のサンドボックス用コマンド）で、ネットワークなし・ホームなし・対象は読み取り専用です。僕の判断で、ツールに問題が見つかったわけではありません。

スクショは端末の出力を画像にしたものです（列名とコマンドの行は短く直し、secret の指摘の場所と値は載せていません）。

## 3. 結果：67件は旧版でぴったり再現。最新版は104件

![Juice Shop を2つの版で各5回](/images/safe-anything-fact-check-claude-dir/02_juice_table.png)
*`juice-shop-1122` が 11/22 時点のスナップショット、`juice-shop` が 12/4 の HEAD（bbcf269）*

| 版 × Juice Shop の時点 | ファイル数 | 指摘 | 時間（中央値） |
| --- | --- | --- | --- |
| README の記載（Apple M4） | 1,195 | 67 | 0.03〜0.13秒 |
| v1.0.2 × 11/22 時点 | 1,195 | 67 | 40ms |
| v1.0.2 × 12/4 の HEAD | 1,197 | 67 | 186ms |
| v1.2.1 × 11/22 時点 | 1,202 | 104 | 447ms |
| v1.2.1 × 12/4 の HEAD | 1,204 | 104 | 448ms |

**旧版（v1.0.2）と 11/22 時点の Juice Shop で、1,195ファイル・67件。README とぴったり一致しました！** 旧版なら、12/4 の HEAD でも 67件です。

時間は 40ms（0.04秒）で、README の 0.03〜0.13秒の範囲内（マシンが違うので参考まで）。README に版の記載は無いので、言えるのは「README の計測日に出た版で合った」までです。

同じスナップショットを最新版（v1.2.1）で回すと、**104件**。critical 3 / high 76 / medium 22 / low 3 です（旧版は high 29 / medium 35 / low 3）。時間は 40ms → 447ms で、約11倍（それでも一瞬ですけどね）。同じスナップショットなのに、数えたファイル数も 1,195 → 1,202 に増えています（理由は未確認）。

ただし、2点。

- **約11倍は、11/22 時点どうしの比です。** 12/4 の HEAD どうしだと 186ms と 448ms で、差はもっと小さい
- **増えた原因は確かめていません。** ルール数は 72 → 112（secret のルールは 14 → 48）。指摘の内訳は、12/4 の HEAD で secret が 15 → 64 に増え、config は 28 → 14 に減っていました。どの変更が効いたのかは未確認です

紹介の数字のつもりで最新版を入れると、件数も時間も違って見えます。同じスナップショットで版だけ変えると、件数も時間も変わります。増えた分が正しい指摘かは、精査していません。

## 4. ほかの6リポジトリも照合した

最新版（v1.2.1）で 12/4 の HEAD を各5回（中央値 93〜175ms）。express と agent-skills は README と同じで、servers と skills は件数が同じ、ファイル数だけ増えていました。

件数がずれたのは DVWA（233／63 → 233／65）と flask（231／2 → 231／3）。どちらも HEAD のコミット日（2026-11-17、2026-10-30）は README の計測日より前で、ファイル数も同じです。旧版では回していないので、理由は未確認です。

## 5. 「アップロード不要」は本当か

README によると、ネットワークに出るのは依存チェックだけで、パッケージ名と版を OSV.dev（脆弱性情報のデータベース）に送ります。`--offline` で止まります。

では、ネットワークを切った箱で `--offline` を**付けずに**回すと？

![ネットワークなし／ありの結果](/images/safe-anything-fact-check-claude-dir/03_network.png)
*上がネットワークなしで `--offline` も付けなかった回。下がネットワークを許可した3回の集計*

- **ネットワークなし**: コード側の 104件は出たうえで、「Incomplete: the dependency check did not complete」と表示して**終了コード 2**（1.97 秒）。依存チェックが失敗したら 2 で終わる、と README にも書いてあり、そのとおりの動きです
- **ネットワークあり**（`SA_NET=1`、3回）: 158件。依存チェックは done、照合したパッケージは 2,100、中央値 6,216ms（4,986〜6,916）

オフラインの 104件に、依存の指摘 54件が加わった形です（158−104）。「0.03秒」は `--offline` の数字、ということでもあります。

で、本当か。**確かめられたのは途中までです。** 分かったのは「遮断してもコード側の結果は出る。許可すると OSV の名前解決が通る」まで。パケットの中身も通信先も見ていません。

## 6. 自分の ~/.claude にかけたら55件。入れているプラグイン由来は1件

ここからが、自分の環境の点検です（これも 12/4 の朝）。box の `~/.claude` から `settings.json` と `plugins/` だけを複製して、オフラインでスキャンしました（本体は書き換えず、複製は終わったら削除）。

![~/.claude の複製のスキャン結果](/images/safe-anything-fact-check-claude-dir/04_claude_home.png)
*3,634 ファイルで 55件。□ は日本語の文字化けです（見出しは上から場所別・種類別・重大度別・ルール別）*

55件！ 先月の [gitleaks の回](https://zenn.dev/hatyibei/articles/claude-transcript-secret-checkup)も55件でした。完全に偶然です笑

種類別は code 41 / agent 12 / secret 2 で、high が 22。ぎょっとしますよね？ でも場所で分けると、こうでした。

- `plugins/marketplaces`（カタログの複製）: 54件
- `plugins/cache`（入れているプラグインの実体）: 1件

入れているプラグインは2つ（pstack 0.15.36、skills-for-real-engineers 1.2.3）。そこから出た1件は `agent.remote-script`（high）で、pstack のスキルの手順書にある、VPN ツールの公式インストーラの案内でした。

```
curl -fsSL https://tailscale.com/install.sh | sudo sh
```

手順書の文面で、悪意の指摘ではありません。「スキルを実行させる前に人が読む」で足りる、というのが僕の判断です。

合計の件数ではなく、「どこにあるファイルか」で分ける。今回いちばん効いた読み方です！

### 設定ファイルは 0件。じゃあ安全？

`settings.json` のキーは4つで、指摘は 0件。よかった、安全だ！

…と言う前に、待ってください。そもそも設定ファイルは読めているのか？ 検証用のフォルダにダミーの設定を置いて、対照実験をしました（自分の設定は書き換えていません）。

- `{"permissions":{"defaultMode":"bypassPermissions","allow":["Bash"]}}` → 2 findings（どちらも high）
- `{"skipDangerousModePermissionPrompt":true}` だけ → 「No problems found.」

読めてはいます。でも、僕の設定に入っている `skipDangerousModePermissionPrompt` は検出対象外でした（[設定一覧](https://code.claude.com/docs/en/settings-reference)の説明は「Skip the confirmation dialog before bypassPermissions mode」。bypassPermissions モードに入る前の確認を省く設定、と読めます。確認したのはこの1行だけ）。

0件は「安全」ではなく、「このツールのルールに引っかからなかった」です。README にも「A clean scan means none of these 112 problems were found, not that the code is safe」と書いてあります。

## 7. 公開リポジトリ180個は105件。secret の48件を1件ずつ見た

フォークとアーカイブを除いた僕の公開 180 リポジトリも、同じ 12/4 の朝に depth 1 でクローンして、オフラインで回しました。

![公開リポジトリの集計](/images/safe-anything-fact-check-claude-dir/05_repos.png)
*合計 2,571 ファイル。指摘のあるリポジトリは 9 で、指摘は 105件（□ はここも文字化けです）*

critical 31 / high 34 / medium 33 / low 7。種類別は secret 48 / code 47 / agent 10。数字だけ見ると、かなり怖いです。

なので secret の 48件は、値を画面に出さず、前後の文脈と形だけを1件ずつ見ました。どれも、テストかドキュメントの例に見えるものです。テスト用のダミーを真面目に置いていたら、critical がずらっと並んだわけです笑

ただし、**サービス側での実在確認はしていません。** 言えるのは「本物の鍵はコミットされていないように見える」までです。code は `code.xss-inner-html` の 25件が最多で、未精査。今回は点検だけで、何も直していません。

## 8. 持ち帰り：隔離ラッパーと手順、チェックリスト

今回ずっと使ったラッパーです。`SA_NET=1` のときだけネットワークを許可します。

```bash:tools/sa
#!/usr/bin/env bash
# sa <bindir> <target> [safe-anything の引数...]
#   よく知らないスキャナーを「ネットワークなし・ホームなし・対象は読み取り専用」で動かすための bwrap ラッパー。
#   <bindir>  safe-anything の実行ファイルが入っているフォルダ
#   <target>  スキャンしたいフォルダ（サンドボックスの中では /t に見える）
#   SA_NET=1 を付けたときだけネットワークを許可する（依存パッケージの照合用）。
set -euo pipefail
BIN=$(readlink -f "$1"); TARGET=$(readlink -f "$2"); shift 2
NET=(--unshare-all)
if [ "${SA_NET:-0}" = 1 ]; then
  NET=(--unshare-all --share-net
       --ro-bind "$(readlink -f /etc/resolv.conf)" /etc/resolv.conf
       --ro-bind /etc/ssl /etc/ssl --ro-bind /etc/ca-certificates /etc/ca-certificates)
fi
exec bwrap "${NET[@]}" --die-with-parent --new-session \
  --ro-bind /usr /usr --symlink usr/lib /lib --symlink usr/lib64 /lib64 --symlink usr/bin /bin \
  --proc /proc --dev /dev --tmpfs /tmp --tmpfs /home \
  --ro-bind "$BIN" /sa --ro-bind "$TARGET" /t --chdir /t \
  /sa/safe-anything "$@"
```

`~/.claude` を点検する手順です。集計に使った自作スクリプトは長いので載せません。場所別に数えるだけなら `jq` と `grep` で足ります（box の同じレポートで、1 と 54 になるのを確かめました）。

```bash
# 0. 上の sa を tools/sa に保存して、実行権限を付ける
chmod +x tools/sa

# 1. 公式リリースのバイナリを取って、checksum を照合する（x86_64 の Linux）。OK と出なければ、ここでやめる
#    v1.2.1 は 2026-12-08 朝の時点の最新リリース。新しい版が出ていたら、件数は変わるかもしれない
v=v1.2.1; DL=$(mktemp -d /tmp/sa-dl-XXXXXX); mkdir -p "$DL/$v/bin"
gh release download "$v" -R erkamyaman/safe-anything -p "safe-anything-$v-x86_64-unknown-linux-gnu.tar.gz" -p SHA256SUMS -D "$DL/$v"
(cd "$DL/$v" && grep x86_64-unknown-linux-gnu SHA256SUMS | sha256sum -c -)
tar -xzf "$DL/$v/safe-anything-$v-x86_64-unknown-linux-gnu.tar.gz" -C "$DL/$v/bin" --strip-components=1

# 2. ~/.claude の設定とプラグインを複製して、複製をオフラインでスキャンする（対象は箱の中でカレントになるので「.」）
OWN=$(mktemp -d /tmp/sa-own-XXXXXX); mkdir -p "$OWN/.claude"
cp ~/.claude/settings.json "$OWN/.claude/"; cp -r ~/.claude/plugins "$OWN/.claude/plugins"
tools/sa "$DL/$v/bin" "$OWN" . --offline --fail-on never --json > claude_home.json

# 3. 場所で分けて数える（上が入れているプラグインの実体、下がカタログの複製）
jq -r '.findings[].path' claude_home.json | grep -c '/plugins/cache/'
jq -r '.findings[].path' claude_home.json | grep -c '/plugins/marketplaces/'
#    中身まで読むのは agent.* の行だけ（secret.* の行は出さない）
jq -r '.findings[] | select(.rule|startswith("agent.")) | "\(.rule)\t\(.path):\(.line)\t\(.snippet)"' claude_home.json

# 4. 片付け（claude_home.json には指摘行の抜粋が入るので、共有やコミットはしない）
rm -rf "$OWN" "$DL"
```

チェックリストです。かっこの中は box の結果。

1. 入れる前に checksum を照合する（2つの版とも OK）
2. 最初は隔離して `--offline` で回す（ネットワークなしで付けないと終了コード 2）
3. 紹介の数字は、版と日付を確かめる（67件は v1.0.2、v1.2.1 は 104件）
4. 件数は場所で分ける（55件中、入れているプラグイン由来は1件）
5. 0件の設定は自分でも見る（`jq 'keys' ~/.claude/settings.json`）
6. secret は値を出さず、場所と形で見る

## 9. つまずいたこと

- **`cargo install` は試す前にやめた。** crate の rust-version が 1.88 で、box の cargo は 1.85.1。公式リリースのバイナリを checksum 照合して使いました
- **集計の packages 列が 0 と 2100 に割れた。** Juice Shop のスナップショット側が 0、HEAD 側が 2100（オフラインなので依存の照合はしていません）。理由は未確認です
- **同じ旧版なのに、時間が 40ms と 186ms。** スナップショットと HEAD の差です。これも理由は分かっていません

## 10. 使えない場面

- **今日（12/8）の結果として読むこと。** 件数と時間は 12/4 の朝のものです。main ブランチは v1.2.1 のあとも更新が続いていて（最後の push は 12/8 06:25 JST）、そちらは試していません
- **README と時間を直接比べること。** box は Apple M4 ではなく、vCPU 8 の Linux です
- **設定の安全確認を丸ごと任せること。** `skipDangerousModePermissionPrompt` は検出対象外でした
- **secret が本物か、指摘が正しいかの判定。** README は「Every finding was read by hand」ですが、僕は Juice Shop の 104件を精査していません
- **試していない使い方。** MCP サーバー、Claude Code プラグイン、GitHub Action。上のラッパーも box（Debian 13）でしか動かしていません

## まとめ

README の 67件は、旧版と 11/22 時点の Juice Shop でぴったり再現。最新版（v1.2.1）は 104件。`~/.claude` の 55件は、場所で分けると、入れているプラグイン由来が1件でした。

紹介で見た数字は、どの版の、どの条件の数字か。いちばん持ち帰ってほしいのは、ここです。

みなさんの `~/.claude` は、場所で分けると何件になりますか？ まずは複製を箱に入れて、`--offline` で回してみてください！
