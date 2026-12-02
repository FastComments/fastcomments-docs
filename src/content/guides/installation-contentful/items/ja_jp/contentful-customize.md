ウィジェットのスタイリングおよび設定オプションについては、[カスタマイズドキュメント](/guide-customizations-and-configuration.html)をご覧ください。

Next.js ライブラリでは、設定オプションは `FastComments` コンポーネントの props として渡されます。VanillaJS スクリプトでは、`window.FastCommentsUI` に渡されるオブジェクトに追加されます。多くのオプションは、FastComments アカウントのウィジェットカスタマイズページでコードを書かずに変更することもできます。

サイトにサインインしているユーザーをコメントの投稿者として表示するには、[FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure) を使用してください。SSO 検証ハッシュは FastComments API シークレットを使用して計算された HMAC-SHA256 ハッシュであるため、Next.js のサーバーコンポーネントなどのサーバーサイドコードで生成し、ウィジェットに渡す必要があります。ブラウザの JavaScript で計算したり、API シークレットをクライアントサイドのコードに含めたりしないでください。