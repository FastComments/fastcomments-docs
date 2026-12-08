- Joomla 4.4 以降(Joomla 5 および 6 を含む)
- Joomla 4.4 では PHP 7.4 以降、Joomla 5 および 6 では PHP 8.1 以降(Joomla 自体の要件と同様)
- [FastComments](https://fastcomments.com) アカウント。セキュア SSO、ページ同期、および投稿者のメール機能には API Secret も必要です。

Joomla 3.9 および 3.10 の場合は、代わりに [Joomla 3 パッケージ](#joomla-3-and-k2) をご利用ください。

この拡張機能は Joomla コアのみに依存しています。スクリプトは Joomla の Web Asset Manager を通じて読み込まれ、インラインスクリプトは使用しないため、厳格な Content Security Policy 下でもウィジェットが動作します。

`<noscript>` フォールバックにより、JavaScript を無効にしている訪問者やクローラーに対しても、サーバーレンダリングされたコメントが表示されます。