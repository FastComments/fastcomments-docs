このページでは、管理者がツールを登録しデプロイメントを作成した後、Brightspace のコースに FastComments を追加する方法について説明します。ツールがまだ登録されていない場合は、まず D2L 登録ガイドをご覧ください。

<div class="screenshot white-bg">
    <div class="title">Brightspace のユニットトピックとして埋め込まれた FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="Brightspace のユニット内で動作する FastComments。スレッド形式のコメントと @メンションピッカーが表示されています" />
</div>

Brightspace には 2 つのコンテンツ作成エクスペリエンスがあります:**Classic Content** と **New Content Experience**(**Lessons** とも呼ばれます)。どちらでも FastComments を利用できますが、メニューの操作手順が異なります。以下の各セクションでは、手順が異なる場合は両方を説明します。

#### FastComments ツールを見つける

FastComments ツールは、コースのコンテンツエディター内の 2 つの場所に表示されます:

1. アクティビティピッカー。モジュール/ユニットの **Add Existing** ボタン(古いバージョンの Brightspace では **Add Existing Activities** と表示)からアクセスします。現在の Brightspace ビルドでは、FastComments はピッカーに直接表示されます。古いバージョンでは **External Learning Tools** サブメニューの下にネストされています。どちらの方法でも、FastComments はスタンドアロンのトピックとして追加されます。
2. HTML エディター内の **Insert Stuff** ダイアログ。**LTI Advantage** の下にあります。こちらは LTI ディープリンクフローを通じて、FastComments を HTML トピックにインラインで埋め込みます。

どちらのピッカーにも FastComments が表示されない場合、そのコースが属する組織単位(org unit)に対してデプロイメントが有効化されていません。Brightspace 管理者に依頼して、**Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments ツール > **View Deployments** を開き、デプロイメントを開いて、**Org Units** の下にコースの組織単位(または親の組織単位)を追加してください。

#### モジュールに FastComments をトピックとして追加する

Classic Content の場合:

1. コースを開き、ナビゲーションバーの **Content** をクリックします。
2. ディスカッションを配置するモジュールを選択します(または **Add a module** で新規作成します)。
3. **Add Existing** をクリックします(古いバージョンの Brightspace では **Add Existing Activities** > **External Learning Tools**)。
4. ピッカーで **FastComments** をクリックします。Brightspace がモジュール内にトピックを作成し、コンテンツビューに戻ります。
5. 新しいトピックをクリックします。インラインタイトルエディターを使って、`FastComments Discussion` のようなわかりやすい名前に変更します。

New Content Experience(Lessons)の場合:

1. コースを開き、**Content** をクリックします。
2. ディスカッションを配置するユニットとレッスンを開きます。
3. **Add** > **Existing Activity** をクリックし、**FastComments** を選択します(古いバージョンの Brightspace では **External Learning Tools** の下にネストされています)。
4. アクティビティがレッスンに追加されます。
5. アクティビティのタイトルをクリックして名前を変更します。

ユーザー(教員または学生)が最初にトピックを開いたとき、FastComments はそのリソースリンクのスレッドを初期化します。スレッドはリソースリンク ID に紐付けられているため、トピックの名前変更や移動を行っても、読み込まれるスレッドは変わりません。

#### HTML トピックに FastComments をインラインで埋め込む

コメントを別のトピックとしてではなく、同じトピックページ内の読み物、動画、その他のコンテンツの下に表示したい場合は、このフローを使用します。

1. モジュール/レッスン内で HTML トピックを開くか作成します。
2. **Edit HTML** をクリックして、Brightspace の HTML エディターを開きます。
3. コメントスレッドを表示したい位置にカーソルを置きます。
4. **Insert Stuff** ボタン(エディターツールバーのパズルピースアイコン)をクリックします。
5. Insert Stuff ダイアログで **LTI Advantage** までスクロールし、**FastComments** をクリックします。
6. FastComments がコメントスタイルを尋ねます。コメントスレッドの場合は **Comments** のままにするか、**Collab Chat**(または **Collab Chat + Comments**)を選択し、学生がインラインでハイライトやディスカッションを行える読み物を貼り付けます。**Add** をクリックします。詳細は [Commenting Styles](#lti-commenting-styles) を参照してください。
7. Brightspace が LTI 起動を表すプレースホルダーブロックと共に HTML エディターに戻ります。トピックの **Save and Close** をクリックします。

トピックが読み込まれると、Brightspace はプレースホルダーを iframe に置き換え、LTI 経由で FastComments を自動起動します。学生にはディスカッションスレッドがインラインで表示されます。

1 つの HTML トピックには、複数のディープリンクされた FastComments 埋め込みを配置できます。各ディープリンクが異なるリソースリンク ID を生成するため、各埋め込みはそれぞれ独自のスレッドを持ちます。

#### モジュールトピック vs インラインクイックリンク

**モジュールトピック** 方式を選ぶべきケース:

- そのディスカッションがモジュール内のそのステップの主なアクティビティである場合。
- トピックを Brightspace の目次、完了トラッキング、Class Progress に表示したい場合。

**インライン埋め込み** 方式を選ぶべきケース:

- コメントを同じページ上の他のコンテンツの下に配置したい場合。
- 目次に別の完了トラッキング対象項目を追加したくない場合。

#### 表示、下書き、リリース条件

新しく作成した FastComments トピックは、デフォルトで学生に表示されます。設定中は非表示にするには:

1. コンテンツエディターで、トピックのタイトル(Classic)またはアクティビティの三点メニュー(New Content Experience)をクリックします。
2. ステータスを **Draft**(Classic)に設定するか、**Visibility** をオフにします(New Content Experience)。

下書きのトピックは学生には表示されません。教員と TA には「Draft」バッジ付きで引き続き表示されます。

トピックを特定のグループまたはセクションに限定するには:

1. トピックを開きます。
2. トピックタイトルのメニュー > **Edit Properties In-place**(Classic)または **Edit** > **Restrictions**(New Content Experience)をクリックします。
3. **Release Conditions** の下で **Create** をクリックします。
4. **Group enrollment** または **Section enrollment** を選択し、グループ/セクションを選んで保存します。

リリース条件は FastComments 独自のロールマッピングと組み合わせて機能します。トピックが見えない学生には LTI 起動が行われません。

#### 学生が初回起動時に見るもの

学生がトピックをクリックする(または埋め込みを含む HTML トピックを読み込む)と:

1. Brightspace がバックグラウンドで LTI 1.3 起動を実行します。
2. FastComments が学生の名前、メールアドレス、アバター URL、LMS ロールを受け取り、自動的にサインインさせます。FastComments のログインプロンプトは表示されません。
3. そのリソースリンクのコメントスレッドが Brightspace の iframe 内に表示されます。

起動時のロールマッピング:

- Brightspace の `Administrator` は、そのスレッドの FastComments **admin**(完全なモデレーション、削除、BAN、設定へのアクセス)になります。
- Brightspace の `Instructor` は FastComments **moderator**(ピン留め、非表示、削除、BAN)になります。
- その他のすべてのロール(`Learner`、`TeachingAssistant` など)は、通常のコメント投稿者になります。

コメントは学生の Brightspace アカウントに紐付けられます。学生が Brightspace で名前やアバターを編集した場合、次回の LTI 起動時にその変更が同期されます。

#### 公開アクセスの制限(推奨)

デフォルトでは、FastComments のコメントデータは誰でも読み取り可能です。スレッドの URL や API エンドポイントを推測できれば、Brightspace の外部からでもそのコメントを閲覧できます。コースのディスカッションでは、閲覧を受講している学習者のみに制限することを強くお勧めします。

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">ウィジェットカスタマイズページ</a>を開き、**Require SSO To View Comments** を有効にしたルールを作成し、セキュリティレベルを **Secure SSO** に設定して、スレッドが署名付きの LTI 起動を通じてのみ読み込まれるようにしてください。

ルールを単一のドメインやページに限定する方法を含む詳細な手順については、[Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) を参照してください。

#### iframe の高さとリサイズ

FastComments は、スレッドのレンダリング時およびコンテンツ変更時(新規コメント、返信の展開など)に `org.imsglobal.lti.frameResize` postMessage を送信します。Brightspace はこのメッセージをリッスンし、iframe の高さを調整するため、スレッドがクリップされたり内部スクロールバーが表示されたりしません。

iframe が固定の短い高さのままの場合:

- コースが HTTPS 経由で読み込まれていることを確認してください。Brightspace の postMessage リスナーは混合コンテンツのフレームを拒否します。
- postMessage チャネルをブロックしているブラウザー拡張機能がないか確認してください。
- HTML トピック内のインライン埋め込みの場合、周囲の HTML が iframe を固定高さのコンテナーで囲んでいないことを確認してください。親要素から `style="height: ..."` のようなインラインスタイルを削除してください。

#### Brightspace 固有の注意点

**Add Existing ピッカーにツールが表示されない。** このコースの組織単位に対してデプロイメントが有効化されていません。管理者がデプロイメントの **Org Units** リストに組織単位(または親単位)を追加する必要があります。ツールの登録だけでは不十分で、デプロイメントがどのコースにツールを表示するかを決定します。

**起動時の `deployment_id` の不一致。** FastComments は、登録に対して最初に見た `deployment_id` を TOFU 方式で固定します。管理者が元のデプロイメントを削除して新しいものを作成した場合、新しいデプロイメントからの起動はデプロイメント不一致エラーで拒否されます。解決策は FastComments を再登録することです(新しい登録 URL を生成し(<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">こちらから取得できます</a>)、Dynamic Registration を再度実行します)。古い設定レコードは置き換えられます。

**ツールは起動するが「Invalid LTI launch」と表示される。** コースがデプロイメントの対象とは異なるテナント/組織構造にあるか、登録後にデプロイメントが無効化されています。**Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > **Enabled** トグルと、デプロイメントの組織単位リストを再確認してください。

**FastComments 内で名前とロールが表示されない。** Brightspace は LTI 起動に Names and Role Provisioning Services(NRPS)クレームを含めて送信します。コースが古い LTI 1.1 リンクからアップグレードされた場合、起動に `name` と `email` のクレームが含まれません。**Add Existing** 経由で FastComments トピックを再追加し(古いリンクを移行しないでください)、起動が LTI 1.3 を使用するようにしてください。

**埋め込みが自動 SSO ではなくログイン画面を表示する。** HTML トピックに、**Insert Stuff** > **LTI Advantage** 経由ではなく、FastComments を指す単純な `<iframe>` として挿入されています。単純な iframe は LTI 起動をスキップし、ユーザーを公開向けの FastComments ページに誘導します。iframe を削除し、Insert Stuff フロー経由で再挿入してください。