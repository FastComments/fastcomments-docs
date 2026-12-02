以下のコードを `Custom Code` ポップアップにコピーしてください:

[inline-code-attrs-start title = 'FastComments Teachable レッスン用スニペット'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // 各レッスンで異なる値を使用してください。
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // クロスオリジンのフレームは親ページを読み取れないため、フレーム側の値をそのまま使用します。
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

スニペットに `tenantId: 'demo'` が含まれている場合は、FastComments にサインインしていません。サインインしてスニペットを再度コピーするか、`demo` をあなたのテナント ID に置き換えてください。

### レッスン ID の設定

`my-course-lesson-1` を、コース名にレッスン番号を付けたものなど、レッスンごとに一意な値に変更してください。同じ値を使用しているレッスンは、同じコメントスレッドを表示します。

このスニペットは、ページのアドレスから `urlId` を導出する代わりに明示的に設定します。これにより、Teachable が Custom Code ブロックをレッスンページに直接レンダリングした場合でもフレーム内にレンダリングした場合でも、各レッスンのコメントスレッドが分離されたままになります。通知メールやモデレーションツールでコメントからレッスンへリンクするために使用される `url` と `pageTitle` の値は、ブラウザが許可している場合にレッスンページから読み取られます。

コードを貼り付けたら、`Save` をクリックしてください。