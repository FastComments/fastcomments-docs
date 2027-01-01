1. 在知识库门户中，前往 `Settings` > `Knowledge base site`。
2. 在左侧导航栏中，打开 `Site customization` 并点击 `Custom CSS & JavaScript`。
3. 选择 `JavaScript` 标签页。
4. 粘贴以下代码。如果编辑器中已有代码，请将其粘贴到现有代码之后。

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // 知识库默认语言的语言代码。
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // 返回 false 可在文章上隐藏评论。
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // 只有文章页面包含 d360-article-content 元素。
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

5. 将 `demo` 替换为您的租户 ID，该 ID 显示在 [FastComments 账户中的代码片段](https://fastcomments.com/auth/my-account/get-acct-code) 中。
6. 如果您的知识库默认语言不是英语，请将 `en` 替换为其语言代码。
7. 点击 `Save`。

`JavaScript` 标签页仅接受 JavaScript。不要在代码周围添加 `<script>` 标签。

如果您的 FastComments 账户位于欧盟（EU）区域，请从 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 加载脚本，并在传递给 `window.FastCommentsUI` 的对象中添加 `region: 'eu'`。

该代码的行为如下：

- FastComments 脚本只加载一次。Document360 每次更新文章内容时都会触发 `articleload` 事件，`render` 会在每次事件时运行。
- 当读者打开另一篇文章时，之前的小组件会通过 `destroy()` 被移除，并为新文章创建一个新的小组件。
- 小组件位于主内容区域的末尾，在文章、反馈提示和相关文章下方。
- 主页不包含文章，因此小组件不会出现在那里。

元素 ID `main-content` 和元素名称 `d360-article-content` 来自 Document360 站点的标记，未在 Document360 的文档中说明。如果 Document360 更新后小组件不再显示，请检查这两者在文章页面上是否仍然存在。