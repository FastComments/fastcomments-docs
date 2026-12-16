デフォルトでは、ウィジェットは最初のコメントの前に訪問者にメールアドレスの入力を求めます。ゲストブックの場合は、これをオフにして、訪問者が名前だけで署名できるようにできます。

1. [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) を開き、カスタマイズルールを作成します。
2. `URL ID` フィールドに `guestbook` を入力します。これにより、ルールは `urlId` が `guestbook` であるウィジェットにのみ適用されます。フィールドを空のままにすると、すべてのページにルールが適用されます。
3. `Anonymization` の下で `Allow Anonymous Comments` を有効にします。メールフィールドが任意入力になります。
4. メールフィールドを削除するには、さらに `Hide Email Inputs` を有効にします。
5. ルールを保存します。

これらの設定は FastComments アカウントに保存され、ページ上のコードの一部ではありません。

関連する設定については、[Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon)、[Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs)、[Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label) を参照してください。