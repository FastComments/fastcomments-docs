The Smart Snippet works on sites that add DropInBlog with its JS embed, the `Blog Script` and `Blog Container` from `Code & Layout` in DropInBlog. It is the recommended method, because DropInBlog places the comment section directly after the post content.

A site that uses the JS embed can instead add the FastComments code to its own page, next to the DropInBlog code. Use this when the comment section should be placed outside the blog container, for example in a part of the page layout that DropInBlog does not render. Do not use both methods, or the comment section is added twice.

DropInBlog shows the post list and every post on the same page, and opens a post by adding `?p=` and the slug of the post to the address. The following code only loads the comment section when the address contains `?p=`, so the post list and the category pages do not show one. If the blog uses DropInBlog's SEO Supercharger for clean post URLs, the addresses do not contain `?p=`, so use the Smart Snippet instead.

Paste the code into the HTML of the blog page, directly after the `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS Embed With FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

The first line is the `Blog Container` that is already on the page. Keep the `Blog Script` from DropInBlog where it is.

With this method the comment section appears below everything DropInBlog renders for the post, including the `Back to Blog` link and the related posts. To show it directly after the post content, use the Smart Snippet.
