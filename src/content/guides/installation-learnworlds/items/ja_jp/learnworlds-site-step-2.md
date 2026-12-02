以下のスニペットをコピーしてください。`tenantId` が `demo` の場合は、FastComments アカウントにサインインしてこのページを再読み込みすると、スニペットにあなたのテナント ID が反映されます。

[inline-code-attrs-start title = 'FastComments LearnWorlds ページスニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

その後:

1. サイドフォームの `Embeddable script` ボックスにスニペットを貼り付けます。
2. `Update` をクリックします。
3. `Save` をクリックしてページを保存します。

LearnWorlds では、ページが更新された後、またはプレビュー時にのみ埋め込みが表示されるため、それまではエディター内にコメントエリアが表示されない場合があります。

このスニペットはページのパスを `urlId` として使用するため、同じスニペットを複数のページに貼り付けることができ、各ページにそれぞれ個別のコメントスレッドが作成されます。