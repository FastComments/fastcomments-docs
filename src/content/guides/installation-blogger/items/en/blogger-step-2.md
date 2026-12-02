In the theme code, find the `<data:post.body/>` tag. Blogger replaces this tag with the content of each post. Paste the following code directly after it:

[inline-code-attrs-start title = 'Blogger FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

When you are logged in to FastComments, the snippet contains your tenant ID in place of `demo`. If it still shows `tenantId: 'demo'`, log in and reload this page, or replace `demo` with your tenant ID.

Click `Save` to save the theme.

The code works as follows:

- `<b:if cond='data:blog.pageType == "item"'>` limits the widget to single post pages. Blogger reports a page type of `item` for post pages, `index` for the home page, and `archive` for archive pages, so the widget is not rendered on pages that list several posts.
- The `expr:` attributes write the post ID, permalink, and title into the container element. `data:post.id` is the numeric post ID and is used as the `urlId`, so the comment thread stays attached to the post if its permalink changes. `data:post.url` is stored as the link to the post in notifications and moderation tools.
- Blogger themes are XML documents. The `//<![CDATA[` and `//]]>` lines mark the script as character data so the theme parser does not try to read it as markup.

If the theme contains `<data:post.body/>` more than once, add the code after only one of them. The widget renders into the first element with the id `fastcomments-widget` on the page.

Open any published post to confirm that the comment widget appears below the post content.
