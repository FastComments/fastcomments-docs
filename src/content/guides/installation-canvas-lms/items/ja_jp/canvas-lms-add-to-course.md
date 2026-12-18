#### コース内でのコメントの表示方法

LTI連携が有効化され、External Appがインストールされると、設定したプレースメントに基づいてFastCommentsが自動的に動作します:

#### 課題ビュー(Assignment View)

**Assignment View** プレースメントが有効になっている場合、コース内のすべての課題の下にコメントが自動的に表示されます。学生と教員が課題を表示すると、スレッド形式のコメントセクションが表示されます。課題ごとに追加の設定は必要ありません。

各課題には、それぞれ独立したコメントスレッドが割り当てられます。

#### リッチコンテンツエディターボタン(Rich Content Editor Button)

**Editor Button** プレースメントが有効になっている場合、教員はリッチコンテンツエディターを使用する任意のコンテンツにFastCommentsを追加できます:

1. **ページ(Page)**、**クイズ(Quiz)**、または**お知らせ(Announcement)**を編集します。
2. リッチコンテンツエディターのツールバーで、**FastComments** ボタンをクリックします。
3. コメントスタイルを選択します:**Comments**、**Collab Chat**、または **Collab Chat + Comments**。Collab Chatスタイルの場合は、リーディングにタイトルを付け、そのテキストを貼り付けてください。[コメントスタイル](#canvas-lms-commenting-styles)を参照してください。
4. **追加(Add)** をクリックします。FastCommentsがコンテンツに埋め込まれます。
5. ページを保存します。

学生がページを表示すると、そのページ固有のスレッドを持つ埋め込みFastCommentsが読み込まれます。

#### モジュール(Modules)

教員は、FastCommentsをモジュールアイテムとして追加することもできます。これはCollab Chatのリーディングを課す一般的な方法です:

1. コースの **モジュール(Modules)** ページを開きます。
2. モジュールの **+** をクリックしてアイテムを追加し、**External Tool** を選択します。
3. リストから **FastComments** をクリックします。
4. コメントスタイルを選択し、Collab Chatの場合はリーディングにタイトルを付け、そのテキストを貼り付けます。**追加(Add)** をクリックします。
5. **アイテムを追加(Add Item)** をクリックします。学生に表示する準備ができたらアイテムを公開してください。

Canvasには、リーディングのタイトルからモジュールアイテムのページタイトルが表示されます。学生はアイテムを開くとリーディングが表示され、それにCollab Chatが添付されています。

**FastCommentsがExternal Toolの下に表示されない場合** モジュールアイテムのプレースメントは2026年12月に追加されました。CanvasはDeveloper Keyが保存される際にツールのプレースメントを読み込むため、それ以前に作成されたキーではAssignment ViewとEditor Buttonのプレースメントのみが利用可能です。Canvasの管理者は、**Admin > Developer Keys** を開き、FastCommentsのキーを編集して再度保存することで、CanvasがConfiguration URLから設定を再読み込みし、このプレースメントを追加できます。それ以前にDynamic Registration経由でFastCommentsをインストールした場合は、<a href="https://fastcomments.com/auth/my-account/help" target="_blank">お問い合わせください</a>。プレースメントの追加をお手伝いします。それまでの間、Editor Buttonですべてのコメントスタイルを利用できます。

#### 自動SSO

すべてのプレースメントにおいて、学生はCanvasアカウント経由で自動的にサインインされます。名前、メールアドレス、アバターはLTI起動を通じて同期されるため、別途ログインする必要はありません。

#### 公開アクセスの制限(推奨)

デフォルトでは、FastCommentsのコメントデータは誰でも読み取り可能です。スレッドのURLやAPIエンドポイントを推測できる人であれば、Canvasの外部からでもそのコメントを閲覧できてしまいます。コースのディスカッションでは、閲覧を受講登録済みの学生のみに制限することを強くお勧めします。

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">ウィジェットカスタマイズページ</a>を開き、**Require SSO To View Comments** を有効にしたルールを作成し、セキュリティレベルを **Secure SSO** に設定してください。これにより、スレッドは署名付きのLTI起動を通じてのみ読み込めるようになります。

ルールを単一のドメインやページに限定する方法を含む詳細な手順については、[シングルサインオンによるコメントスレッドの保護](/guide-customizations-and-configuration.html#sso-require-to-view-comments)を参照してください。