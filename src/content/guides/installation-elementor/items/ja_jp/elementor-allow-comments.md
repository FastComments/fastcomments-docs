WordPressは、各投稿やページについてコメントが許可されているかどうかを保存しています。Elementorのドキュメントでは、Post Commentsウィジェットはコメントが許可されている場合にのみ機能すると記載されています([Post Comments widget](https://elementor.com/help/post-comments-widget/))。また、コメントが許可されておらず、投稿にコメントがない場合、一部のテーマではコメントセクションが省略されます。

コメントは以下の場所で許可できます:

- Elementorで単一の投稿またはページ: ページ設定を開き、`Allow Comments`をオンにします。
- WordPressで単一の投稿またはページ: `Posts`または`Pages`画面で、`Quick Edit`をクリックし、`Allow Comments`にチェックを入れて、`Update`をクリックします。
- 複数の投稿またはページ: `Posts`または`Pages`画面で対象の項目を選択し、一括操作のドロップダウンから`Edit`を選択して、`Apply`をクリックします。`Comments`を`Allow`に設定し、`Update`をクリックします。
- 新規投稿: `Settings > Discussion`に移動し、新規投稿へのコメント投稿を許可するオプションにチェックを入れます。既存の投稿はそれぞれ独自の設定を保持します。

投稿でコメントが無効になっていても、そのテンプレートがコメントセクションを出力し続けている場合、FastCommentsウィジェットは既存のコメントを読み取り専用として表示します。