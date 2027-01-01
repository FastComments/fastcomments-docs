レコードを表示するページでは、コンポーネントをインポートし、レコードの値を渡す必要があります。この例では、ページがブログ記事を `post` という変数に読み込んでいます:

[inline-code-attrs-start title = 'ブログ記事ページへのコメント'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

変数名、フィールド名、パスはプロジェクトによって異なります。プロジェクトで `@` インポートエイリアスが定義されていない場合は、コンポーネントへの相対パスを使用してください。

#### 値

- `urlId` はコメントスレッドを識別します。レコードのデータベース ID など、変更されない値を使用してください。代わりにスラッグを使用すると、スラッグを変更した際に新しいスレッドが開始されます。詳細は [urlId](/guide-customizations-and-configuration.html#url-id) を参照してください。
- `url` は通知メールやモデレーションリンクで使用されます。公開されたアプリのアドレスを使用してください。そうすることで、メール内のリンクが Lovable のプレビューを指すことがなくなります。
- `pageTitle` はスレッドとともに保存され、モデレーションツールで使用されます。

レコードを表示しないページでは、`urlId="about"` のような固定値を `urlId` に使用してください。それぞれ独自のスレッドを持つべきページには、異なる値が必要です。

訪問者がページ全体を再読み込みせずに記事から別の記事へ移動した場合、`urlId` プロップが変化し、ウィジェットが新しい記事のスレッドを読み込みます。これには `fastcomments-react` 4.1.4 以降が必要です。古いバージョンを更新するには、プロジェクトチャットで Lovable に `fastcomments-react` を最新バージョンに更新するよう依頼してください。

プレビューと公開されたアプリは同じ `urlId` 値を使用するため、プレビューで投稿されたコメントは公開されたアプリにも表示されます。