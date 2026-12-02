A coded blog post template (a template file annotated with `templateType: blog_post`) can render the widget with HubL. This method sets `urlId` to the post ID, which stays the same when the post's URL slug changes.

Creating and editing templates in the design manager requires the Design tools permission in HubSpot.

1. In your HubSpot account, go to `Content` > `Design Manager`. If your account shows a `More` menu, go to `More` > `Content` > `Design Manager`.
2. In the finder, click the blog post template used by your blog. The template is shown in the code editor.
3. Find the block that outputs the HubSpot comments module. In HubSpot's boilerplate theme it looks like this:

[inline-code-attrs-start title = 'HubSpot Comments Module in a Blog Post Template'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Replace that block with the snippet below. If the template has no comments block, add the snippet after the element that outputs `content.post_body`.

[inline-code-attrs-start title = 'HubSpot Blog Post Template Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Use the `Preview` dropdown to check the template, then click `Publish changes`.

Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

The snippet uses these HubL variables:

- `content.id`: the unique ID of the blog post. It is used as the [urlId](/guide-customizations-and-configuration.html#url-id), so each post has its own thread.
- `content.absolute_url`: the full URL of the post. FastComments uses it to link to the post from notification emails and the moderation page.
- `content.name`: the post title, stored with the thread for use in moderation tools.

The `escape_js` filter escapes the values so that quotes in a title or URL do not break the JavaScript string.

If the blog post template belongs to a theme that cannot be edited directly, such as a theme installed from the HubSpot marketplace, HubSpot's [child themes documentation](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) describes how to create a child theme and override the parent theme's templates. The number of child themes an account can have depends on its HubSpot subscription.
