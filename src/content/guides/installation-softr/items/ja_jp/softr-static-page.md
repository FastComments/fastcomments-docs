これらの手順はSoftr Classicアプリに適用されます。

1. Softr Studioでアプリを開き、コメントを表示したいページに移動します。
2. ブロックを追加し、`Static`を選択してから`Custom code`を選択します。
3. ブロック設定を開き、以下のコードを貼り付けます:

[code-example-start config = {}; title = 'FastComments Softrコード'; code-example-end]

FastCommentsにログインしている場合、上記のスニペットにはあなたのテナントIDが含まれています。スニペット内のテナントIDが`demo`になっている場合は、ログインしてこのページを再読み込みするか、`demo`をあなたのテナントIDに置き換えてください。

`Preview`をクリックしてページを確認し、その後アプリを公開します。

ウィジェットはページURLによってコメントスレッドを識別するため、同じコードを複数の静的ページに追加でき、各ページはそれぞれ独自のスレッドを持ちます。Item Detailsブロックを含むページには、代わりに[アイテム詳細](#softr-item-details)のコードを使用してください。