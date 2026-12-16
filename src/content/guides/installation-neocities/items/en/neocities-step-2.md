Paste the following code into the file at the position where the comment section belongs, for example directly before the closing `</body>` tag:

[inline-code-attrs-start title = 'Neocities FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

When you are logged in to FastComments, the snippet contains your tenant ID in place of `demo`. If it still shows `tenantId: 'demo'`, log in and reload this page, or replace `demo` with your tenant ID.

The `<div>` is the container the widget renders into. To place the comment section elsewhere on the page, move the `<div>` and keep the two `<script>` tags after it.
