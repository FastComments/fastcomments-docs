Create a template that contains only the widget code, so that several page types can use it. In a project created with `wagtail start mysite`, project-wide templates are in `mysite/templates/`. Create `mysite/templates/includes/fastcomments.html` with the following content:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Replace `demo` with your tenant ID, which is shown in the [code snippet in your FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

If your FastComments account is in the EU region, load the script from `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` and add `region: 'eu'` to the configuration object.

#### Values in the Template

- `page.pk` is the page's ID. It is used as the [urlId](/guide-customizations-and-configuration.html#url-id), which identifies the comment thread. The thread stays attached to the page when its slug changes.
- `fullpageurl` outputs the page's absolute URL. FastComments uses it in notification emails and moderation links.
- `page.title` is stored with the thread for use in moderation tools.

The `stringformat:"s"` filter outputs the ID without number formatting. With Django's `USE_THOUSAND_SEPARATOR` setting enabled, `{{ page.pk }}` can render as `1,234`, which would change the thread's identity. The `escapejs` filter escapes quotes and other characters so that a title or URL cannot break the JavaScript string.

#### Site Hostname

Wagtail builds the absolute URL from the `Hostname` and `Port` of the site record, which is edited in the Wagtail admin under `Settings` → `Sites`. A new Wagtail project has a site record with the hostname `localhost`. Set the hostname to your domain, and set the port to `443` if the site uses HTTPS. With any other port, Wagtail generates URLs that start with `http://`.

Wagtail returns no URL for a page that does not belong to any site record. The template omits `url` in that case.

#### Previews

Wagtail sets `request.is_preview` to true when an editor previews a page, and the template does not output the widget in previews. A new page that has not been saved has no ID yet, so its preview has no thread to load. Use the published page to check the widget.
