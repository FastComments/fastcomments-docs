The snippet editor opens. Above the content area, select `Code View`, then paste the following code into the content area:

[inline-code-attrs-start title = 'DropInBlog FastComments Smart Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

When you are logged in to FastComments, the snippet contains your tenant ID in place of `demo`. If it still shows `tenantId: 'demo'`, log in and reload this page, or replace `demo` with your tenant ID.

Under `Snippet Name` on the right, enter a name such as `FastComments`. The name is only shown inside DropInBlog. Leave `Active` switched on.

<div class="screenshot white-bg">
    <div class="title">FastComments Code in the Snippet Editor</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="The FastComments code pasted into the Code View of the DropInBlog Smart Snippet editor" />
</div>

When the snippet is saved, the editor reformats the code and adds a `<br>` inside the `<div>`. This does not affect the comment section.
