ウィジェットのスタイリングおよび設定オプションについては、[カスタマイズドキュメント](/guide-customizations-and-configuration.html)を参照してください。

Material for MkDocs を使用している場合、設定オプションは `docs/javascripts/fastcomments.js` の `config` オブジェクトに追加します。`mkdocs` および `readthedocs` テーマを使用している場合は、`overrides/main.html` の `window.FastCommentsUI` に渡されるオブジェクトに追加します。

いずれかのファイルを変更した後は、サイトを再度ビルドしてデプロイしてください。