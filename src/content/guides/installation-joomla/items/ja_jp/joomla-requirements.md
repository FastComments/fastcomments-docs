- Joomla 5.0 以降(Joomla 6 を含む)
- PHP 8.1 以降
- [FastComments](https://fastcomments.com) アカウント。セキュア SSO、ページ同期、投稿者メール機能には API Secret も必要です。

この拡張機能は Joomla コアのみに依存します。スクリプトは Joomla の Web Asset Manager を通じて読み込まれ、インラインスクリプトは使用しないため、厳格な Content Security Policy の下でもウィジェットが動作します。

`<noscript>` フォールバックにより、JavaScript を無効にしている訪問者やクローラーに対しても、サーバーレンダリングされたコメントが表示されます。