以下のコードを `docs/javascripts/fastcomments.js` にコピーしてください:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

`demo` を、[FastCommentsアカウントのコードスニペット](https://fastcomments.com/auth/my-account/get-acct-code)に表示されているテナントIDに置き換えてください。

アカウントがEUリージョンの場合は、スクリプトのアドレスを `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` に変更し、`config` オブジェクトに `region: 'eu'` を追加してください。

#### 即時読み込み

`navigation.instant` 機能が有効になっている場合、Material for MkDocs はページを再読み込みせずにページコンテンツを置き換え、置き換えられたコンテンツ内のスクリプトを再度実行します。FastComments のコードは、置き換えられるコンテンツの外側にある別ファイルに配置されているため、即時ナビゲーションによって再実行されることはありません。

Material for MkDocs は `document$` オブザーバブルを提供しており、最初のページ読み込み後と、即時ナビゲーションのたびにイベントを発行します。イベントが発生するたびに、このコードは前のページのウィジェットを削除し、新しいページ用のウィジェットを作成します。`embed-v2.min.js` は、コメントが有効な最初のページで一度だけ読み込まれます。`document$` が利用できない場合は、ページの読み込み完了時にコードが実行されます。

#### ダークモード

Material for MkDocs は、アクティブなカラースキームを `<body>` 要素の `data-md-color-scheme` 属性に保存します。このコードはこの属性から `hasDarkBackground` を設定し、訪問者がパレットの切り替えを使用した際にウィジェットを更新します。

`slate` はテーマのダークカラースキームです。サイトでカスタムのダークスキームを使用している場合は、`isDark` 関数内の `slate` をそのスキーム名に置き換えてください。