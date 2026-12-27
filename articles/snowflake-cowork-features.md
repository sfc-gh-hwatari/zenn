---
title: "Snowflake CoWorkでできること：質問から資料作成、ダッシュボード、外部ツール連携まで"
emoji: "🤝"
type: "tech"
topics: ["snowflake", "cowork", "Snowflake CoWork","aiagent", "ai"]
published: false
publication_name: "snowflakejp"
---

:::message
著者はSnowflakeに所属しておりますが、本記事は個人の見解であり、所属する組織の公式見解ではありません。

:::

## はじめに

こんにちは。Snowflakeでソリューションエンジニアをしている渡利です。

Snowflake CoWork（以下、CoWork）は、Snowflakeにあるデータについて、普段の言葉で質問できるAIエージェントです。旧称はSnowflake Intelligenceです。答えをグラフや表で返すだけでなく、原因の調査や資料の作成、定期レポートの配信まで任せられます。

この記事では、業務で数字を扱う方（営業、マーケティング、経営企画など）に向けて、CoWorkで何ができるかを実際の画面で紹介します。エージェントの作り方や権限の設定など、管理者向けの内容は扱いません。

Snowflakeにはいくつかの画面があり、CoWorkはSQLを書かない人のための入口です。画面ごとの使い分けは、次の記事が分かりやすいです。

https://zenn.dev/snowflakejp/articles/be0c2053116787

:::message alert
機能の説明は2026年12月26日時点の公開ドキュメントに基づきます。画面は2026年12月25日と26日に撮影しました。機能の提供状況や画面は、今後変わる可能性があります。

:::

## CoWorkでできること

CoWorkは、Snowflake公式のAIチャット画面です。Snowflake上のデータを使って、エージェントに分析や資料作成、定型作業の自動化などを任せられます。

CoWorkでできることは、大きく6つに分けられます。

![Snowflake CoWorkでできることを6つに分けた図。聞く・深掘りする・資料にする・ダッシュボードで見る・任せる・つなぐのカードが並ぶ。](/images/snowflake-cowork-features/00-what-you-can-do.png)

| やりたいこと | 使う機能 | 提供状況 |
| --- | --- | --- |
| データに質問する | チャット | GA |
| 原因を調べる | Deep Research | GA |
| 分析を資料にする | ドキュメント生成（PowerPoint・HTML・PDF・Word） | GA |
| ダッシュボードを見ながら質問する | Dashboards | Public Preview |
| 結果を保存して共有する | アーティファクト | GA |
| 手順を保存して繰り返す | ユーザースキル | GA |
| 好みを覚えてもらう | メモリ | 頼んで覚えさせるのはGA、会話から自動で覚えるのはPublic Preview |
| 定期レポートを受け取る | Automations | GA |
| 外部のツールとつなぐ | コネクタ（MCP） | GA。今回のDraw.ioのつなぎ方（AI GatewayのTools）はPublic Preview |
| Slack・Teams・スマホから使う | 連携とモバイルアプリ | SlackとAndroidはPublic Preview、TeamsとiOSはGA |

使える機能とデータは、会社の管理者が用意したエージェントと権限で決まります。この記事と同じ画面にならない場合は、管理者に確認してください。

2026年6月のSnowflake Summitで発表された新機能の流れは、次のレポートが参考になります。

https://zenn.dev/finatext/articles/snowflake-summit-2026-cortex-cowork

## 今回試した環境

| 項目 | 内容 |
| --- | --- |
| 画面 | ai.snowflake.com（表示言語は英語） |
| エージェント | 検証のために用意した「リテール分析デモ」 |
| データ | Snowflake公式のGetting startedで使う、架空のアパレル小売のデータ（2025年5月〜8月の売上、キャンペーン、SNSの言及数、問い合わせ） |
| 資料のテンプレート | 架空のブランド「Frostberry Apparel」として、この記事のために作ったもの |

## 1. 質問すると、グラフと表で答えてくれる

CoWorkを開くと、質問の入力欄が表示されます。入力欄の下には、エージェントに設定された質問の例が並びます。

![CoWorkのホーム画面。入力欄の下にエージェント「リテール分析デモ」が選ばれ、質問の例が3つ並ぶ。](/images/snowflake-cowork-features/01-home.png)

入力欄の「＋」からは、ファイルの添付、Deep Research、スキル、コネクタを選べます。PDF、Excel、PowerPoint、画像などのファイルは、1つ50MB未満のものを5つまで添付できます。

![「＋」メニュー。Upload files、Deep Research（トグル）、Skills、Connectorsの4項目が並ぶ。](/images/snowflake-cowork-features/02-plus-menu.png)

「2025年6月〜8月の製品カテゴリ別の売上推移を見せて」と聞いてみました。

![回答画面。製品カテゴリ別の月次売上の折れ線グラフと、カテゴリごとの6月・7月・8月の売上表が表示されている。](/images/snowflake-cowork-features/03-chart.png)

推移はグラフ、内訳は表で返ってきました。7月はFitness Wearだけが、前月の約3倍に伸びています。

グラフの「Explore」を押すと、グラフと集計データが並んで表示されます。フィルターをかけたり、グラフの種類を変えたりするのもこの画面です。

![Explore画面。右側にグラフ、その下にTableとSQLのタブがあり、カテゴリ・月・売上金額の集計データが表示されている。](/images/snowflake-cowork-features/04-explore.png)

なお、このときの回答文には「約2.2倍」と書かれていて、表の値（約218万円から約678万円、約3.1倍）と合いませんでした。グラフと表が正しくても、文章の要約で計算を誤ることがあります。資料に使う数字は、表の値で確かめてください。

## 2. 原因を深掘りする：Deep Research

Deep Researchは、原因の調査のように、答えが1つに決まらない質問のためのモードです。「＋」メニューでオンにすると、入力欄に「Research」と表示されます。

![「＋」メニューでDeep Researchのトグルをオンにした状態。入力欄の下にResearchのチップが付いている。](/images/snowflake-cowork-features/06-deepresearch-toggle.png)

先ほどのグラフで気になった点を、「7月にFitness Wearの売上が伸びた理由を、キャンペーン・SNSの言及・サポート問い合わせの観点から調べて」と聞きました。

CoWorkは質問をいくつかの調査に分け、並行して調べてから結果を突き合わせます。今回は、問い合わせの分析と、キャンペーンとSNSの分析が別々に進み、最後に内容を点検するステップが入りました。結果は数分で返ってきました。

![Deep Researchの実行手順。データの取得とグラフの作成に続き、Swarm WorkerとSwarm Auditorの3つのステップと所要時間が並ぶ。](/images/snowflake-cowork-features/07-deepresearch-steps.png)

レポートの結論は「7月の伸びは、ほぼすべて7月1日〜7日の1週間に集中している」でした。同じ期間に、インフルエンサーのInstagram投稿が急増していたという分析です。

![Deep Researchのレポートの冒頭。7月の伸びが7月1日〜7日に集中し、同じ期間にインフルエンサーの投稿が急増したと説明している。](/images/snowflake-cowork-features/08-deepresearch-report.png)

![レポートの2章。SNSの言及数の日次推移の棒グラフで、7月1日〜7日だけ言及数が跳ね上がっている。](/images/snowflake-cowork-features/09-deepresearch-sns.png)

キャンペーンと問い合わせも調べたうえで、主な要因ではないと判断していました。最後には、分かったのは時期の一致までで、因果関係は確かめていないという注意書きもあります。根拠の数字と、まだ分かっていないことが分けて書かれているので、報告資料の下書きとして使いやすいと感じました。

## 3. 分析をそのまま資料にする：PowerPoint・HTMLレポート

CoWorkは、会話で進めた分析をもとに、PowerPoint、HTMLレポート、PDF、Wordのファイルを作れます。できたファイルはチャットの中でプレビューでき、ダウンロードして手元で直すこともできます。

### 自社のテンプレートでPowerPointを作る

PowerPointは、テンプレート（.pptx）を添付すると、そのデザインに合わせて作ります。今回は、架空のブランド「Frostberry Apparel」のテンプレートを用意しました。紺とベリー色を基調にして、表紙・本文・区切りの見本スライドを3枚入れています。

テンプレートを添付して、次のように頼みました。

![入力欄にfrostberry-template.pptxを添付し、経営会議用のPowerPointの構成と書き方を指定した依頼文を入力した状態。](/images/snowflake-cowork-features/10-pptx-prompt.png)

スライドの順番に加えて、「タイトルは結論を1文で書く」「グラフには期間と出典を入れる」と、資料の書き方も伝えています。

10分足らずで、8枚のスライドができました。

![生成された8枚のスライドの一覧。表紙、要点、KPI、週次推移、急増の要因、地域別、問い合わせのリスク、次のアクションが並ぶ。](/images/snowflake-cowork-features/11-pptx-slides.png)

テンプレートの紺とベリー色の配色と、タイトルの下の線が、全スライドでそろっています。見本スライドは消えていました。各スライドのタイトルは、「Fitness Wear急増の起点はインフルエンサー投稿、広告ではない」のような結論の1文です。

中でも分かりやすかったのが、5枚目の要因のスライドです。

![5枚目のスライド。日次売上の棒グラフにSNS言及数の折れ線を重ね、キャンペーン期間を帯で示す。右に売上・SNS・キャンペーンの根拠が並ぶ。](/images/snowflake-cowork-features/11b-pptx-slide-cause.png)

売上の棒グラフにSNSの言及数を重ね、キャンペーンの期間を帯で示しています。キャンペーン中の6月後半は、売上が伸びていません。SNSの投稿が増えた7月1日〜7日だけ、売上は跳ね上がっています。この関係を、1枚で読み取れます。右側には売上、SNS、キャンペーンの3つの根拠が、数字付きで並びます。グラフの下には、期間と出典（使ったテーブル）も入っていました。

チャットの回答には、ファイルのカードと資料の要点が表示されます。

![PowerPointの生成結果。frostberry-2025-summer-sales-review.pptxのカードの下に、作ったデッキの説明と主な結論が並ぶ。](/images/snowflake-cowork-features/12-pptx-answer.png)

回答の最後には、確認してほしい点も書かれていました。たとえば、データに通貨の情報がないので、金額を「35.03M」のように通貨なしで書いたことです。ThermoJacket Proは、問い合わせデータと商品マスタで商品名が一致せず、売上を出せなかったともありました。社外向けの資料として使う前に、こうした注意点を読んで直してください。

ダウンロードしたファイルでは、文字はすべて編集できるテキストでした。グラフは、3枚目が図形、4〜7枚目が画像で入っています。配色はテンプレートと同じ色ですが、スライドマスターは標準のものになっていました。社内のルールでマスターの使い方が決まっている場合は、生成したあとで確かめてください。

### 同じ内容をHTMLレポートにする

続けて、同じチャットで次のように頼みました。

> 同じ内容を、グラフ付きのHTMLレポートにしてください。冒頭にKPIカードを置き、スライドのようにスクロールして読める構成にしてください。グラフはマウスを合わせると数値が出るようにし、配色はテンプレートと同じ紺とベリーの色にしてください。

数分でできたHTMLレポートは、チャットの右側にプレビューで開きます。表紙、KPIカード、目次のあとに、PowerPointと同じ内容の7つの節が続きます。

![HTMLレポートのプレビュー。紺の表紙の下に4つのKPIカードと、各節へのリンクが並ぶ。](/images/snowflake-cowork-features/13-html-report.png)

グラフにマウスを合わせると、その日の数値が表示されます。

![HTMLレポートの要因の節。売上とSNS言及数とクリック数を重ねたグラフで、7月1日にマウスを合わせて3つの数値を表示している。](/images/snowflake-cowork-features/13b-html-tooltip.png)

なお、CoWorkは回答の中で、作業環境ではグラフのライブラリを読み込めず、グラフの表示は確認できていないと書いていました。プレビューで開くと、グラフは問題なく表示されました。AIが「確認できていない」と書いた点は、自分の目で確かめておくと安心です。

HTMLレポートのカードには「Publish artifact」のボタンがあり、押すとアーティファクトとして保存されます（5章）。

## 4. ダッシュボードを見ながら質問する：Dashboards

Snowflakeでは、ダッシュボードもAIと一緒に作れます。Snowsightの中でSnowflake CoCo（Cortex Code）に「こういうダッシュボードを作って」と頼むと、ダッシュボードが作られます。公開したダッシュボードは、CoWorkで開いて質問できます。この機能はPublic Previewです。

今回は、CoCoに次のように頼んでダッシュボードを作りました。

> 架空のアパレル小売の「2025年夏 売上ダッシュボード」を作ってください。上段にKPI（売上合計・販売数量・平均単価）、カテゴリ別の週次売上推移（折れ線）、地域別の売上（棒）、キャンペーン別のインプレッションとクリック数（表）を置き、期間・カテゴリ・地域のフィルターを付けてください。

CoCoはデータを確かめながら作業を進め、途中で集計の方法を選ぶよう確認してきました。数分でダッシュボードができ、金額の表示や期間の初期値も、チャットで頼んで直せました。

公開したダッシュボードをCoWorkで開くと、こう表示されます。上部のフィルターで期間・カテゴリ・地域を絞れます。画面の下には「Ask a follow-up about this dashboard」という入力欄があります。

![CoWorkで開いたダッシュボード。上段に売上合計・販売数量・平均単価のKPI、中段にカテゴリ別の週次売上推移の折れ線グラフと地域別売上の棒グラフ、下に質問の入力欄が並ぶ。](/images/snowflake-cowork-features/23-dashboard.png)

折れ線グラフを見ると、6月末の週にFitness Wearだけが跳ね上がっています。そこで、6月29日の週にFitness Wearが急増した理由を、地域別の内訳と合わせて聞きました。

![ダッシュボードについて質問した結果。左に回答、右にダッシュボードが並ぶ。回答はインフルエンサーNovaFitStarの投稿が原因で、SNS言及数が約19倍に増えたと説明している。](/images/snowflake-cowork-features/24-dashboard-chat.png)

回答は、ダッシュボードを開いたまま横に表示されました。ダッシュボードの数字に加えて、SNSの言及数やキャンペーンのデータも調べて、次のように答えています。

- 急増の原因は、インフルエンサー「NovaFitStar」がSNSでFitness Wearを取り上げたことと考えられる。
- SNSの言及数は、前の3週間の約19倍に増えた。
- キャンペーンは前の週から同じ規模で続いていたので、それだけでは説明できない。
- 4地域とも、通常の8〜9倍とほぼ同じように伸びた。

ダッシュボードで「何が起きたか」を見て、そのまま「なぜか」を聞けるのが便利な点です。ダッシュボードは、開いた人の権限で最新のデータを表示します。

Dashboardsについて詳しく知りたい方は、次の2本の記事がおすすめです。1本目はBIツールとの違いと、これからのBIの考え方を、2本目は実際の作り方を画面付きで解説しています。

https://zenn.dev/dataheroes/articles/snowflake-dashboards-2-and-future-of-bi

https://zenn.dev/kou_zenn/articles/snowflake-new-dashboard

## 5. 保存して共有する：アーティファクト

グラフ右上のブックマークのアイコンを押すと、アーティファクトとして保存されます。保存したものは、左のナビゲーションのArtifactsにまとまります。

![Artifactsの一覧。保存したカテゴリ別売上のグラフ、既存の月次売上推移のグラフ、HTMLレポートがカードで並ぶ。HTMLレポートのプレビューはぼかしている。](/images/snowflake-cowork-features/05-artifacts.png)

HTMLレポートのプレビューは、検証とは関係のない既存のものなので、ぼかしています。

保存したグラフとダッシュボードは、開いた人の権限でデータを取り直します。HTMLレポートやファイル、共有した会話は、保存した時点の内容を表示します。

会話全体を共有するときは、画面右上の「Share」を押します。押すとすぐにリンクがコピーされました。

![会話画面の上部。Shareボタンを押した直後に「Link copied. Share this link with others in your organization.」と表示されている。](/images/snowflake-cowork-features/14-share.png)

共有された人は、元のデータを見る権限がなくても、共有された内容を見られます。社外秘の数字や顧客名が入っていないか、共有する前に確かめてください。

## 6. いつもの作業を任せる：スキル・メモリ・Automations

### ユーザースキル：作業の手順を保存する

ユーザースキルは、繰り返す作業の手順を保存しておく機能です。`/スキル名` で呼び出せるほか、依頼の内容がスキルの説明に合うと自動で使われます。

「カテゴリ別・地域別の売上を前週比で集計し、要点を3つにまとめる『週次売上サマリー』スキルを作って」と頼むと、手順を整理してスキルを作ってくれました。

![スキル作成の回答。「週次売上サマリー」スキルを作りました、と表示され、呼び出し方の例とスキルの流れが並ぶ。](/images/snowflake-cowork-features/15-skill-created.png)

新しいチャットで `/` を入力すると、作ったスキルが候補に出ます。

![入力欄に「/」を入力した状態。メニューにweekly-sales-summaryとCreate newが並び、スキルの説明がツールチップで表示されている。](/images/snowflake-cowork-features/16-skill-slash-menu.png)

スキル名に続けて「2025年7月7日の週」と送ると、手順どおりに前週比を集計して、要点3つと表とグラフを返しました。

![スキルの実行結果。メッセージにweekly-sales-summaryのチップが付き、回答に全体・カテゴリ・地域の要点3つが並ぶ。](/images/snowflake-cowork-features/16b-skill-run.png)

なお、最初に試したときは、「作りました」という回答のあとも一覧に出ませんでした。2回目は同じ依頼で登録されました。作ったスキルは、Capabilities > Skillsか `/` のメニューに出ているかを確かめてから使ってください。

### メモリ：好みを覚えてもらう

「今後グラフは棒グラフを優先して。覚えておいて」と伝えると、回答の下に「Memory updated」と表示されました。

![メモリ保存の回答。グラフは棒グラフを優先して作ります、という返事の下に「Memory updated」と表示されている。](/images/snowflake-cowork-features/17-memory.png)

覚えた内容は、ユーザーメニューのSettings > Memoriesに並び、ここから削除もできます。

![SettingsのMemories画面。Reference saved memoriesのトグルと、保存されたメモリ（グラフは棒グラフを優先する）が表示されている。](/images/snowflake-cowork-features/18-memories-settings.png)

頼まなくても、会話から好みや訂正を自動で覚える機能もあります（Public Preview）。覚えた内容よりも、管理者の設定やその場の依頼のほうが優先されます。

### Automations：定期レポートを任せる

「この売上サマリーを毎週月曜9時にメールで送って」と頼むと、会話の中で定期レポート（Automation）が作られました。

![Automationの作成結果。週次売上サマリーのカードに、毎週月曜9時（Asia/Tokyo）のスケジュールと初回の配信日が表示されている。](/images/snowflake-cowork-features/19-automation-created.png)

作ったAutomationは、左のナビゲーションのAutomationsに並びます。この画面には、平日朝のブリーフィングや売上の異常の検知などのテンプレートもあります。

![Automationsの画面。Activeのタブに週次売上サマリーがあり、下にテンプレートが並ぶ。一覧の2件目はぼかしている。](/images/snowflake-cowork-features/20-automations-tab.png)

指示の文面は、会話の内容から自動で書かれていました。直前に作ったスキルの手順を守ることと、覚えさせた「グラフは棒グラフ」の2つが入っています。

![Edit automationの画面。名前、指示、エージェント、頻度、タイムゾーン、通知、外部アプリでできる操作の項目が並ぶ。](/images/snowflake-cowork-features/21-automation-edit.png)

配信のメールには、要点のまとめと、CoWorkで続きを質問できるリンクが入ります。頻度は毎時・毎日・毎週・毎月から選べます。

## 7. 外部のツールとつなぐ：コネクタ（MCP）

CoWorkは、MCP（Model Context Protocol）という共通の仕組みで、Snowflakeの外にあるツールともつながります。会社の管理者が有効にしたツールが、入力欄の「＋」メニューのConnectorsに並びます。Snowflakeが接続先として用意しているツールには、Jira・Confluence、Google ドライブ、Slack、Salesforce、Notionなどがあります。

今回は、ログインの要らない作図ツールのDraw.ioを、管理者の立場で有効にして試しました。Connectorsを開くと、Draw.ioに接続済みのチェックが付いています。

![「＋」メニューのConnectorsを開いた状態。Draw.ioに緑のチェックが付き、その下にAtlassianのConnectボタンが並ぶ。](/images/snowflake-cowork-features/25-drawio-connector.png)

Atlassianのように外部のサービスへのログインが必要なツールは、「Connect」から自分のアカウントで許可してから使います。

Draw.ioには、次のように頼みました。

> 7月にFitness Wearの売上が急増した理由を調べて、結果をDraw.ioでロジックツリーの図にしてください。売上の伸びを「数量」と「単価」に分け、数量が伸びた要因としてSNS（インフルエンサーの投稿）とキャンペーンを比べてください。図には根拠の数字も入れてください。

2分ほどで回答が返ってきました。手順を開くと、CoWorkはまずSnowflakeのデータを集計し、そのあとDraw.ioのツールを2回使っていました。コネクタのアイコンが付いた「XMLリファレンス取得」と「ロジックツリー作成」が、Draw.ioを使った手順です。

![回答の手順。データの取得のあとに、コネクタのアイコン付きでXMLリファレンス取得とロジックツリー作成が並ぶ。下に「draw.ioで開く」のリンクがある。](/images/snowflake-cowork-features/26-drawio-steps.png)

回答の「draw.ioで開く」を押すと、ブラウザのdraw.io（diagrams.net）で図が開きます。

![draw.ioで開いたロジックツリー。売上の伸びを数量と単価に分け、数量の要因としてSNSとキャンペーンを比べている。右下に結論のメモがある。](/images/snowflake-cowork-features/27-drawio-diagram.png)

売上の伸び（前月比+212%）を数量と単価に分け、伸びたのは数量だと示しています。数量の要因を見ると、SNSで紹介された1週間は、1日の販売数量が通常の約10倍でした。キャンペーンだけの期間は、施策前とほぼ同じでした。結論は右下のメモにまとまっています。

図の数字を元のデータで集計し直したところ、6月と7月の売上・数量・単価は一致していました。図の「通常の約50倍」は、Instagramだけで比べた言及数です。PowerPointの「約19倍」は、SNS全体で比べた値です。

図はdraw.ioの画面で編集して、画像として書き出せます。Snowflakeのデータで分析し、その結果を外部のツールで形にするところまでを、1つのチャットで頼めました。

管理者がこうしたツールを有効にする仕組み（Cortex AI GatewayのTools）は、次の記事でDraw.ioを例に紹介されています。

https://zenn.dev/snowflakejp/articles/01fc867db3bf02

## 8. どこからでも使う：Slack・Teams・スマホ

CoWorkは、ブラウザ以外からも使えます。

- Slackでは、DMやメンションで質問できます（Public Preview）。
- Microsoft TeamsとMicrosoft 365 Copilotからは、CoWorkと同じエージェントを使えます。
- スマホアプリ（iOS、Android）では、チャット、ファイルや画像の添付、音声入力が使えます。AndroidはPublic Previewです。

## まとめ

CoWorkで、質問からDeep Research、資料の作成、ダッシュボードでの深掘り、定期レポート、外部ツールとの連携までを試しました。どれも、チャットで頼むところから始まります。

試した中では、PowerPointとHTMLレポートの仕上がりが印象に残りました。構成と書き方を伝えると、10分足らずで会議資料のたたき台に使える資料ができました。ただし、金額の通貨や商品名のずれのようなデータの問題は、AIが気づいて書いてくれても、直すのは人です。回答の数字は表や元のデータで確かめ、資料は配る前に一度読んでから使ってください。

まずは、普段表計算ソフトで集計している質問を、そのままCoWorkに聞いてみてください。

## 参考資料

- [Overview of Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork)
- [Getting started with Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/getting-started)
- [Chart and Thread artifacts in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/artifacts)
- [Document generation in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/document-generation)
- [Snowflake Dashboards](https://docs.snowflake.com/en/user-guide/snowflake-dashboards)
- [User skills in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/user-skills)
- [Implicit user memory in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/user-memory)
- [Automations in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/automations)
- [MCP Connectors](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp-connectors)
- [Tools (Cortex AI Gateway)](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-ai-gateway/tools)
- [Available MCP servers](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers)
- [Snowflake データ活用 UI ガイド - 最適なツール選択で分析体験を向上させる（Snowflake Japan）](https://zenn.dev/snowflakejp/articles/be0c2053116787)
- [【Snowflake Summit 2026】Snowflake CoWorkで変わる「データに聞く」から「仕事を進める」への進化（Finatext）](https://zenn.dev/finatext/articles/snowflake-summit-2026-cortex-cowork)
- [Snowflake Dashboards 2.0が最高な理由と、これからBIに求められること（Snowflake Data Heroes）](https://zenn.dev/dataheroes/articles/snowflake-dashboards-2-and-future-of-bi)
- [Snowflakeの新しいダッシュボード（Dashboards 2.0）を試してみる（Kou-zenn）](https://zenn.dev/kou_zenn/articles/snowflake-new-dashboard)
- [Cortex AI Gateway-Part2: GAリリースにPreview以降の追加機能を検証（Snowflake Japan）](https://zenn.dev/snowflakejp/articles/01fc867db3bf02)
