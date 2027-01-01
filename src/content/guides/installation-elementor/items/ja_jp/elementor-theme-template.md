このセクションは、ElementorのSingle Postテンプレートに割り当てられていない投稿に適用されます。投稿の内容は、WordPressエディターで記述するか、Elementorで構築できます。

テーマのテンプレートは、投稿内容の後にコメントセクションを出力し、FastCommentsプラグインがそのコメントセクションを置き換えます。Elementor側での変更は不要です。ElementorのHello Elementorテーマは、投稿やページの内容の下にコメントテンプレートを出力します。

#### ページレイアウト

`Page Layout` 設定は、テーマのテンプレートを使用するかどうかを決定します。確認するには、Elementorエディターで投稿を開き、上部バーのページ設定アイコンをクリックします。

- `Theme` はテーマで定義されたレイアウトを使用します。テーマにコメントセクションがある場合は、それも含まれます。
- `Default` はElementorのサイト設定で選択されたレイアウトを使用します。
- `Elementor Canvas` と `Elementor Full Width` は、Elementorで構築した内容のみを出力し、サイトのヘッダーとフッターの有無を選択できます。これらはコメントセクションを出力しません。

`Elementor Canvas` または `Elementor Full Width` を使用している投稿やページでコメントが表示されない場合は、`Theme` を選択するか、[HTMLウィジェット](#elementor-html-widget)でコメントを追加してください。