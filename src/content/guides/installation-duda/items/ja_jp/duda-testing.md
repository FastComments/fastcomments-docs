Dudaのカスタムコードガイドラインでは、カスタムコードを追加する前にサイトのバックアップを作成し、まず別のテストページでコードをテストすることが推奨されています。

DudaのプレビューはHTTPS上で動作します。FastCommentsのコードはHTTPS経由でスクリプトを読み込むため、プレビューおよびエディターと互換性があります。

エディターのiframeの外でページをプレビューするには、エディターのリンクを以下の形式に変更してください。`xxxxx` はエディターリンクに含まれるサイト識別子です:

[inline-code-attrs-start title = 'Duda プレビュー URL'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

コメントスレッドはページURLによって識別されます。プレビューURLから作成されたスレッドは公開ページ上のスレッドとは別のものになるため、公開サイト上で最終結果を確認してください。

Dudaサポートではカスタムコードのトラブルシューティングは行っていません。コメントウィジェットに関する問題については、FastCommentsサポートにお問い合わせください。