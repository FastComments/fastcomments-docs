将以下代码复制到 `docs/javascripts/fastcomments.js` 中：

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

将 `demo` 替换为您的租户 ID，该 ID 显示在[您的 FastComments 账户中的代码片段](https://fastcomments.com/auth/my-account/get-acct-code)里。

如果您的账户位于欧盟（EU）区域，请将脚本地址更改为 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`，并在 `config` 对象中添加 `region: 'eu'`。

#### 即时加载

当启用 `navigation.instant` 功能时，Material for MkDocs 会在不重新加载页面的情况下替换页面内容，并再次运行被替换内容中的脚本。FastComments 代码位于一个单独的文件中，处于被替换内容之外，因此即时导航不会再次运行它。

Material for MkDocs 提供了 `document$` 可观察对象，它会在首次页面加载后以及每次即时导航后发出事件。在每次事件中，代码会移除上一页面的评论组件，并为新页面创建一个。`embed-v2.min.js` 只会在第一个启用评论的页面上加载一次。如果 `document$` 不可用，代码将在页面加载完成后运行。

#### 深色模式

Material for MkDocs 将当前激活的配色方案存储在 `<body>` 元素的 `data-md-color-scheme` 属性中。代码会根据该属性设置 `hasDarkBackground`，并在访客使用配色切换器时更新评论组件。

`slate` 是主题的深色配色方案。如果您的网站使用自定义的深色方案，请将 `isDark` 函数中的 `slate` 替换为该方案的名称。