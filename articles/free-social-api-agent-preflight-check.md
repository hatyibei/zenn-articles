---
title: "エージェントに渡す前にFree Social APIを点検。入金なしで残高が$0→$1に"
emoji: "🔍"
type: "tech"
topics: ["ai", "agent", "security", "api", "llm"]
published: true
---

![サムネイル](/images/free-social-api-agent-preflight-check/thumbnail.jpg)

こんにちは、八兵衛です。

Monid の Free Social API を、支出の上限 $0・支払い方法なし・全呼び出しに `maxCost: 0` で、2026年12月9日に14回、12月18日に3回呼びました。

意外だったのは、入金していないのに残高が $0 から $1 に増えていたこと。それでも `maxCost: 0` は、有料の呼び出しを実行前に止めました。一方で、入力ミスの 400 でも無料枠の残りは減りました。

持ち帰りは、そのまま打てる点検の curl、費用を止める Python のひな形、本番投入前のチェックリストです。

12月8日の告知は、12月18日時点で表示 2,744,427・ブックマーク 35,867。告知の言葉は「100% free」。でも Monid のキーは有料も呼べるキーで、それを止めたのは残高ではなく `maxCost` でした。保存した人が試す前に読む用に書きました。

ふだんは FDE（Forward Deployed Engineer）として、エージェントの本番運用に関わっています。「無料の SNS データ API」って、PoC でつい足したくなる部品ですよね？　だから、入れる前に確かめることを自分の手で並べてみました！

:::message
- 実測は 2026年12月9日 10:55〜11:02 と、12月18日 07:22〜07:24（JST）。日付のない記述は、12月9日に確かめたものです。
- 1か所の Linux 環境から合計17回呼んだだけで、速さ・安定性・正確さの評価ではありません。1日の回数の上限には当てておらず、回避する方法も扱いません。
- 支出の上限を API で確かめたのは12月9日だけです（12月18日のログにあるのは残高）。
- スクショは保存したログを端末ふうにした画像です（`$` の行は短くし、`#` の行は僕のメモ）。API キーと、チャンネル名・投稿者名などの個人名は載せていません。
:::

## 1. 出どころは Monid。typesafe ではない

入口は認証なしで確かめられます。

```sh
curl -sIL https://freeapi.so | grep -iE '^(HTTP/|location:)'
curl -s https://api.monid.ai/public/v1/stats
```

freeapi.so は 301 で Monid の宣伝ページに転送されます（12月9日も12月18日も同じ）。stats の `endpointCount` は、2節の表の件数とそのまま比べられます。

![freeapi.soの転送先とカタログ件数・残高確認](/images/free-social-api-agent-preflight-check/01_redirect_and_stats.png)

告知したのは Monid を作っている @shengkunye さん（2026年12月8日 03:35 JST）で、typesafe ではありません。日本語の紹介投稿の「typesafeから…リリース」は、確かめられた範囲の事実と合いません。typesafe の Jev は、クリエイターを採点する**有料の追加機能**（$0.042 / 1M input tokens）です。無料の中身は Monid 自身の提供者 `sft`（Simple Free Tools）。告知の「Open Source」の公開リポジトリに、`sft` のデータの取り方のソースは見当たりませんでした。

そして Monid は、ツールや API を1つのキーで呼べるサービスです。**同じキーで、有料のエンドポイントも呼べます**。エージェントに渡すのは、有料も呼べるキーです。

止める仕組みは、呼び出し（Monid では run）ごとに付ける上限額 `maxCost`。API の説明は「0 allows only free runs」です。

## 2. 9日あけたら、前提が3つ動いていた

| 項目 | 2026年12月9日 | 2026年12月18日 |
|---|---|---|
| 公開カタログの件数 | 4,422 | 4,557（+135） |
| `/free/tiktok/transcript` の health | outage（呼ぶと 503） | healthy（p50 3,534ms / p95 6,312ms） |
| アカウントの残高 | $0 | $1 |

![inspectの9日間比較](/images/free-social-api-agent-preflight-check/02_inspect_health_diff.png)

残高と health は、Monid のアカウントで作る API キーがあれば次の2つで見られます。`inspect` は run を作らずに、料金・health・p50/p95・入力の形を返します。

```sh
curl -s https://api.monid.ai/v1/wallet/balance -H "Authorization: Bearer $MONID_API_KEY"
curl -s -X POST https://api.monid.ai/v1/inspect \
  -H "Authorization: Bearer $MONID_API_KEY" -H 'Content-Type: application/json' \
  -d '{"provider":"sft","endpoint":"/free/tiktok/transcript"}'
```

キーを使う curl は、僕が小さなスクリプトから送った要求を、curl の形に書き直したものです。

`/free/reddit/search` の p50 も 13,770ms から 4,771ms に変わっていました。ただし healthy は `inspect` の表示です。12月18日に字幕が実際に取れるかは、確かめていません（呼んだ1回は、4節の 400 でした）。

12月9日にデータを取れた10回の往復は、3.701〜33.636秒とばらつきました。タイムアウトは、呼ぶ直前の `inspect` の p95 から決めるのがよさそうです。

そして残高の $1。支払い方法は登録していないので、僕が入金したものではありません。FAQ の「新規アカウントは $1 の無料クレジットから始まる」が付いたものと読んでいます（いつ付いたかは未確認。1枚目のスクショのメモの「付与済み」も、この読みです）。

入金しなくても、残高は増えることがある。「残高 $0 だから有料は呼ばれない」は、安全装置になりません。

これ、地味に怖くないですか？

## 3. 残高が $1 あっても、`maxCost: 0` は有料を実行前に止めた

12月18日、有料の `anyapi /reddit.search` に、`maxCost: 0` を付けてこの要求を送りました。

```sh
curl -s -X POST https://api.monid.ai/v1/run \
  -H "Authorization: Bearer $MONID_API_KEY" -H 'Content-Type: application/json' \
  -d '{"provider":"anyapi","endpoint":"/reddit.search","input":{"query":"python"},"maxCost":0}'
```

返ってきたのは HTTP 400 で、本文はこうです（`hints` は省きました）。

```json
{"code":400,"message":"Run not started: estimated cost ~$0.0012 is above maxCost $0. Raise maxCost to at least 0.0012 or choose a cheaper endpoint.","errorCode":"MAX_COST_EXCEEDED"}
```

実行後の残高も $1 のまま。残高 $0 だった12月9日も、同じ 400 でした。

![残高1ドル状態でmaxCost 0が有料APIを止めた結果](/images/free-social-api-agent-preflight-check/03_maxcost_guard.png)

ちゃんと止まりました。えらい！

ただし確かめたのは、このエンドポイントに `maxCost` を付けて、両日1回ずつ送った場合だけです。アカウント側の上限（Daily Budget $0・Per Call $0）だけで止まるかは試していません。なので僕の見方では、本番は二段で止めるのが筋です。

有料への導線は、見つけただけで4つありました。

- **エラーメッセージ**: 上の「Raise maxCost to at least 0.0012…」。省いた `hints` にも、安いエンドポイントを探す curl 例がありました
- **宣伝ページの取り消し線の値段**: `/free/reddit/search` の $0.0003 などは、同じ用途の有料エンドポイントの値段です
- **CLI 同梱のスキル**: 無料枠で断られたら、有料版の値段を確かめて切り替える手順があります（お金を使う許可が要る、という注意つき）
- **応答 JSON の `hints`**: 12月9日は、run が作られた12件すべてに入金の案内。12月18日に run が作られた1件（YouTube 検索）にそれはなく、別のエンドポイントを調べる curl 例が入っていました

どれも、人には親切な案内です。でも利用規約（Last updated November 23, 2026）の 2.3 は、エージェントが自分の判断でした呼び出し・購入も利用者の責任だとしています。エージェントが案内を読んで気を利かせた結果も、こちら持ちです。

## 4. 失敗しても run は COMPLETED。回数も減った

12月9日、503（TikTok の字幕）と 404（存在しない Reddit の投稿）は、どちらも run として `COMPLETED` と記録されました。成否は run の状態ではなく、HTTP・`providerResponse`・`output` で見ます。

12月18日は、字幕を `url` という入力キーで呼びました（正しくは `video`）。400 `VALIDATION_FAILED` は run が作られない種類のエラーなのに、`ratelimit-remaining` は 49（上限 50）。続く YouTube 検索で 48 になりました。12月9日の 400 でも、38 から 37 に減っています。

![400エラーでの回数消費と応答hints](/images/free-social-api-agent-preflight-check/04_ratelimit_and_hints.png)

- ヘッダの上限は2日とも 50、リセットは毎時00分（ページの「1時間50回」と同じ枠かは未確認）
- ページは「費用のかからない空の結果は数えない」と書きますが、ヘッダの残りはエラーでも減りました。1日の枠の数え方は分かりません
- 1日200回の残りを示すヘッダは見当たりません。リトライも含めて自分で数えます
- 404 は「非公開・削除・存在しない」を区別しません（カタログの説明）。エージェントに「存在しない」と言い切らせないこと

## 5. 中身を元ページに当てた結果（12月9日）

| 対象 | 元ページと合ったもの | 合わない・確かめられないもの |
|---|---|---|
| YouTube の動画 | タイトル・長さ・投稿日時、字幕6区切りの開始時刻 | コメント数は 10,000,000（元ページの表示は「10M」）と丸い値 |
| TikTok の動画 | 説明文・投稿日時・シェア 3,747 | いいね 135,476 対 135,500。元ページ側が丸い値で、どちらが正確か判断できない |
| Reddit の投稿 | タイトル・投稿日時（第三者アーカイブと） | 一覧の本文 `text` は null。スコアは 45,093 対 44,750 で、数は未確認 |

YouTube は字幕の時刻まで合いました。ここは素直にすごい！　ただ、コメントの日時は5件中4件が日付だけ。規約 7.3 にも、結果は不正確・不完全でありうるとあります。項目ごとに使い道を決めてから渡します。

## 6. 費用を止めるラッパーと、本番投入前のチェックリスト

2節・3節の要求に、今回分かった確認を足した Python のひな形です（**この形では、まだ1回も流していません**。タイムアウトや JSON でない応答の処理も省いています）。

```python
import json, os, urllib.request, urllib.error

BASE, KEY = "https://api.monid.ai", os.environ["MONID_API_KEY"]
# 1日200回の残りはヘッダに出ない。回数は呼び出し側で数える（00:00 UTC = 09:00 JST で戻す）

def post(path, body, timeout=60):
    req = urllib.request.Request(BASE + path, data=json.dumps(body).encode(), method="POST",
        headers={"Authorization": "Bearer " + KEY, "Content-Type": "application/json"})
    try:
        r = urllib.request.urlopen(req, timeout=timeout)
        return r.status, r.headers, json.loads(r.read())
    except urllib.error.HTTPError as e:
        return e.code, e.headers, json.loads(e.read())

def guarded_run(provider, endpoint, inp):
    _, _, info = post("/v1/inspect", {"provider": provider, "endpoint": endpoint})
    m = info.get("metrics", {})
    free = info.get("price", {}).get("amount", {}).get("value") == 0
    if not free or m.get("status") == "outage":
        return {"ok": False, "reason": "inspect で止めた"}  # 別の手段へ回す
    p95 = m.get("runTimeMs", {}).get("p95")
    code, headers, body = post("/v1/run", {"provider": provider, "endpoint": endpoint,
        "input": inp, "maxCost": 0}, timeout=p95 / 1000 * 2 if p95 else 60)
    body.pop("hints", None)  # 入金や別エンドポイントの案内はエージェントに渡さない
    ok = (code == 200 and body.get("output") is not None
          and body.get("providerResponse", {}).get("httpStatus") == 200)
    return {"ok": ok, "http": code, "remaining": headers.get("ratelimit-remaining"), "body": body}

# 例: guarded_run("sft", "/free/youtube/search", {"query": "python tutorial", "limit": 5})
```

p95 にかける余裕（ここでは2倍）は、自分の用途で決めてください。

### 本番投入前チェックリスト

ここからは、17回の実測から言える範囲での僕の見方です。

- [ ] 呼ぶ直前に `inspect` し、料金が $0 でない・outage のときは呼ばない
- [ ] 全 run に `maxCost: 0`。アカウント側の上限も $0 にして二段で止める
- [ ] 成否は HTTP・`providerResponse`・`output` で判定する（`COMPLETED` を信じない）
- [ ] `hints` はエージェントに渡さない。エラーの `message` も、渡す中身を選ぶ
- [ ] 1日の枠は自分で数える。リトライも数に入れる
- [ ] 残高・カタログの説明・health を定期的に取り、前回との差を残す
- [ ] 項目ごとに「使う／参考／使わない」を決める
- [ ] 止まっても別の手段に切り替えられる「差し替え可能な部品」として置く

## つまずいたこと

- **残高が FAQ と合わなかった。** FAQ は $1 から始まると言うのに、12月9日は $0、12月18日は $1。残高は毎回見るものでした
- **`hints` に従うと 503 に当たった。** 12月9日、TikTok の動画を取った応答の `hints` が勧めた字幕エンドポイントは、直後に呼ぶと 503 でした
- **説明文が2時間足らずで変わった。** `/free/reddit/search` の最大件数は、12月9日の 09:21 に「up to 25」、11:01 には「up to 10」
- **Reddit 本体と突き合わせられなかった。** 403・429 で取れず、第三者アーカイブとの比較どまりです
- **入力キーの違いで 400。** 4節の件。入力の形は `inspect` で先に見ます

## 使えない場面

- **本文や正確な数が要る用途。** 5節のとおり、本文の null、丸い値、確かめられない数があります
- **続くことが前提の機能。** CLI のタグ説明は free を「permanent」と書きますが、規約 4.1・5.1 では提供物も値段もいつでも変えられます。無料枠を保証する条項は見当たりませんでした
- **量が要る用途。** 1時間50回・1日200回の枠です
- **X のデータ。** 12月9日時点で、X 用の無料エンドポイントは一覧にありませんでした
- **データの取り方を説明する必要がある案件。** `sft` の取り方は確かめられていません
- **アクセスの再販や、個人をひそかに監視する用途。** 規約 3.3 が禁じています

## おわりに

9日で動いたのは、件数と health と残高でした。次の9日で何が動くかは分かりません笑

だから「無料の SNS データ API」は、呼ぶたびに確かめて、費用は残高ではなく `maxCost` で、回数はこちらで数えて止める、差し替え可能な部品として置く。それが今のところの僕の答えです。

同じ点検をして違う結果が出た方、ぜひ教えてください！
