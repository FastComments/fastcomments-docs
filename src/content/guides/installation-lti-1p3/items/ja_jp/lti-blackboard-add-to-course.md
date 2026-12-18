管理者がFastCommentsをLTI 1.3 Advantageツールとして登録し、機関ポリシーを承認すると、講師はBlackboardの標準的な配置ポイントを通じてコースに追加できるようになります。手順はUltraコースビューとOriginalコースビューで異なるため、両方について以下で説明します。

#### Ultraコースビュー

Ultraコースビューは、2026年時点でBlackboard Learn SaaSのデフォルトです。

1. コースを開き、**Course Content**ページに移動します。
2. コメントスレッドを配置したいアウトライン上の場所にホバーまたはタップし、紫色の**+**(コンテンツ追加)ボタンをクリックします。
3. **Content Market**を選択します。Content Marketパネルには、機関で承認済みのすべてのLTIツールとBuilding Blockの配置が一覧表示されます。
4. **FastComments**タイルを見つけてクリックします。Blackboardは、**+**メニューを開いた位置にコンテンツアイテムを作成します。
5. アイテムは、**Hide from students**を個人デフォルトとしてオフにしている講師の場合、デフォルトで「Visible to students」エントリとしてアウトラインに追加されます。デフォルトが**Hidden**の場合、アイテムは非表示のまま作成され、準備ができたらアイテム行の表示セレクターを切り替えます。
6. アイテムの名前を変更するには、アウトライン内のタイトルをクリックして新しいラベルを入力します。アウトラインに学生に表示されるタイトルはFastCommentsのスレッド識別子とは独立しているため、いつでも安全に名前を変更できます。

**Content Market**がオプションとして表示されない場合、機関がその配置を非表示にしています。同じ**+**メニューの**More tools**から、**LTI Tools**グループ配下で同じピッカーにアクセスすることもできます。

#### Originalコースビュー

OriginalコースビューはLearn SaaSで引き続きサポートされており、Q4 2024 CUリリースラインの自己ホスト型Learn 9.1サイトでは引き続き主要なエクスペリエンスです。

1. コースを開き、**Content Area**に入ります(例： コースメニューのデフォルトの**Information**または**Content**エリア)。
2. ページ右上のトグルで**Edit Mode**をオンにします。
3. アクションバーの**Build Content**をクリックします。
4. **Learning Tools**サブメニューの下にある**FastComments**をクリックします。Learning Toolsサブメニューは、管理者がツールを登録した後にLTI 1.3ツールの配置から生成されます。表示されない場合は、後述の注意点セクションを参照してください。
5. **Create FastComments**フォームで以下を設定します:
   - **Name**: コンテンツエリアに学生に表示されるラベル。
   - **Description**: 埋め込みスレッドの上に表示されるオプションのテキスト。
   - **Permit Users to View this Content**: 利用可否のYes/Noトグル。
   - **Track Number of Views**: Blackboardのアイテム別閲覧統計が必要な場合に有効化します。FastCommentsは独自のアナリティクスを独立して実行します。
   - **Date and Time Restrictions**: オプションの**Display After** / **Display Until**ウィンドウ。
6. 送信します。ツールがコンテンツエリアにクリック可能なアイテムとして表示されます。

#### アイテムやドキュメント内への埋め込み

どちらのコースビューでも、講師はContent EditorのLTI Advantageボタンを通じて、Item、Document、または任意のリッチテキストフィールドの本文内にFastCommentsをインラインで埋め込むことができます。

Ultraコースビュー:

1. **Document**を作成または編集します。
2. スレッドを表示したいドキュメント本文内の位置で**Add content**をクリックします。
3. エディターツールバーで**Insert content**メニューを開き、**Content Market**(LTI Advantage / Deep Linkingのエントリーポイント)をクリックします。
4. **FastComments**を選択します。FastCommentsがコメントスタイルを尋ねてくるので、**Comments**のままにするか、**Collab Chat**(または**Collab Chat + Comments**)を選択して読み物を貼り付けます。**Add**をクリックすると、Blackboardがカーソル位置のドキュメント本文に埋め込みブロックを挿入します。[コメントスタイル](#lti-commenting-styles)を参照してください。
5. ドキュメントを保存します。学生はスクロールで通過する際にインラインでレンダリングされたスレッドを見ることができます。

Originalコースビュー:

1. リッチテキスト本文を持つ任意のアイテムを編集します。
2. Content Editorツールバーで**Add Content**プラスアイコンをクリックし、**Content Market**(古いQ4 2024 CUでは**Add Content from External Tool**と表示)を選択します。
3. **FastComments**を選択し、コメントスタイルを選んで**Add**をクリックします。エディターはディープリンクされたリソースを参照するプレースホルダーブロックを挿入します。
4. アイテムを送信します。

各ディープリンク埋め込みはそれぞれ独自のFastCommentsスレッドを生成するため、2つのFastComments埋め込みブロックを持つItemには2つの独立したコメントストリームが存在します。

#### 表示設定、リリース条件、グループ制限

FastCommentsのコンテンツアイテムは、その上に重ねられるアクセス制御ルールに関しては、他のBlackboardコンテンツアイテムと同様に動作します。

- Ultra: 行の表示セレクターをクリックします(**Visible to students**、**Hidden from students**、**Conditional availability**)。Conditional availabilityは日時ウィンドウ、グレードブックアイテムに対するパフォーマンスルール、コースグループに対するメンバールールをサポートします。
- Original: アイテムのコンテキストメニューを開き、**Adaptive Release**または**Adaptive Release: Advanced**を選択して、日付、メンバーシップ、成績、レビューステータスでツールへのアクセスを制限します。アイテムの**Set Group Availability**を使用して、特定のコースグループに制限することもできます。

FastCommentsはBlackboardのゲートが決定した内容を尊重します。Blackboardが学生からアイテムを隠している場合、その学生に対してはLTI起動が行われず、モデレータービューにも表示されません。

#### グレードブックの動作

FastCommentsはLTI Advantage Assignment and Grade Servicesを通じて成績を報告しません。FastCommentsコンテンツアイテム用の成績列は自動作成されません。

Blackboardテナントが、成績メタデータに関係なくすべての新しいコンテンツアイテムに対してグレードブック列を自動作成するように設定されている場合、空の列が表示されます。これを非表示にするには:

- Ultra: **Gradebook**を開き、列ヘッダーをクリックして**Edit**を選択し、**Show to students**と**Include in calculations**をオフにします。または、機関が未評価アイテムの列削除を許可している場合は**Delete**を使用します。
- Original: **Grade Center**を開き、列のシェブロンをクリックして**Hide from Users (on/off)**を選択し、必要に応じて**Column Organization**の下の**Hide from Instructor View**を選択します。

#### 学生に表示される内容

学生がFastCommentsアイテムを開くか、埋め込みブロックまでスクロールすると:

1. BlackboardがFastCommentsへのLTI 1.3メッセージを起動します。学生はログインフォームを見ることなく、BlackboardのID(名前、メール、アバター、ロール)を使用したSSOでサインインします。
2. コメントスレッドがiframe内にレンダリングされます。スレッド化、返信、メンション、リアクションはすべて、FastCommentsで設定されたコメントウィジェットの設定に基づいて利用可能です。
3. コメントはBlackboardアカウントに紐付けられます。学生が後でBlackboardで名前や写真を編集した場合、次回の起動時にFastCommentsプロフィールが更新されます。

BlackboardからFastCommentsへのロールマッピング:

- **System Administrator**と**Course Builder**はFastCommentsの**admin**にマッピングされます。
- **Instructor**と**Teaching Assistant**はFastCommentsの**moderator**にマッピングされます。
- **Student**、**Guest**、**Observer**はFastCommentsの**commenter**にマッピングされます。

モデレーターは、スレッド内のすべてのコメントにインラインでモデレーションコントロール(ピン、非表示、BAN、削除)を表示できます。

#### 公開アクセスのロックダウン(推奨)

デフォルトでは、FastCommentsのコメントデータは誰でも読み取り可能です。スレッドのURLやAPIエンドポイントを推測できる人は、Blackboardの外部からでもコメントを閲覧できます。コースディスカッションでは、閲覧を履修学生のみに制限することを強くお勧めします。

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">ウィジェットカスタマイズページ</a>を開き、**Require SSO To View Comments**を有効にしたルールを作成し、セキュリティレベルを**Secure SSO**に設定して、スレッドが署名付きLTI起動を通じてのみ読み込まれるようにします。

ルールを単一のドメインやページにスコープする方法を含む完全な手順については、[シングルサインオンによるコメントスレッドの保護](/guide-customizations-and-configuration.html#sso-require-to-view-comments)を参照してください。

#### スレッドのスコープ

FastCommentsは各スレッドを**(Blackboardホスト、コースID、リソースリンクID)**でスコープします。同じコース内の2つのFastCommentsアイテムは2つのスレッドを生成します。同じアイテムを2つのコースシェルにコピーした場合(例： コースコピーを通じて)、Blackboardがコピー中に新しいリソースリンクIDを発行するため、2つのスレッドが生成されます。コースコピー間で共有スレッドを維持するには、コピーを起動する前に、FastCommentsで明示的なスレッドURNを設定したDeep Linkingを使用してください。

#### Blackboard固有の注意点

**Build Contentメニュー(Original)またはContent Market(Ultra)にFastCommentsタイルが表示されない。** 管理者はツールを承認しましたが、機関ポリシーが該当する配置をブロックしたままになっています。**Administrator Panel** > **Integrations** > **LTI Tool Providers**に移動し、FastCommentsエントリを編集して、**Course Content Tool**(Original)と**Course Content Tool - allow students** / **Deep Linking content tool**(Ultra)の両方の配置が有効になっていることを確認します。保存してコースページを更新してください。

**起動時に「Tool not configured for this context」または「Tool is not deployed」エラーが発生する。** 動的登録中に登録されたデプロイスコープが、コースが属する機関コンテキストと一致していません。Blackboardのツールプロバイダーエントリで、**Deployment ID**がFastCommentsのLTI 1.3 Configurationページにこのテナントについて表示されているものと一致することを確認します。一致しない場合は、配置を削除し、新しい登録URL(<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">こちらから取得</a>)から動的登録を再実行してください。

**iframeの高さが固定に見える、またはコンテンツが切り捨てられる。** 一部のBlackboardテナントは、デフォルトのLTI iframeリサイズpostMessageをブロックする厳格なContent Security Policyで出荷されています。FastCommentsは互換性を最大化するため、Canvasスタイルの`lti.frameResize`メッセージとIMS仕様形式の`org.imsglobal.lti.frameResize`メッセージの両方を送出しますが、テナントレベルのCSPオーバーライドが親側のリスナーをブロックしています。管理者に、`*.fastcomments.com`がLTIツールの許可リストに含まれていること、およびカスタムCSPヘッダーがpostMessageイベントを除去していないことを確認してもらってください。その後、追加設定なしでリサイズが機能します。

**コースコピーでスレッドが複製される。** BlackboardのコースコピーはLTI配置に対して新しいリソースリンクIDを発行するため、コピーされたコースは空のスレッドから始まります。これは予期された動作です。コピーされたコースに元のスレッドを引き継がせる必要がある場合は、コピー前に明示的なスレッドURNを設定したDeep Linkingをセットアップするか、FastCommentsサポートに連絡してスレッドIDを一括で再マッピングしてもらってください。

**学生が起動時に一般的なBlackboardエラーを見る。** 原因は`email`クレームの欠落または古いことです。FastCommentsの機関ポリシーで、**User Fields to Send**の下の**Role**、**Name**、**Email Address**が有効になっていることを確認します。保存した後、新しいブラウザーセッションで再度起動してください。