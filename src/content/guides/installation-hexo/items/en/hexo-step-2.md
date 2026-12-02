Copy the following code into `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments Script'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

The script behaves as follows:

- `hexo.extend.injector.register` inserts the HTML before the closing `</body>` tag of each generated page.
- The third argument, `post`, limits the injection to post pages, which are the pages where Hexo's `is_post()` helper is `true`. Home, archive, category, tag, and standalone pages do not receive the widget. A post that sets a different `layout` in its front-matter is matched by that layout name instead of `post`.
- The widget container is placed after the first `<article>` element on the page. If the theme does not use an `<article>` element, the container is added at the end of the page body.
- `urlId` is set to the path of the post, for example `/2026/01/15/hello-world/`. The comment thread for a post is identified by this path, so the same thread loads on the local preview server and on the deployed site. If you later change the `permalink` or `root` setting in `_config.yml`, the paths change and existing threads are no longer matched to their posts.

Injected values are generated once when Hexo starts, so the code reads the page path in the browser with `window.location.pathname` instead of using template variables such as `page.path`.
