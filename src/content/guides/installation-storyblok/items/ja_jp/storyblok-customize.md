ウィジェットのスタイリングおよび設定オプションについては、[カスタマイズドキュメント](/guide-customizations-and-configuration.html)を参照してください。

Next.js ライブラリでは、設定オプションは `FastComments` コンポーネントの props として渡されます。VanillaJS スクリプトの場合は、`window.FastCommentsUI` に渡されるオブジェクトに追加します。多くのオプションは、FastComments アカウントのウィジェットカスタマイズページでコードを書かずに変更することもできます。

オプションは FastComments ブロックから渡すこともできます。例えば、Block Library の `fastcomments` ブロックに追加した Boolean フィールドは、`FastCommentsBlock` の `block` prop で利用可能になり、ウィジェットに渡すことができます。例えば、技術名が `readonly` のフィールドであれば `readonly={block.readonly}` のように渡します。詳細は [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly) を参照してください。

サイトにサインインしているユーザーをコメントの投稿者として表示するには、[FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure) を使用してください。SSO 検証ハッシュは FastComments API シークレットを使用して計算された HMAC-SHA256 ハッシュであるため、Next.js のサーバーコンポーネントなどのサーバーサイドコードで生成し、ウィジェットに渡す必要があります。ブラウザの JavaScript で計算したり、API シークレットをクライアントサイドのコードに含めたりしないでください。