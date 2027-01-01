WordPressの管理画面で `Plugins > Add Plugin` に移動し、`FastComments` を検索して、`Install Now` をクリックし、その後 `Activate` をクリックします。管理メニューの `FastComments` をクリックし、セットアップを完了します。これにより、サイトがFastCommentsアカウントに接続され、サイトの既存のWordPressコメントをアップロードできます。セットアップ、モデレーション、通知、SSOについては、[WordPressガイド](/guide-installation-wordpress.html)で説明されています。

セットアップが完了すると、プラグインはWordPressコメントテンプレートの出力をFastCommentsウィジェットに置き換えます。これは、テーマの投稿テンプレートやElementorのPost Commentsウィジェットを含む、コメントテンプレートを出力するすべての場所に適用されます。ElementorにFastCommentsのコードは追加されません。

各投稿には、WordPressの投稿IDで識別される独自のコメントスレッドがあります。テーマのテンプレートとElementorテンプレートの切り替えや、投稿のURLの変更を行っても、スレッドは変わりません。