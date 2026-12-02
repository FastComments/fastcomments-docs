Hexoは初期化時に、サイトの `scripts` フォルダ内のすべてのJavaScriptファイルを読み込みます。

Hexoサイトのルートフォルダ(`_config.yml` が含まれるフォルダ)に、`scripts` という名前のフォルダが存在しない場合は作成してください。その中に、`fastcomments.js` という名前のファイルを作成します:

[inline-code-attrs-start title = 'ファイルの場所'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

テーマの更新や置き換えが行われてもファイルが保持されるように、テーマ内のフォルダではなく、サイトの `scripts` フォルダを使用してください。