以下のコードを `scripts/fastcomments.js` にコピーしてください:

[inline-code-attrs-start title = 'Hexo FastComments スクリプト'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。ログインしていない場合は、`demo` をあなたのテナント ID に置き換えてください。

このスクリプトの動作は以下の通りです:

- `hexo.extend.injector.register` は、生成された各ページの閉じタグ `</body>` の前に HTML を挿入します。
- 第 3 引数の `post` は、投稿ページ(Hexo の `is_post()` ヘルパーが `true` になるページ)にのみ注入を限定します。ホーム、アーカイブ、カテゴリー、タグ、スタンドアロンのページにはウィジェットは表示されません。front-matter で別の `layout` を指定した投稿は、`post` ではなくそのレイアウト名でマッチします。
- ウィジェットのコンテナーは、ページ上の最初の `<article>` 要素の後に配置されます。テーマが `<article>` 要素を使用していない場合は、ページ本文の末尾に追加されます。
- `urlId` は投稿のパス(例: `/2026/01/15/hello-world/`)に設定されます。投稿のコメントスレッドはこのパスで識別されるため、ローカルのプレビューサーバーでもデプロイされたサイトでも同じスレッドが読み込まれます。後から `_config.yml` の `permalink` や `root` の設定を変更すると、パスが変わり、既存のスレッドは投稿とマッチしなくなります。

注入される値は Hexo の起動時に一度だけ生成されるため、コードは `page.path` のようなテンプレート変数を使わず、ブラウザー内で `window.location.pathname` によってページのパスを読み取ります。