---
title: "Snowflake CoWorkで何ができるか、主な機能を実際の画面で試した"
emoji: "🤝"
type: "tech"
topics: ["snowflake", "cowork", "aiagent", "llm", "ai"]
published: false
publication_name: "snowflakejp"
---

:::message
著者はSnowflakeに所属しておりますが、本記事は個人の見解であり、所属する組織の公式見解ではありません。

:::

## はじめに

こんにちは。Snowflakeでソリューションエンジニアをしている渡利です。

Snowflake CoWork（以下、CoWork）は、業務担当者が自然言語でデータに質問し、分析から資料作成、定期レポートまでを任せられるAIエージェントです。旧称はSnowflake Intelligenceです。2026年は、アーティファクトとドキュメント生成のGAに続き、11月のSnowflake Expedition 2026でProfilesとDashboardsが発表されました。

機能が増えてきたので、公開ドキュメントで機能を洗い出し、主な機能を実際の画面で試しました。前半では、業務で使う人向けに画面を中心に紹介します。後半では、管理者向けに有効化の前提と設定のポイントをまとめます。

:::message alert
製品仕様の説明は2026年12月26日時点の公開ドキュメントに基づきます。画面は2026年12月25日と26日に撮影しました。機能のステータス（GA・Preview）や画面は今後変わる可能性があります。

:::

## 結論

試して分かったことを、先にまとめます。

- 保存したグラフを最新のデータで更新できるかは、セマンティックビューの作りで決まりました。テーブル間のリレーションシップがないと、エージェントはデータをサンドボックスで結合し、保存したグラフにSQLが残りません。
- PowerPointとHTMLレポートは、どちらも「ドキュメント生成」の出力形式です。PDFとWordも作れます。エージェントにはcode executionツールが必要です。
- Deep Researchは、質問を複数の調査に分けて並列に進め、監査のステップを挟んでからレポートにまとめます。今回の質問では数分で結果が返りました。
- ユーザースキルとAutomationsは、どちらも会話から作れます。直前に作ったスキルとメモリの内容は、Automationの指示文にも反映されました。
- Cortex Analystが生成したSQLはユーザー本人の権限で実行されますが、Cortex Searchは検索サービスの所有者の権限で検索します。権限の設計は、ツールごとに確認してください。

## Snowflake CoWorkとは

CoWorkは、Webブラウザ（ai.snowflake.com）のほか、モバイルアプリやSlackからも使えます。Microsoft TeamsとMicrosoft 365 Copilotからは、CoWorkと同じエージェントを呼び出せます。

https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork

裏側では、Cortex Agentsが動いています。エージェントは複数のツールを組み合わせて回答します。たとえば、セマンティックビューを使うCortex Analyst、文書を検索するCortex Search、サンドボックスでPythonを実行するcode executionです。

![CoWorkの処理の流れ。質問する、振り分ける、ツールを使って調べる、回答・成果物の4段階を示した図。下にガバナンスとSnowflakeのデータが並ぶ。](/images/snowflake-cowork-features/00-how-it-works.png)

## 機能の全体像

公開ドキュメントと発表資料をもとに、CoWorkの機能を4つに分けて整理しました。

![Snowflake CoWorkの機能マップ。機能を4つの列に分けて並べ、下にCortex Agentsとガバナンスを置いた図。](/images/snowflake-cowork-features/00-feature-map.png)

機能ごとのステータスは次のとおりです。括弧内はGAになった時期で、確認できたものだけ載せています。Profilesは図の下段にあるCortex Agents側の機能なので、分類を「土台」としました。

| 分類 | 機能 | 概要 | ステータス |
| --- | --- | --- | --- |
| 聞く・調べる | チャット | 構造化データと文書に自然言語で質問する | GA（2025年11月） |
| 聞く・調べる | Deep Research | 質問を分解して並列に調べ、出典付きのレポートにする | GA（2026年7月） |
| 聞く・調べる | Extended thinking | 1つの回答をより深く推論する | GA |
| 聞く・調べる | ファイル添付 | PDF・Excel・pptx・画像などを最大5ファイル添付する | GA |
| 聞く・調べる | Analytical search | 大量の文書を横断して件数や傾向を集計する | Public Preview |
| 見せる・まとめる | チャート・表・地図 | Vega-Liteの大半の種類のチャートで可視化する | GA（地図はPreview） |
| 見せる・まとめる | アーティファクト | チャートや表を保存し、会話をスナップショットで共有する | GA（2026年6月） |
| 見せる・まとめる | ドキュメント生成 | PDF・Word・PowerPoint・HTMLを作る | GA（2026年10月） |
| 見せる・まとめる | Dashboards | Snowflake CoCo（Cortex Code）で作ったダッシュボードをCoWorkで開いて質問する | Public Preview |
| 任せる・繰り返す | Automations | 質問を定期的に再実行し、結果をメールで届ける | GA（2026年9月） |
| 任せる・繰り返す | ユーザースキル | 作業手順を保存し、`/スキル名` で呼び出す | GA（2026年8月にPublic Previewで開始） |
| 任せる・繰り返す | メモリ | 好みや前提を覚えて次の会話に使う | 明示的な保存はGA、自動学習はPublic Preview |
| つながる | MCPコネクタ | Gmail・Jira・Salesforceなどの参照と操作 | GA |
| つながる | Slack | DMやメンションでCoWorkに質問する | Public Preview |
| つながる | Teams / Microsoft 365 Copilot | 同じエージェントをMicrosoft 365から使う | GA（2025年11月） |
| つながる | モバイルアプリ | iOSとAndroidでCoWorkを使う | iOSはGA、AndroidはPublic Preview |
| 土台 | Profiles | 質問を専門エージェントへ自動で振り分ける | Public Preview |

ここからは、このうち実際に動かせた機能を画面で紹介します。

## 今回試した構成

| 項目 | 内容 |
| --- | --- |
| 画面 | ai.snowflake.com（表示言語は英語。Agent Studioは日本語） |
| エージェント | 検証用に作った「リテール分析デモ」（撮影後に削除） |
| データ | Snowflake公式のGetting startedで使う架空のアパレル小売データ |
| データの中身 | 売上、商品、キャンペーン、SNSの言及数、サポート問い合わせ（売上は2025年5月16日〜8月14日） |
| ツール | Cortex Analyst、Cortex Search、チャート作成、code execution |
| ウェアハウス | X-Small |

サポート問い合わせのチャット記録は、日本語に訳したテーブルを使いました。エージェントの定義は、後半の管理者向けの章に載せています。

## 前半：画面で見るCoWorkの機能

### 1. ホーム画面と「＋」メニュー

CoWorkを開くと、質問の入力欄とエージェントの選択ボタンが表示されます。入力欄の下には、エージェントに設定した質問の例が並びます。

![CoWorkのホーム画面。入力欄の下にエージェント「リテール分析デモ」が選ばれ、質問の例が3つ並ぶ。左端にナビゲーションのアイコンがある。](/images/snowflake-cowork-features/01-home.png)

左端のアイコンは、上から新しいチャット、Artifacts、Automations、Capabilities、検索です。Capabilitiesには、スキルとMCPコネクタ、エージェントのタブがあります。

入力欄の「＋」を押すと、追加の機能が選べます。

![「＋」メニュー。Upload files、Deep Research（トグル）、Skills、Connectorsの4項目が並ぶ。](/images/snowflake-cowork-features/02-plus-menu.png)

Upload filesでは、PDF、Word、Excel、CSV、pptx、画像などを添付できます。1ファイル50MB未満で、最大5ファイルまでです。添付したファイルはユーザーのステージに保存され、同じスレッドの中で使えます。

### 2. 質問すると、グラフと表で返ってくる

「2025年6月〜8月の製品カテゴリ別の売上推移を見せて」と聞いてみました。

![回答画面。製品カテゴリ別の月次売上の折れ線グラフと、カテゴリごとの6月・7月・8月の売上表が表示されている。](/images/snowflake-cowork-features/03-chart.png)

推移はグラフ、内訳は表で返ってきました。7月はFitness Wearだけが、前月の約3倍に伸びています。

ただし、回答文の「約2.2倍」は、表の値（約218万円から約678万円）と合いません。計算すると約3.1倍です。このあと実行したDeep Researchでは「約3倍」と出ていました。

グラフの「Explore」を押すと、グラフと集計データが並んで表示されました。フィルターの追加やグラフの編集もここで行います。

![Explore画面。右側にグラフ、その下にTableとSQLのタブがあり、カテゴリ・月・売上金額の集計データが表示されている。](/images/snowflake-cowork-features/04-explore.png)

手動のグラフ編集は、棒・折れ線・円・散布図に対応しています。それ以外のチャートは、チャットで変更を頼みます。

### 3. アーティファクト：保存して後から開く・共有する

グラフ右上のブックマークのアイコンを押すと、アーティファクトとして保存されます。保存したものは、左のナビのArtifactsにまとまります。

![Artifactsの一覧。保存したカテゴリ別売上のグラフ、既存の月次売上推移のグラフ、HTMLレポートがカードで並ぶ。HTMLレポートのプレビューはぼかしている。](/images/snowflake-cowork-features/05-artifacts.png)

一覧の上部には、名前の検索欄と、作成者・種類の絞り込みがあります。HTMLレポートのプレビューは、検証とは関係のない既存のものなので、ぼかしています。

アーティファクトには、次の種類があります。

| 種類 | 中身 | データの見え方 |
| --- | --- | --- |
| Chart | チャートや表 | 開いた人の権限でクエリを再実行する |
| Dashboard | ダッシュボード | 開いた人の権限でクエリを実行する |
| Report | HTMLレポート | 保存した時点の内容を表示する |
| File | PDFやPowerPointなどのファイル | 保存した時点の内容を表示する |
| Thread | CoWorkの会話 | 共有した時点の内容を表示する |

Chartは、最後に見てから12時間以上たって開くと、元のSQLを再実行して更新されます。再実行は見る人の権限で行われます。そのため、同じアーティファクトでも人によって結果は変わります。

今回保存したグラフは、エージェントがサンドボックスでデータを結合して作ったものでした。そのため、ExploreのSQLタブには「No SQL available」と表示されました。一覧を見ても、既存のグラフにある更新のアイコンが、今回のグラフにはありません。最新のデータで見直したいグラフは、SQLで集計した結果を保存してください。原因と対策は、後半の「セマンティックビューにリレーションシップを定義する」で説明します。

会話全体を共有するときは、画面右上の「Share」を押します。押すとすぐにリンクがコピーされました。

![会話画面の上部。Shareボタンを押した直後に「Link copied. Share this link with others in your organization.」と表示されている。](/images/snowflake-cowork-features/14-share.png)

共有した会話は、その時点のスナップショットです。共有された人は、元のデータへの権限がなくても、保存された内容を見られます。共有する前に、見せてよい内容かを確認してください。

### 4. Deep Research：「なぜ」を調べてもらう

Deep Researchは、原因の調査のような答えが1つに決まらない質問向けのモードです。「＋」メニューのトグルをオンにすると、入力欄に「Research」と表示されます。

![「＋」メニューでDeep Researchのトグルをオンにした状態。入力欄の下にResearchのチップが付いている。](/images/snowflake-cowork-features/06-deepresearch-toggle.png)

先ほどのグラフで気になった点を、「7月にFitness Wearの売上が伸びた理由を、キャンペーン・SNSの言及・サポート問い合わせの観点から調べて」と聞きました。

![Deep Researchの実行手順。データの取得とグラフの作成に続き、Swarm WorkerとSwarm Auditorの3つのステップと所要時間が並ぶ。](/images/snowflake-cowork-features/07-deepresearch-steps.png)

実行の手順を開くと、問い合わせの分析と、キャンペーンとSNSの分析が、別々のSwarm Workerとして動いていました。あわせて、Swarm Auditorが共有メモを監査するステップも入っています。所要時間は、それぞれ34.6秒、53.0秒、1分26秒でした。

![Deep Researchのレポートの冒頭。7月の伸びが7月1日〜7日に集中し、同じ期間にインフルエンサーの投稿が急増したと説明している。](/images/snowflake-cowork-features/08-deepresearch-report.png)

レポートの結論は「7月の伸びは、ほぼ全部が7月1日〜7日の1週間に集中している」でした。同じ期間に、インフルエンサーのInstagram投稿が急増していたという分析です。

![レポートの2章。SNSの言及数の日次推移の棒グラフで、7月1日〜7日だけ言及数が跳ね上がっている。](/images/snowflake-cowork-features/09-deepresearch-sns.png)

キャンペーンと問い合わせについても調べたうえで、主な要因ではないと判断していました。レポートの最後には、分かったのは時期の一致までで、因果関係は確かめていないという注意書きがあります。数字の根拠と、分かっていないことを分けて書いてくれるので、人に渡す資料の下書きとして使いやすいと感じました。

ドキュメントによると、調査には最大10分ほどかかります。エージェントでWeb検索を有効にしていれば、Webの情報も調べて出典に含めます。今回のエージェントはWeb検索をオフにしていました。

### 5. ドキュメント生成：PowerPointとHTMLレポート

同じ会話で「ここまでの分析を経営層向けに5枚程度のPowerPointにまとめて」と頼みました。

![PowerPointの生成結果。fitness-wear-july-sales-analysis.pptxのファイルカードに、ダウンロードと拡大のボタンが付いている。](/images/snowflake-cowork-features/10-pptx-card.png)

数分で、5枚のスライドが完成しました。ファイルカードの拡大ボタンを押すと、CoWorkの中でスライドが開きます。

![PowerPointのプレビュー。表紙、カテゴリ別の月次売上の棒グラフ、売上とSNS言及数を並べたグラフのスライドが縦に並ぶ。](/images/snowflake-cowork-features/11-pptx-preview.png)

途中で一度コマンドが失敗しましたが、エージェントがやり直して完成させています。完成後にはスライドを画像にして全ページを確認し、折り返していた見出しを短くしたと報告がありました。

続けて「同じ内容をグラフ付きのHTMLレポートにして」と頼みました。

![HTMLレポートの生成結果。ファイルカードにPublish artifactボタンがあり、その下にレポートの構成が説明されている。](/images/snowflake-cowork-features/12-html-card.png)

HTMLのファイルカードには、アーティファクトとして公開する「Publish artifact」ボタンがあります。今回は公開せず、プレビューだけを確認しました。

![HTMLレポートのプレビュー。タイトルの下に要点と、約3.1倍・約10倍・3,699件の3つの数字のカードが並ぶ。](/images/snowflake-cowork-features/13-html-preview.png)

PowerPointでは、会社のテンプレート（.pptx）をチャットに添付すると、そのデザインに合わせて作れます。毎回同じ構成で作りたい場合は、ユーザースキルやエージェントのスキルで手順を決めておく方法もあります。

### 6. ユーザースキル：作業の手順を保存する

ユーザースキルは、繰り返す作業の手順を保存しておく機能です。`/スキル名` で明示的に呼び出せるほか、会話の内容がスキルの説明に合うと自動で使われます。

新しい会話で「カテゴリ別・地域別の売上を前週比で集計し、要点を3つにまとめる『週次売上サマリー』スキルを作って」と頼みました。

![スキル作成の回答。「週次売上サマリー」スキルを作りました、と表示され、呼び出し方の例とスキルの流れが並ぶ。](/images/snowflake-cowork-features/15-skill-created.png)

CoWorkは手順を整理し、「次のセッションから使えます」と答えました。実行の手順を開くと「Loaded skill skill-development」とあり、スキル作成用の手順を読み込んでから作っていました。

新しいチャットで `/` を入力すると、作ったスキルが候補に出ます。説明と、呼び出しのきっかけになる言葉も表示されました。

![入力欄に「/」を入力した状態。メニューにweekly-sales-summaryとCreate newが並び、スキルの説明と呼び出しのきっかけになる言葉がツールチップで表示されている。](/images/snowflake-cowork-features/16-skill-slash-menu.png)

スキル名に続けて「2025年7月7日の週」と送ると、手順どおりに前週比を集計して、要点3つと表とグラフを返しました。

![スキルの実行結果。メッセージにweekly-sales-summaryのチップが付き、回答に全体・カテゴリ・地域の要点3つが並ぶ。](/images/snowflake-cowork-features/16b-skill-run.png)

保存したスキルは、Capabilities > Skillsに並びます。開くと中身は `SKILL.md` というファイルで、対象週の決め方や集計のSQLが書かれていました。右上には、チャットでの編集、ダウンロード、削除のボタンがあります。

![Capabilities > Skillsのスキルの詳細。SKILL.mdに対象週の決め方と集計の手順が書かれ、右上に編集・ダウンロード・削除のボタンがある。](/images/snowflake-cowork-features/16c-skill-detail.png)

### 7. メモリ：好みを覚えてもらう

次に、「今後グラフは棒グラフを優先して。覚えておいて」と伝えました。

![メモリ保存の回答。グラフは棒グラフを優先して作ります、という返事の下に「Memory updated」と表示されている。](/images/snowflake-cowork-features/17-memory.png)

回答の下に「Memory updated」と表示されました。保存した内容は、ユーザーメニューのSettings > Memoriesに並びます。

![SettingsのMemories画面。Reference saved memoriesのトグルと、保存されたメモリ（グラフは棒グラフを優先する）が表示されている。](/images/snowflake-cowork-features/18-memories-settings.png)

保存されたメモリには、内容と「How to apply」として使い方が書かれていました。不要なものは、この画面から削除します。「Reference saved memories」をオフにすると、保存したメモリを使わずに回答します。

明示的に頼まなくても、会話から好みや訂正を学ぶ機能もあります。こちらはPublic Previewです。メモリと他の情報が食い違った場合は、管理者やエージェントの指示、セマンティックビューや現在のクエリ結果、現在のメッセージの順に優先されます。メモリの優先度は最も低い扱いです。

### 8. Automations：定期レポートを任せる

最後に、同じ会話で「この売上サマリーを毎週月曜9時にメールで送って」と頼みました。

![Automationの作成結果。週次売上サマリーのカードに、毎週月曜9時（Asia/Tokyo）のスケジュールと初回の配信日が表示されている。](/images/snowflake-cowork-features/19-automation-created.png)

会話の中でAutomationが作られ、初回の配信日も案内されました。回答の最後には「グラフは棒グラフで作ります」とあり、直前に保存したメモリが反映されています。

作ったAutomationは、左のナビのAutomationsに並びます。

![Automationsの画面。Activeのタブに作成した週次売上サマリーがあり、その下にMorning BriefやRevenue anomaly checkなどのテンプレートが並ぶ。](/images/snowflake-cowork-features/20-automations-tab.png)

この画面からも、入力欄やテンプレートを使って新しく作れます。テンプレートには、平日朝のブリーフィング、主要指標の確認、売上の異常の検知、在庫リスクの確認などがあります。一覧の2件目は検証とは関係のない既存のものなので、ぼかしています。

鉛筆のアイコンを押すと、設定の画面が開きます。

![Edit automationの画面。名前、指示、エージェント、頻度、タイムゾーン、通知、外部アプリでできる操作の項目が並ぶ。](/images/snowflake-cowork-features/21-automation-edit.png)

Instructionsには、会話の内容から指示文が自動で書かれていました。作ったスキルに従うことと、グラフは棒グラフにすることが含まれています。頻度は毎時・毎日・毎週・毎月から選べ、最短は1時間ごとです。

「Changes this automation can make」には、このAutomationが外部のアプリで何をできるかが表示されます。今回のものは、接続したアプリに対して参照だけで、送信・作成・編集・削除はできないと表示されています。

配信メールには、要点のまとめと、CoWorkで続きを質問できるリンクが入ります。実行の履歴は、Automationsの画面に60日分残ります。メールで受け取るには、確認済みのメールアドレスが必要です。

### 9. コネクタと、そのほかの利用場所

MCPコネクタを使うと、外部のサービスの情報を取り込んだり、操作したりできます。管理者がMCPサーバーを登録し、ユーザーはOAuthで自分のアカウントを接続します。Atlassian、GitHub、Glean、Linear、Salesforceは、少ない手順で設定します。Gmail、Google Drive、Googleカレンダーなどは、Snowflakeが用意するMCPサーバーで接続します。今回のエージェントにはコネクタを設定していません。

https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp-connectors

CoWorkは、ブラウザ以外からも使えます。

- Slackでは、DMやメンションで質問できます（Public Preview）。チャンネルをサービスユーザーに紐づける機能（Private Preview）では、そのサービスユーザーの権限で動きます。
- Microsoft TeamsとMicrosoft 365 Copilotからは、CoWorkと同じエージェントを使えます。
- モバイルアプリでは、チャット、ファイルや画像の添付、音声入力が使えます。

### 10. 今回は試さなかった機能

次の機能は、今回の環境では試していません。

- Profiles（Public Preview）は、質問を専門のエージェントに自動で振り分ける機能です。管理者が、どのエージェントに振り分けるかと、その指示を設定します。
- Dashboards（Public Preview）は、SnowsightでCoCoに頼んで作ったダッシュボードを、CoWorkで開いて質問できる機能です。
- Analytical search（Public Preview）は、大量の文書を検索で絞り込み、AI関数とSQLで件数や傾向を集計する機能です。
- Botsは、Snowflake Expedition 2026で発表された、バックグラウンドで作業を進めるエージェントです。2026年12月26日時点では、公開ドキュメントにまだ記載がありません。

## 後半：管理者向けの設定ポイント

### エージェントを用意してCoWorkに表示する

CoWorkで使うエージェントは、Cortex Agentsとして作ります。今回は次の定義で作りました。

```sql:検証用エージェント（抜粋）
CREATE AGENT DASH_DB_SI.RETAIL.COWORK_BLOG_DEMO
  PROFILE = '{"display_name": "リテール分析デモ"}'
  FROM SPECIFICATION
  $$
  models:
    orchestration: auto
  instructions:
    response: "日本語で簡潔に回答してください。推移や比較はグラフで示してください。"
  tools:
    - tool_spec: {type: "cortex_analyst_text_to_sql", name: "Sales_Analyst"}
    - tool_spec: {type: "cortex_search", name: "Support_Search"}
    - tool_spec: {type: "data_to_chart", name: "data_to_chart"}
    - tool_spec: {type: "code_execution", name: "code_execution"}
  tool_resources:
    Sales_Analyst:
      semantic_view: "DASH_DB_SI.RETAIL.DDD"
      execution_environment: {type: "warehouse", warehouse: "SI_DEMO_WH"}
    Support_Search:
      search_service: "DASH_DB_SI.RETAIL.SUPPORT_DATA"
      id_column: "ID"
      title_column: "TITLE"
    code_execution: {}
  $$;
```

アカウントにCoWorkオブジェクトがある場合は、そこに追加したエージェントだけがCoWorkに表示されます。追加していないエージェントは、直接リンクかSnowsightから開きます。

```sql
ALTER SNOWFLAKE INTELLIGENCE SNOWFLAKE_INTELLIGENCE_OBJECT_DEFAULT
  ADD AGENT DASH_DB_SI.RETAIL.COWORK_BLOG_DEMO;
```

デモ用のアカウントでは、エージェントの選択メニューに、ほかのデモのエージェントも並びます。画面を人に見せる予定があるなら、CoWorkオブジェクトに入れるエージェントを絞ってください。

### code executionを有効にする

ドキュメント生成と、スクリプトを実行するスキルには、エージェントのcode executionツールが必要です。Snowsightでは、Agent Studioでエージェントを開き、構成 > ツールで切り替えます。

![Agent Studioのエージェント設定のツール画面。ウェブ検索と分析検索はオフ、コード実行ツールはオンになっている。](/images/snowflake-cowork-features/22-agent-code-execution.png)

同じ画面で、Web検索と分析検索（Analytical search）も切り替えられます。Web検索は、先にアカウント単位で有効にしておく必要があります。

### セマンティックビューにリレーションシップを定義する

今回のセマンティックビューには5つのテーブルが入っていましたが、リレーションシップは1つも定義されていませんでした。そのためエージェントは、売上と商品マスタを別々に取得し、サンドボックスで結合していました。結果として、保存したグラフにはSQLが残りませんでした。

テーブル間の関係や指標の定義をセマンティックビューに書いておくと、集計がSQLで完結しやすくなります。保存したグラフを最新のデータで更新できるかにも関わるので、CoWorkを広げる前に整えておきたいポイントです。

### 権限とガバナンス

Cortex Analystが生成したSQLは、ユーザー本人の認証情報で実行されます。ロールによるアクセス制御、行アクセスポリシー、マスキングポリシーは、Automationsやスキルの実行でも適用されます。

ただし、次の点には注意が必要です。

- Cortex Searchは、検索サービスの所有者の権限で検索します。利用者のロールでは読めない行も、検索結果に含まれることがあります。
- 所有者権限のストアドプロシージャをカスタムツールにすると、所有者の権限で動きます。
- エージェントのクエリには、選んだロールに加えてセカンダリロールも使われます。既定の `DEFAULT_SECONDARY_ROLES = ('ALL')` では、ユーザーに付与されたすべてのロールが有効です。ポリシーは `CURRENT_ROLE()` ではなく `IS_ROLE_IN_SESSION()` で書くよう案内されています。

ユーザーには、エージェントと、エージェントが使うオブジェクトへの権限が必要です。

| 権限 | 対象 |
| --- | --- |
| USAGE | エージェントと、関連するオブジェクトがあるデータベース・スキーマ |
| USAGE | ツールに設定したウェアハウス |
| SELECT | セマンティックビューと、セマンティックビューが参照するテーブル |
| USAGE | Cortex Searchのサービス |
| USAGE | カスタムツールの関数やプロシージャ |

Cortexの機能を使うためのデータベースロール `SNOWFLAKE.CORTEX_USER` は、既定でPUBLICに付与されています。一部のユーザーに絞る場合は、PUBLICから取り消して、必要なロールに `SNOWFLAKE.CORTEX_AGENT_USER` を付与します。Cortex Analystを使うエージェントでは、`SNOWFLAKE.CORTEX_ANALYST_USER` も付与します。

CoWork以外の画面を使わせたくないユーザーは、利用できる画面をCoWorkに限定できます。

```sql
ALTER USER <user_name> SET ALLOWED_INTERFACES = (SNOWFLAKE_INTELLIGENCE);
```

### 機能ごとのオン・オフ

主な機能は、管理者が個別に止めるか、使えるロールを絞ります。

| 機能 | 既定の状態 | 制御の方法 |
| --- | --- | --- |
| Automations | PUBLICに `EXECUTE AGENT TASK` が付与済み | 権限を取り消す、または特定のロールにだけ付与する |
| アーティファクトの共有 | 種類ごとの `MANAGE ACCESS` 権限がPUBLICに付与済み | 権限で制御するほか、CoWorkの設定で共有自体をオフにできる |
| メモリ | 有効 | パラメーター `ENABLE_AGENT_MEMORY` をアカウントかユーザーで `FALSE` にする |
| Web検索 | 無効 | アカウントで有効にしたうえで、エージェントごとにオンにする |
| ダッシュボードのデータの利用 | 有効 | エージェントの `dashboard_data_access` を `false` にする |

たとえば、Automationsを特定のロールだけに許可するには、次のように実行します。

```sql
REVOKE EXECUTE AGENT TASK ON ACCOUNT FROM ROLE PUBLIC;
GRANT EXECUTE AGENT TASK ON ACCOUNT TO ROLE <role_name>;
```

アーティファクトの共有の権限がPUBLICに付いているのは、動作変更が有効になっているアカウントの場合です。今回のアカウントでは、5種類すべての `MANAGE ACCESS` がPUBLICに付与されていました。

ダッシュボードのデータの利用は、ダッシュボードについての質問に、エージェント自身のデータ範囲に加えてダッシュボードのテーブルを使えるようにする設定です。2026年10月26日から順次、既定で有効にすると案内されています。機密性の高いデータを扱うエージェントでは、オフにすることを検討してください。

### コストの管理

Automationsは、実行のたびに作成したユーザーのコンピュートを使い、通常のタスクとして課金されます。CoWork全体の支出は、CoWorkオブジェクトのリソース予算で監視できます。個人の利用量には、ユーザーごとのクォータで上限を設けます。

## 試してみて分かった注意点

### 回答の数値は確認する

チャートの回答文に、表の値と合わない倍率が書かれていました。グラフと表は正しくても、文章の要約で計算を誤ることがあります。資料として共有する前に、表やExploreのデータで数値を確かめてください。

### スキルは作ったあとに一覧で確かめる

1回目に会話でスキルを作ったときは、「作りました」という回答のあとも、`/` のメニューとスキルの一覧に出ませんでした。実行の手順を開くと、サンドボックスで `SKILL.md` を書き出すコマンドが動いていました。2回目は同じ依頼で「Loaded skill skill-development」と出て、スキルとして登録されました。スキルを前提にAutomationを組む場合は、先に新しいチャットでスキルを呼び出せるか確かめてください。

### 共有の前に中身を見直す

会話の共有とHTMLレポートの公開は、保存した時点の内容をそのまま見せます。受け取った人に元のデータへの権限がなくても、共有された内容は見えます。社外秘の数字や顧客名が含まれていないか、共有の前に確認してください。

## まとめ

CoWorkで、チャットのグラフからDeep Research、ドキュメント生成、スキル・メモリ・Automationsまでを試しました。質問から原因の調査、資料の作成、定期レポートの設定まで、会話を続けるだけで進められます。保存したメモリの内容がAutomationの指示文に入るなど、機能同士もつながっていました。

導入する側で効いてくるのは、セマンティックビューと権限の設計です。リレーションシップがないと、グラフにSQLが残らず、最新のデータで更新できません。Cortex Analystはユーザー本人の権限で動きますが、Cortex Searchは所有者の権限で検索します。

これから試す場合は、架空のデータと検証用のエージェントで一巡させてから、実データに広げてみてください。

## 参考資料

- [Overview of Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork)
- [Getting started with Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/getting-started)
- [Chart and Thread artifacts in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/artifacts)
- [Snowflake Artifacts](https://docs.snowflake.com/en/user-guide/snowflake-artifacts)
- [Document generation in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/document-generation)
- [User skills in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/user-skills)
- [Implicit user memory in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/user-memory)
- [Automations in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/automations)
- [About multi-agent orchestration in Snowflake CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/about-cowork-profiles)
- [User access and settings for agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork/deploy-agents)
- [Create and manage agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-manage)
- [Access control and authentication（Cortex Agents）](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-setup)
- [Query a Cortex Search Service](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/query-cortex-search-service)
- [Caller's-rights semantic views](https://docs.snowflake.com/en/user-guide/views-semantic/callers-rights)
- [MCP Connectors](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp-connectors)
- [Cortex Agents for Slack](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-slack-integration)
- [Cortex Agents for Microsoft Teams and Microsoft 365 Copilot](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-teams-integration)
- [Snowflake CoWork: Dashboard data access enabled by default for agents](https://docs.snowflake.com/en/release-notes/bcr-bundles/un-bundled/bcr-agent-dashboard-data-access)
- [Snowflake CoWork: From Governed Insight to Proactive Work（Snowflake Blog, 2026年11月3日）](https://www.snowflake.com/en/blog/snowflake-cowork-profiles-automations-dashboards/)
- [Snowflake CoCo and CoWork Power the Agentic Enterprise（プレスリリース, 2026年11月3日）](https://www.snowflake.com/en/news/press-releases/expedition-2026-coco-cowork/)
