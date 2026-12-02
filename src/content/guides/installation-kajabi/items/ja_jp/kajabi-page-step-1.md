Kajabiのウェブサイトページやランディングページでは、Custom Codeブロックを利用できます。FastCommentsのスニペットには`<script>`タグが含まれているため、Kajabiはこのブロック内でJavaScriptを実行します。

1. ダッシュボードから`Website`タブを開き、ページエディターでページを開きます。ランディングページは`Website` > `Landing Pages`の下に一覧表示されます。
2. コメントを表示したいセクションを開き、`Add block`をクリックします。
3. `Custom Code`を選択します。
4. 以下のコードを`Code`フィールドに貼り付けます。
5. ページを保存します。

[code-example-start config = {}; title = 'Kajabiページコメント用コード'; isFunctional = false; code-example-end]

各ページには、ページアドレスによって識別される固有のコメントスレッドが割り当てられます。

スニペットをページの`Settings`タブの`Custom Code`エリアに貼り付けないでください。Kajabiはそのフィールドでは`<script>`タグを受け付けません。