同じコードが両方のビルダー、およびコメントを表示するすべてのページで使用されます:

[inline-code-attrs-start title = 'FastComments beehiiv コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

`demo` を、[アカウントコードページ](https://fastcomments.com/auth/my-account/get-acct-code)に表示されているテナントIDに置き換えてください。

#### コメントスレッド

このコードは、例えば `/community` のようなページパスを、コメントスレッドを識別する `urlId` として使用します。クエリパラメータはパスの一部ではありません。`utm_source` などのパラメータが付いたメール内のリンクをたどった読者は、直接ページを開いた読者と同じスレッドを見ることになります。

ページのスラッグが変更されると、そのパスも変更され、新しいスレッドが使用されます。

1つのFastCommentsアカウントを複数のbeehiivウェブサイトで使用する場合は、ウェブサイトごとに異なるプレフィックスを追加してください。例: `urlId: 'my-newsletter' + path`。そうしないと、両方のウェブサイトで同じパスを持つページが同じスレッドを共有してしまいます。詳細は [URL ID](/guide-customizations-and-configuration.html#url-id) を参照してください。

#### ページ読み込みなしのナビゲーション

beehiivのドキュメントには、公開されたウェブサイトがページごとに新しいドキュメントを読み込むのか、訪問者がページ間を移動する際にスクリプトが再実行されるのかについては記載されていません。このコードはページパスを毎秒2回チェックします。パスが変更されると、ウィジェットを削除し、新しいパスのスレッドを読み込みます。