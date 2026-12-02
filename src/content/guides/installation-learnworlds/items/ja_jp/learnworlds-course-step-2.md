以下のスニペットをコピーしてください。`tenantId` が `demo` の場合は、FastComments アカウントにサインインしてこのページを再読み込みすると、スニペットにあなたのテナント ID が含まれます。

[inline-code-attrs-start title = 'FastComments LearnWorlds コーススニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // この値は Embed アクティビティごとに変更してください。値ごとに個別のコメントスレッドになります。
        var threadId = 'my-course-activity-1';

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
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

貼り付ける前に、`threadId` の値を変更してください。`threadId` の値は `urlId` としてウィジェットに渡され、コメントスレッドを識別します。Embed アクティビティごとに異なる値(例: `intro-course-lesson-1`)を使用してください。同じ値を持つ 2 つのアクティビティは、同じコメントを表示します。詳細は [URL ID](/guide-customizations-and-configuration.html#url-id) を参照してください。

スニペットを Embed 学習アクティビティのコードフィールドに貼り付け、`Save` をクリックしてください。

スニペットは、可能な場合は最上位のブラウザウィンドウから、そうでない場合は自身のウィンドウから、ページのアドレスとタイトルを読み取ります。これらの値は各コメントとともに保存され、通知やモデレーションダッシュボード内のリンクに使用されます。