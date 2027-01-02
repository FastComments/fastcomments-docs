コメントウィジェットは、スクリプトがアカウントで許可された場所から提供されている場合にのみ拡張機能を読み込みます。それ以外の場合、拡張機能はスキップされ、ウィジェットの残りの部分は通常通り読み込まれます。

拡張機能は、その `path` が以下のいずれかである場合に読み込まれます:

- アカウント用に設定されたドメイン上(<a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a> ページ)。
- 許可されたスクリプトに追加したスクリプト。
- 許可されたドメインに追加したドメイン、またはそのサブドメイン上。
- 開発用の `localhost` 上。

#### スクリプトとドメインの許可

拡張機能を自分のサイト以外の場所(例: CDN)でホストしている場合は、<a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> ページでその場所を追加してください。このページはダッシュボードのメニューにはありません。ダッシュボード上部の検索ボックスに `extension` と入力することでも見つけられます。このページを開くにはアカウント管理者である必要があります。

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='許可されたスクリプトのリストと許可されたドメインのリストが表示された Extension Sources ページ。それぞれに追加用のフィールドがあります'; title='Extension Sources' app-screenshot-end]

2つのリストがあります:

- **Allowed Scripts** は、`https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js` のような完全な `https` アドレスでスクリプトを1つ許可します。クエリ文字列は無視されるため、キャッシュを回避するために `path` に `?v=2` のようなものを付けても構いません。
- **Allowed Domains** は、`static.example.com` のようなドメインとそのサブドメイン上のすべてのスクリプトを許可します。

各リストには最大100件まで登録できます。これらはドメインとして課金されず、My Domains で設定されていない限り、コメントウィジェットをそれらのドメイン上で使用することはできません。

変更が反映されるまで最大1分かかる場合があります。

#### 公開 CDN

拡張機能はコメントウィジェット内のすべてを読み取り・変更できるため、信頼できる場所のみを許可してください。

`cdn.jsdelivr.net`、`unpkg.com`、`raw.githubusercontent.com` などの公開 CDN やファイルホストは、誰でもスクリプトを公開できるため、ドメインとして追加できません。代わりに、スクリプトのアドレスを Allowed Scripts に追加し、CDN が対応している場合はバージョンを含めてください。

#### API の使用

両方のリストは `Tenant` オブジェクトの一部として、`allowedExtensionScripts` と `allowedExtensionDomains` として存在します。テナントの<a href="/guide-api.html#tenant-post">作成</a>時や<a href="/guide-api.html#tenant-patch">更新</a>時に設定できます。

#### 拡張機能が読み込まれない場合

以下を確認してください:

- `path` が `https://` で始まっていること。
- `path` 内のドメインがアカウント用に設定されているか、スクリプトまたはそのドメインが Extension Sources ページに登録されていること。
- ウィジェット設定内の `tenantId` が、追加したアカウントと一致していること。
- Allowed Scripts に登録したアドレスが、使用しているものと同じパス(大文字・小文字を含む)であること。