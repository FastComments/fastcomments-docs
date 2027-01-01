ElementorのHTMLウィジェットはHTML、CSS、JavaScriptを受け付け、無料のElementorプラグインに含まれています([HTMLウィジェット](https://elementor.com/help/html-widget/))。これを使用すると、FastCommentsプラグインを使わずに、ランディングページなどの個別のページにコメントを追加できます。

デフォルトでは、管理者のみがHTMLウィジェットを使用できます。これはElementorのロールマネージャーで変更できます。

1. Elementorエディターでページを開きます。
2. ウィジェットパネルから `HTML` ウィジェットを、コメントを表示したい位置にドラッグします。
3. 以下のコードを `HTML Code` フィールドに貼り付けます:

[code-example-start config = {}; title = 'FastComments Elementor コード'; code-example-end]

ページを公開します。すでに公開済みの場合は更新します。

FastCommentsにログインしている場合、上記のスニペットにはあなたのテナントIDが含まれています。スニペット内のテナントIDが `demo` になっている場合は、ログインしてこのページを再読み込みするか、`demo` を[あなたのテナントID](https://fastcomments.com/auth/my-account/get-acct-code)に置き換えてください。

#### コメントスレッド

スニペットはページURLによってコメントスレッドを識別するため、同じコードを複数のページに貼り付けても、各ページがそれぞれ独自のスレッドを持ちます。URLが変わってもスレッドを維持するには、設定で[URL ID](/guide-customizations-and-configuration.html#url-id)を指定し、ページごとに異なる値を設定してください。

#### ページごとに1つの方法のみ使用する

HTMLウィジェットはWordPressのコメントセクションを削除しません。ページにWordPressのコメントセクションも表示される場合は、ページ設定で `Allow Comments` をオフにしてください。

FastCommentsプラグインを通じてコメントを表示している投稿にスニペットを追加しないでください。プラグインはWordPressの投稿IDでスレッドを識別し、スニペットはページURLで識別するため、2つは異なるスレッドを表示することになります。プラグインの定期同期では、スニペットを通じて投稿されたコメントはWordPressデータベースにコピーされません。