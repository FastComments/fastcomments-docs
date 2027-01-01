With Secure SSO, visitors who are signed in to your Django site comment with their site account. The [FastComments Django package](/guide-lib-django.html) creates the signed SSO data on the server and outputs the widget with a template tag.

The package supports Django 4.2, 5.0, 5.1, and 5.2, and requires Python 3.10 or later. Wagtail 8.1 supports Django 5.2, 6.0, and 6.1, so with Wagtail 8.1 the package applies to projects that use Django 5.2. On other Django versions, generate the SSO data in your own server code as described in the [Secure SSO documentation](/guide-customizations-and-configuration.html#sso-secure).

#### Use the Package in the Comments Template

Install the package and add `fastcomments_django` to `INSTALLED_APPS` as described in the [package documentation](/guide-lib-django.html). Then add the configuration to your settings file:

[inline-code-attrs-start title = 'FastComments Settings'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` is your [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret). Do not output it in a template or in JavaScript.

Replace the content of `includes/fastcomments.html` with the template tag:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

The widget's login and logout links use the Django URL patterns named `login` and `logout`. If your project uses other URLs, set `LOGIN_URL` and `LOGOUT_URL` in the `SSO` settings.

The tag reads the signed-in user from the request. Wagtail admin accounts are Django users, so an editor who is signed in to the admin also comments with that account on the public site.

By default, the package uses the Django user's primary key as the FastComments user ID. The package documentation describes how to map the ID, name, and avatar to other fields. Choose the ID before launch, because changing it later separates users from their existing comments.

The output of this template contains data for the signed-in user. Do not place it inside a cached template fragment or serve it from a page cache that is shared between users.
