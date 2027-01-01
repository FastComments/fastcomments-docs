各ページにはそれぞれ固有のコメントスレッドがあります。デフォルトでは、ウィジェットはページURLによってスレッドを識別するため、同じコードを複数のカスタムページに貼り付けることができます。

ページのスラッグを変更したり、サイトにカスタムドメインを接続したりすると、ページURLが変わります。その場合、ページには新しい空のスレッドが表示されます。URLが変わっても同じスレッドを維持するには、`urlId` を固定値に設定してください:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = '固定スレッドIDを使用したFastComments Podpageコード'; code-example-end]

各ページで異なる `urlId` の値を使用してください。同じ値を持つページには同じコメントが表示されます。ページがコメントを受け取る前に値を設定してください。ページURLの下に残されたコメントは、新しい `urlId` の下には表示されないためです。

詳細については、[urlIdドキュメント](/guide-customizations-and-configuration.html#url-id) をご覧ください。