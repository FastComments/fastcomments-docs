1. ナレッジベースポータルで、`Settings` > `Knowledge base site` に移動します。
2. 左側のナビゲーションペインで `Site customization` を開き、`Custom CSS & JavaScript` をクリックします。
3. `JavaScript` タブを選択します。
4. 以下のコードを貼り付けます。エディタに既にコードが含まれている場合は、既存のコードの後に貼り付けてください。

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // ナレッジベースのデフォルト言語の言語コード。
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // 記事のコメントを非表示にする場合は false を返します。
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // d360-article-content 要素は記事ページにのみ存在します。
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. `demo` を、[FastComments アカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code)に表示されているテナント ID に置き換えます。
6. ナレッジベースのデフォルト言語が英語でない場合は、`en` をその言語コードに置き換えます。
7. `Save` をクリックします。

`JavaScript` タブは JavaScript のみを受け付けます。コードを `<script>` タグで囲まないでください。

FastComments アカウントが EU リージョンにある場合は、`https://cdn-eu.fastcomments.com/js/embed-v2.min.js` からスクリプトを読み込み、`window.FastCommentsUI` に渡すオブジェクトに `region: 'eu'` を追加してください。

このコードは以下のように動作します:

- FastComments スクリプトは一度だけ読み込まれます。Document360 は記事のコンテンツが更新されるたびに `articleload` イベントを発火し、そのたびに `render` が実行されます。
- 読者が別の記事を開くと、以前のウィジェットは `destroy()` で削除され、新しい記事用の新しいウィジェットが作成されます。
- ウィジェットは、メインコンテンツエリアの末尾、記事、フィードバックプロンプト、関連記事の下に配置されます。
- ホームページには記事が含まれていないため、ウィジェットはそこには表示されません。

要素 ID `main-content` と要素名 `d360-article-content` は Document360 サイトのマークアップに由来するものであり、Document360 のドキュメントには記載されていません。Document360 の更新後にウィジェットが表示されなくなった場合は、記事ページで両方がまだ存在することを確認してください。