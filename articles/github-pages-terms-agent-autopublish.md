---
title: "エージェントが作ったGitHub Pages、公開の記録では僕と見分けがつかなかった"
emoji: "🛂"
type: "tech"
topics: ["github", "githubpages", "aiagent", "security", "devops"]
published: true
---

![](/images/github-pages-terms-agent-autopublish/thumbnail.jpg)

こんにちは、八兵衛です。

僕のアカウントの公開リポジトリ 182 個を `gh api` で数えたら、Pages が有効なのは 1 個でした（2026-12-15 07:38 JST 時点、読み取りだけ）。作業記録では、検証用の Linux で動くエージェントが作って push したデモです。

そのコミットの author は僕ではない汎用の名前なのに、ビルドの pusher もデプロイの creator も僕のアカウント。公開の記録では、人とエージェントを見分けられませんでした。

しかも、規約（ToS B.3）が個人アカウントとは別に無料で1つ認めている machine account（機械アカウント）を、このデモの push には使っていませんでした。持ち帰りは、同じ数え方ができる `gh` のコマンドと、公開の前に人が確かめる工程（この記事では「関所」と呼びます）のチェックリストです。

きっかけは 12/8 に話題になった記事です。ある種類のサイトを Pages に載せてよいかを規約5種類から読み解き、載せないと人が決めていました。

では、人が決めない自動公開で、エージェントに何を許すか。その目で GitHub の利用規約を読み直した僕の答えは「関所より先に名義を分け、公開の最終操作は人に残す」です。

ふだんは FDE（Forward Deployed Engineer）として、エージェントの本番運用に関わっています。これは、その出口側の話です。

:::message
- やったのは読み取りだけで、**GitHub Pages に実際に公開するテストはしていません。** 11/13 のデモは前から公開されていたもので、この記事のために出したものではありません。
- 見たのは僕の公開リポジトリと GitHub の規約ページだけです。
- スクショは保存したログを端末ふうにした画像で、`$` の行は説明用に短くしています。コミットの author 名は伏せました（アカウント名は筆者名と同じなので、そのまま）。
:::

## まず自分のアカウントで数える（読み取りだけ）

Pages が有効なリポジトリ、全部言えますか？ `gh` にログインしていれば、そのまま打てます。書き込みの API は呼びません。

```sh
U=自分のユーザー名
gh api --paginate "users/$U/repos?type=owner&per_page=100" \
  --jq '.[] | [.name, .has_pages, .fork, .archived, .pushed_at] | @tsv' > repos.tsv
echo "公開リポジトリ数: $(wc -l < repos.tsv)"
echo "has_pages=true: $(awk -F'\t' '$2=="true"' repos.tsv | wc -l)"
```

Pages が有効なものがあれば、続けて「どこから・誰の名義で公開されたか」を読みます。

```sh
awk -F'\t' '$2=="true"{print $1}' repos.tsv | while read r; do
  echo "## $r"
  gh api "repos/$U/$r/pages" --jq '"build_type=\(.build_type) source=\(.source.branch // "-")/\(.source.path // "-") https_enforced=\(.https_enforced) public=\(.public) status=\(.status)"'
  gh api "repos/$U/$r/deployments?environment=github-pages&per_page=100" --jq '"pages deployments(直近100まで)=\(length) creators=\([.[].creator.login] | group_by(.) | map("\(.[0]):\(length)") | join(",")) latest=\(.[0].created_at // "-")"'
  gh api "repos/$U/$r/pages/builds?per_page=100" --jq '"pages builds(直近100まで)=\(length) pushers=\([.[].pusher.login] | group_by(.) | map("\(.[0]):\(length)") | join(",")) latest=\(.[0].created_at // "-")"'
done
```

僕が流した点検スクリプトから、ユーザー名を変数に置き換えて抜き出したものです（置き換えた形での流し直しはしていません）。僕の結果はこうでした（スクショには、ここに載せていない出力も2行写っています）。

```
公開リポジトリ数: 182
has_pages=true: 1
## ogp-break-lint
build_type=legacy source=main//docs https_enforced=true public=true status=built
pages deployments(直近100まで)=1 creators=hatyibei:1 latest=2026-11-13T11:25:55Z
pages builds(直近100まで)=1 pushers=hatyibei:1 latest=2026-11-13T11:25:45Z
```

![公開リポジトリ 182 個のうち Pages が有効なのは 1 個で、ビルドとデプロイの名義が自分のアカウントになっている端末出力](/images/github-pages-terms-agent-autopublish/01_pages_inventory.png)

見るのは `build_type`・`source`（どの push がそのまま公開になるか）と、`pushers`・`creators`（記録の上で誰が公開したか）です。非公開のリポジトリは数えていません。

## その 1 個の記録: コミットは別名、ビルドもデプロイも「僕」

`ogp-break-lint` の公開経路を、続けて読みました（2026-12-15 07:38〜07:44 JST、`gh api` の読み取りだけ）。

- **公開の経路**: `build_type=legacy`、source は main の `/docs`。main への push が、そのまま公開になる設定です
- **ビルドとデプロイ**: ビルドは 1 件。2026-11-13 20:25 JST、pusher は僕のアカウント、所要 19400 ms（約19秒）。github-pages 環境のデプロイも 1 件で、creator は僕のアカウント
- **コミット**: 3 件。公開のもとになった `5ca2e44` の author は汎用の名前で、僕の名前ではありません。`Co-Authored-By: Claude` の行も、3 件のどれにもありません
- **関所**: main のブランチ保護は `protected=false`。github-pages 環境の保護ルールはブランチの指定だけで、必須レビュアーは無し

![ビルド 1 件の pusher と所要時間、コミット 3 件、ブランチ保護と環境の保護ルールの端末出力](/images/github-pages-terms-agent-autopublish/02_pages_build_pusher.png)

このデモを作って push したのがエージェントだというのは、GitHub の記録ではなく、box（検証用の Linux）側の作業記録によるものです。その記録にあるのは、11/13 20:27 JST に公開を確かめたところまで。Pages を有効にした操作が、いつ・誰の・どの手段だったかは、どの記録にも出てきません。

もともとは「bot が起点のデプロイ」を数えるつもりでした。でも僕のリポジトリには Actions でデプロイする構成が無く（つまずいたことの節）、見えたのは別のものでした。

作ったのはエージェントで、コミットの author は汎用の名前。なのに pusher も creator も僕で、ブランチ保護にも環境の保護ルールにも人の関所は無し。

これ、地味に効きました。

## 条文: 責任は「出したアカウント」と所有者に残る、と読める

じゃあ、規約はこの状態をどう見ているのか。12/8 の記事も、規約を仕様書のように読み通していました。紹介した X の投稿は、12/9 09:27 時点で表示 103,230。元記事の題材はここでは扱わないので、リンクは置いていません。

規約は 2026-12-15 07:38 JST に取り直しました。[Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)（以下 ToS）の Effective date は April 27, 2026 で、12/9 に保存した版と同じです。読むのは、元記事が触れていない D.1 と B.3 です。

**D.1（Responsibility for User-Generated Content）**

> You are responsible for Your Content and any harm resulting from it. This includes Content you post, upload, or make available through the Service.

自分のコンテンツと、そこから生じる害の責任は自分にある。「サービスを通じて利用できるようにした」ものまで入ります（訳は僕）。定義（A. Definitions）でも、「Your Content」は「User-Generated Content that you upload, submit, or create」、「You」には「that directs the use of the Account」（アカウントの使い方を指図する者）が入っています。

**B.3（Account Requirements）**

> You must be a human to create an Account. Accounts registered by "bots" or other automated methods are not permitted. We do permit machine accounts:
>
> [...] A machine account is used exclusively for performing automated tasks. Multiple users may direct the actions of a machine account, but the owner of the Account is ultimately responsible for the machine's actions. You may maintain no more than one free machine account in addition to your free Personal Account.

アカウントを作れるのは人間だけ。「機械アカウント」は自動化の作業だけに使うもので、個人アカウントとは別に無料で1つまで持てます。何人で指図しても、最終的な責任は所有者にあります（途中の、人が設定するという定義の一文は略しました）。

**措置は GitHub の裁量（[AUP](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies) の Enforcement）**

> GitHub retains full discretion to take action in response to a violation of these policies, including account suspension, account termination, or removal of content.

ToS の M.3 も、理由や通知がなくても即時に止められる、と書いています。どちらも文面の話で、実際の運用は未確認です。

![2026-12-15 に取り直した Terms of Service から D.1・B.3・M.3 を抜き出した端末出力](/images/github-pages-terms-agent-autopublish/03_tos_d1_b3.png)

### 規約は「エージェント」を名指ししているか

取り直した4文書（ToS、AUP、[Additional Products and Features の規約](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features)、[GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)）で語を数えました。ToS の agent(s) 4 回は、どれも「officers, agents」のような GitHub 側の代理人の意味です。automated は、ToS ではアカウント登録・機械アカウントの定義・自動手段での取得・GitHub 側の自動スキャン、AUP では一括操作やスクレイピングなどの話で、AI は主に GitHub 自身の AI 機能の定義（A. Definitions）と J 節でした。J 節は外部のエージェントに当たるとは限らないので、根拠にしていません。

![4つの文書で agent、bot、AI、automated、machine account の出現数を数えた端末出力](/images/github-pages-terms-agent-autopublish/04_word_counts.png)

**エージェントが作って公開したサイトを名指しした条文は、この4文書にはありません。** ただし AUP の下にある個別ページ（AI ツールを扱うページもあります）は数えていないので、「GitHub の規約全体に無い」とまでは言えません。Pages の節が禁じているのは ToS・AUP・Pages の使用制限に違反する使い方で、誰が（何が）作ったかは区別していません。

| | 中身 |
|---|---|
| 条文に書いてある | 出したコンテンツと害の責任は利用者（D.1）。機械アカウントの行動の最終的な責任は所有者（B.3）。措置は GitHub の裁量（AUP Enforcement、M.3） |
| 僕の読み（推測） | エージェントが作って自動で出したサイトも、出したアカウントの「Your Content」になる。「エージェントがやったので」という免責は、文面からは読み取れない |

## 僕の見方: 先に名義を分け、公開の最終操作は人に残す

ここからは、エージェントを本番で動かす側としての僕の見方です。試したのは上の読み取りまでで、ここに書く設計は試していません。

### 1. 名義を分ける

上に引いた B.3 の段落の最後の一文のとおり、無料の機械アカウントは個人アカウントとは別に1つ持てます。でも今回のエージェントは、僕のアカウントで push していました。

同じ名義のままだと、あとで main のブランチ保護や github-pages 環境の必須レビュアーを置いても、エージェント自身が通れてしまうかもしれません。だから関所より先に、名義を分けます。

分けても、責任は分かれません（B.3 のとおり、最終的な責任は所有者）。得られるのは、公開の記録で人とエージェントを見分けられることと、関所を人だけが通れるようにできること、だと思っています。どちらも試していません。

### 2. 公開の最終操作は人に残す

名義を分けたうえで、公開前の確認を2種類に分けます。

| 機械で確かめる（数字と設定） | 人が判断する（文脈が要る） |
|---|---|
| 公開サイトは 1 GB まで | 個人や組織のプロジェクトの紹介か |
| デプロイは 10 分でタイムアウト | 商用取引が主目的になっていないか |
| ビルドは soft で 1時間に 10 回 | 広告や宣伝が主目的でないか（AUP 10節） |
| 公開経路・名義・保護の有無 | AUP 2節（User Safety）に当たらないか |

左は Pages limits（2026-12-15 07:38 JST 取得版）の数字で、機械で比べられます（ビルド回数の上限は、custom GitHub Actions workflow で公開するなら対象外）。右は機械に任せません。最後に決めるのは GitHub の裁量なので、こちらの判定が「問題なし」でも保証にならない。だったら、名義を持つ人が自分の目で見るほうが筋がいい。AUP 2節は書き写さないので、原文を一度読んでください。

なので、**公開の最終操作を人に残します。** エージェントは公開ブランチの手前まで。公開ブランチに入れるのは、エージェントとは別の名義を持つ人です。

## 持ち帰り: 「人が見る関所」チェックリスト

自動公開の流れを持っている人向けの問いです。1・2 と、3 の「誰の名義か」は、冒頭のコマンドで答えが出ます。

1. Pages が有効なリポジトリを、全部言えるか（僕: 182 個中 1 個）
2. どのブランチへの push が公開になるか（僕: main の `/docs`）
3. その push は誰の名義で、実際には何がやっているか。公開の記録（pusher・creator）から見分けられるか（僕: 名義は僕、やったのはエージェント、見分けられない）
4. エージェントと人で、名義を分けているか（僕: このデモの push は僕のアカウントで、分けていなかった）
5. 公開ブランチに入る前に、人が見る工程があるか（僕: ブランチ保護と環境の保護ルールには無し。読んだコマンドは残っておらず、載せていません）
6. 人が見るとき、何を見るかが決まっているか（目的、商用、広告、AUP 2節）
7. 規約を最後に取り直した日と、Effective date を言えるか

人が何を見るかは、僕もまだ決められていません。まず 4、次に 5 を埋めるのが先です。

## つまずいたこと

- **点検の設計が時間切れ**: 点検の設計を Claude の CLI に任せたら、900 秒で打ち切られて出力が空でした。代わりに box の作業担当（エージェント）が、読み取りだけのスクリプトを作って流しています。関所の記事なのに、点検はエージェント任せです笑
- **12/9 の保存版と比べられなかった**: テキスト化の方法が違い、行数の比較が参考になりませんでした。Effective date と D.1・B.3・M.3 は、原文から抜き出して確かめています
- **bot 名義の例が取れなかった**: `actions/deploy-pages` などで Actions からデプロイするワークフローが、僕のリポジトリで 0 件でした（code search、07:44 JST 時点）。bot が creator になったときの記録の残り方は見られていません
- **コマンドの全文が残っていない**: ブランチ保護と環境を読んだところは、出力だけを保存していました

## 使えない場面

- **法的な判断**: 規約の文面を読んだメモで、法的助言ではありません。組織や Enterprise 向けの契約は読んでいません
- **実際に公開したときの挙動**: Pages への公開テストはしていません。違反したときに何が起きるかも確かめていません
- **見ていない構成**: Pages が有効な 1 個は `build_type=legacy` です。Actions でデプロイする構成、非公開リポジトリ、組織や他人のリポジトリは見ていません
- **名義分けと関所の効き方**: 機械アカウント・ブランチ保護・必須レビュアーのどれも設定していないので、未確認です
- **規約が変わったあと**: 読んだのは 2026-12-15 07:38 JST 取得の版です。ToS は、重要な変更は 30 日前に通知するとしています。使うときは取り直してください

## まとめ

- 作業記録上はエージェントが作って push した 1 個が、GitHub の公開の記録では pusher も creator も僕。人とエージェントを見分けられず、読んだブランチ保護と環境の保護ルールにも人の関所はありませんでした
- 規約（D.1・B.3）からは、エージェントが作って公開したサイトでも、責任は出したアカウントと所有者に残る、と僕は読みました。エージェントが作ったものを名指しした条文は、読んだ4文書にはありません
- だから僕の結論は2段です。まず B.3 の機械アカウントで名義を分ける。そのうえで、公開の最終操作は人に残す
- 12/8 の記事の結論は、人が決めたものでした。自動公開の流れでそれを決められるのは、関所に立つ人だけです

次の宿題は、その 1 個の名義を分けて、関所を置くことです！

