以下のコードを埋め込みコードボックスに貼り付け、**次へ**、**挿入**の順にクリックしてください。

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments コード'; code-example-end]

ページごとに、ハイライトされた2つの値を変更してください:

- `urlId` はコメントスレッドを識別します。各ページで異なる値(例: `'about-page'` や `'contact-page'`)を使用してください。同じ `urlId` を使用するページは同じスレッドを表示します。
- `url` はページの公開アドレスです。通知メールなどでページへのリンクを生成する際に使用されます。

Google Sites は埋め込みコードを、あなたのサイトのページアドレスではなく、Google ドメインから配信される別のフレーム内で実行します。`urlId` を指定しない場合、ウィジェットはそのフレームのアドレスを使用しますが、このアドレスはページの読み込みごとに変わるため、スレッドが再び見つからなくなります。すべての埋め込みで `urlId` を設定してください。