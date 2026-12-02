スクリプトは Hexo の起動時に読み込まれます。`hexo server` がすでに実行中の場合は、停止して再起動し、`scripts/fastcomments.js` を読み込ませてください:

[inline-code-attrs-start title = 'ローカルサーバーの起動'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

`http://localhost:4000/` で記事を開き、コメントウィジェットが記事コンテンツの下に表示されることを確認してください。

ウィジェットが期待どおりに表示されたら、いつもどおりのワークフローでサイトを生成・デプロイします。例えば:

[inline-code-attrs-start title = '生成とデプロイ'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` はキャッシュファイルと以前に生成されたファイルを削除するため、すべての記事が新しいスクリプトで再生成されます。