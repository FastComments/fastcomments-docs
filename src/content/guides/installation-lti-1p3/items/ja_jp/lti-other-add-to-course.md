FastCommentsがプラットフォームに登録された後、講師はプラットフォームの標準的な外部ツールフローを使用してコースコンテンツに追加します。このページでは、Sakai 23.x と Schoology Enterprise を扱います。

#### 公開アクセスの制限(推奨)

デフォルトでは、FastCommentsのコメントデータはどちらのプラットフォームでも公開読み取り可能です。スレッドのURLやAPIエンドポイントを推測できれば、SakaiやSchoologyの外部からでもコメントを閲覧できます。コースのディスカッションでは、閲覧を受講登録済みの学生のみに制限することを強くお勧めします。

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">ウィジェットカスタマイズページ</a>を開き、**Require SSO To View Comments** を有効にしたルールを作成し、セキュリティレベルを **Secure SSO** に設定してください。これにより、スレッドは署名付きLTI起動を通じてのみ読み込めるようになります。

ルールを単一のドメインやページに限定する方法を含む詳細な手順については、[シングルサインオンによるコメントスレッドの保護](/guide-customizations-and-configuration.html#sso-require-to-view-comments) を参照してください。

#### Sakai

**1. サイトにFastCommentsを追加する**

サイト管理者はサイトごとにツールを有効化します:

1. サイトを開き、左側ナビゲーションの **Site Info** をクリックします。
2. **Manage Tools** をクリックします。
3. **External Tools** リストまでスクロールし、**FastComments** をオンにします。
4. **Continue** をクリックし、ツールリストを確認して **Finish** をクリックします。

FastCommentsがサイトの左側ナビゲーション項目として表示されるようになります。

**2. 左側ナビゲーション項目の並べ替え**

**Site Info** > **Tool Order** に移動します。**FastComments** を希望の位置にドラッグし、**Save** をクリックします。この画面から、ナビゲーションラベルの名前変更や学生からの非表示設定も行えます。

**3. Lessonsページへのインライン埋め込み**

FastCommentsをスタンドアロンの左側ナビゲーションツールとしてではなく、Lessonsページ内に直接配置するには:

1. サイト内で **Lessons** ツールを開きます。
2. **Add Content** > **Add External Tool** をクリックします。
3. リストから **FastComments** を選択します。
4. 登録時にFastCommentsがDeep Linkingを通知していた場合、SakaiはFastCommentsのコメントスタイルピッカーを開きます:**Comments** をそのまま使うか、**Collab Chat**(または **Collab Chat + Comments**)を選択して読み物を貼り付け、**Add** をクリックします。Deep Linkingが通知されていなかった場合、Sakaiはコメント付きのデフォルト起動リンクを挿入します。
5. Lessonsアイテムを保存します。

埋め込まれた各インスタンスは、そのリソースリンクにスコープされた独自のスレッドを持ちます。

**4. 学生アクセスのための権限調整**

Sakaiは外部ツールの起動をRealmsを通じて制御しています。学生がFastCommentsを起動できるか確認するには:

1. Sakai管理者としてサインインし、**Administration Workspace** > **Realms** を開きます。
2. 該当するrealmを開きます(例:`!site.template.course` または特定のサイトのrealm)。
3. `access` ロールで `lti.launch` が有効になっていること、および **external.tools** グループのロール権限が付与されていることを確認します。
4. realmを保存します。

サイトレベルでの上書きについては、サイト管理者が **Site Info** > **Tool Order** からロールごとのツール表示を調整し、ロールごとにFastCommentsを表示または非表示にできます。

**5. 学生に表示される内容**

学生はFastCommentsの左側ナビゲーション項目をクリックする(または埋め込まれたLessonsブロックまでスクロールする)と、スレッド形式のコメントビューに直接移動します。SSOは自動です:SakaiがLTI起動時にユーザーの識別情報を送信し、FastCommentsはそのユーザーをSakaiアカウントでサインインさせます。

ロールマッピング:

- Sakai `Instructor` -> FastCommentsモデレーター
- Sakai `Admin`(Administration Workspaceの管理者)-> FastComments管理者
- Sakai `Student` / `access` -> FastCommentsコメント投稿者

**6. Sakaiの注意点**

- **Manage Toolsにツールが表示されない。** External ToolsリストにFastCommentsが表示されない場合、Sakai管理者はツールレジストリ(**Administration Workspace** > **External Tools** > **FastComments**)を開き、**Stealthed** を `false` に設定する必要があります。StealthedツールはサイトごとのManage Toolsピッカーから隠されます。
- **セッション共有ブラウザでの起動エラー。** SakaiのポータルCSRFトークンはブラウザセッションに紐付けられています。学生が異なるタブで2つのSakaiサイトにサインインしている、または古いセッションを持っている場合、起動は403を返します。対処法:他のSakaiタブを閉じ、サインアウトし、再サインインしてから再起動してください。クラスタ全体で発生する場合、管理者は `sakai.csrf.token.cache.ttl` を引き上げることもできます。
- **フレーム埋め込み。** `sakai.properties` の `lti.frameheight` が十分に大きい(600以上)ことを確認し、Lessonsページ内でコメントスレッドがクリップされないようにしてください。

#### Schoology

Schoology Enterpriseには2つのインストールシナリオがあります。コースにツールを追加する前に、どちらが該当するかを確認してください。

**1. 2つのインストールシナリオ**

- **(a) Enterpriseレベルのインストール。** Schoologyのシステム管理者が組織レベルでFastCommentsをインストールし、すべてのコースまたは特定のコーステンプレートに割り当てています。講師はインストールを省略し、「Add Materials」に直接進みます。
- **(b) 講師による自己インストール。** 講師が **Course Options** > **External Tools** > **Install LTI Apps** から単一のコースにツールをインストールします。自己インストールには、システム管理者が先に組織レベルでFastCommentsアプリを承認している必要があります。

**2. コース教材としてFastCommentsを追加する**

コース内で:

1. コースを開き、**Materials** に移動します。
2. **Add Materials** > **Add File/Link/External Tool** をクリックします。
3. **External Tool** を選択します。
4. 登録済みツールリストから **FastComments** を選択します。
5. **Name**(教材リストで学生に表示される名前)と任意の **Description** を設定します。
6. **Enable Grading**(成績連携)は **OFF** のままにしてください。FastCommentsはSchoologyに成績を返さないため、成績連携を有効にすると空の成績表の列が作成されます。
7. **Submit** をクリックします。

教材がコースの教材リストに表示され、クリックするとFastCommentsスレッドが開きます。

**3. リッチテキストエディタ経由でのインライン埋め込み**

システム管理者が登録時にFastCommentsのDeep Linking配置を有効にしていた場合、講師は任意のリッチテキストフィールド(課題の説明、ページ本文、ディスカッションプロンプトなど)内にコメントスレッドを埋め込めます:

1. 対象ページでリッチテキストエディタを開きます。
2. ツールバーの **External Tool**(パズルピース)アイコンをクリックします。
3. **FastComments** を選択します。
4. FastCommentsのコメントスタイルピッカーで、**Comments** をそのまま使うかCollab Chatスタイルを選択して読み物を貼り付け、**Add** をクリックします。[コメントスタイル](#lti-commenting-styles) を参照してください。
5. ページを保存します。

リッチテキストエディタにExternal Toolボタンが表示されない場合、このテナントではこのツールのDeep Linkingが無効です。下記の注意点を参照してください。

**4. 表示設定とセクション割り当て**

SchoologyはCourse Optionsを通じてセクションごとにツールの利用可否を制御します:

1. コースから **Course Options** > **External Tools** をクリックします。
2. インストール済みの各LTIアプリについて、コース内のすべてのセクションで利用可能にするか、特定のセクションのみにするかを制御できます。
3. FastCommentsを特定のセクションに制限するには、ツールを表示させたくないセクションのチェックを外します。
4. セクションレベルのアクセスは、FastCommentsの **Add Materials** > **External Tool** エントリをどのセクションに表示するかも制御します。

**5. 学生に表示される内容**

学生はFastCommentsの教材をクリックする(またはインライン埋め込みまでスクロールする)と、スレッド形式のディスカッションに移動します。SSOはSchoologyのLTI起動を通じて自動的に行われ、Schoologyアカウントでサインインします。

ロールマッピング:

- Schoology `Administrator` -> FastComments管理者
- Schoology `Instructor` -> FastCommentsモデレーター
- Schoology `Student` -> FastCommentsコメント投稿者

**6. Schoologyの注意点**

- **Enterprise限定。** 個人および無料のSchoologyアカウントではLTI 1.3ツールをインストールできません。テナントが無料プランの場合、Course Optionsに **External Tools** オプションが表示されません。FastCommentsを使用するにはSchoology Enterpriseにアップグレードしてください。
- **テナントのデフォルトでDeep Linkingが無効。** 一部のSchoologyテナントでは、組織レベルでDeep Linking配置が制限されています。その場合、講師には **Add Materials** > **External Tool** フローのみが表示され、リッチテキストエディタにExternal Toolボタンは表示されません。インライン埋め込みを有効にするには、システム管理者が **System Settings** > **Integration** > **LTI 1.3** > **FastComments** に移動し、**Content Item / Deep Linking** 配置を有効にして保存します。
- **セクション割り当ての上書き。** FastCommentsがEnterpriseレベルで割り当てられているのに **Add Materials** に表示されない場合、そのコースのセクションが組織レベルの割り当てから除外されています。システム管理者にFastCommentsアプリの割り当てにそのセクションを追加するよう依頼してください。
- **教材名とスレッドの同一性。** Schoologyで教材の名前を変更しても、コメントスレッドは移動しません。スレッドはLTIリソースリンクIDでキー付けされているため、名前を変更しても同じスレッドが維持されます。教材を削除して再作成すると、新しい空のスレッドが作成されます。