Copy the following code into `docs/javascripts/fastcomments.js`:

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

Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

If your account is in the EU region, change the script address to `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` and add `region: 'eu'` to the `config` object.

#### Instant Loading

When the `navigation.instant` feature is enabled, Material for MkDocs replaces the page content without reloading the page, and runs the scripts inside the replaced content again. The FastComments code is in a separate file, outside of the replaced content, so that instant navigation does not run it again.

Material for MkDocs provides the `document$` observable, which emits after the first page load and after each instant navigation. On each event, the code removes the widget of the previous page and creates one for the new page. `embed-v2.min.js` is loaded once, on the first page that has comments enabled. If `document$` is not available, the code runs when the page has loaded.

#### Dark Mode

Material for MkDocs stores the active color scheme in the `data-md-color-scheme` attribute of the `<body>` element. The code sets `hasDarkBackground` from this attribute and updates the widget when a visitor uses the palette toggle.

`slate` is the theme's dark color scheme. If your site uses a custom dark scheme, replace `slate` in the `isDark` function with the name of that scheme.
