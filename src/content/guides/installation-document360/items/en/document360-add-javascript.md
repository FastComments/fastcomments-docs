1. In the Knowledge base portal, go to `Settings` > `Knowledge base site`.
2. In the left navigation pane, open `Site customization` and click `Custom CSS & JavaScript`.
3. Select the `JavaScript` tab.
4. Paste the following code. If the editor already contains code, paste it after the existing code.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // The language code of the default language of your knowledge base.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Return false to hide comments on an article.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Only article pages contain a d360-article-content element.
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

5. Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).
6. If the default language of your knowledge base is not English, replace `en` with its language code.
7. Click `Save`.

The `JavaScript` tab takes JavaScript only. Do not add `<script>` tags around the code.

If your FastComments account is in the EU region, load the script from `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` and add `region: 'eu'` to the object passed to `window.FastCommentsUI`.

The code behaves as follows:

- The FastComments script is loaded once. Document360 fires the `articleload` event each time article content is updated, and `render` runs on each event.
- When the reader opens another article, the previous widget is removed with `destroy()` and a new widget is created for the new article.
- The widget is placed at the end of the main content area, below the article, the feedback prompt, and the related articles.
- The home page does not contain an article, so the widget does not appear there.

The element ID `main-content` and the element name `d360-article-content` come from the markup of Document360 sites and are not described in Document360's documentation. If the widget stops appearing after a Document360 update, check that both still exist on an article page.
