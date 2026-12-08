The plugin settings are at `System > Manage > Plugins > Content - FastComments`. The modules use the plugin's Tenant ID, region and SSO settings, so this is the only place they need to be entered.

<div class="screenshot white-bg">
    <div class="title">Plugin Settings</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Plugin Settings" />
</div>

## Plugin tab

| Setting | Description |
|---|---|
| **Tenant ID** | Your FastComments Tenant ID, from [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Required. |
| **API Secret** | From the same page. Needed for Secure SSO, page sync and author emails. |
| **Data Region** | **United States** for accounts at fastcomments.com, **European Union** for accounts at eu.fastcomments.com. **Custom** shows CDN URL and Site URL fields for a dedicated deployment. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, or Image Chat. See Commenting Styles. |
| **Comment Counts in Listings** | Shows each article's comment count in category, blog, featured and archive views. |

## Where to Show tab

| Setting | Description |
|---|---|
| **Who Sees Comments** | The viewing access level a visitor needs to see comments and counts. Defaults to Public. |
| **Categories** | All categories, only the selected categories, or all except the selected categories. Subcategories are not included automatically. |

Use **Who Sees Comments** to restrict comments to a user group. The plugin's own **Access** setting, in the right-hand column, must stay Public, because FastComments webhooks reach the site as a guest.

Each article can override these rules from its FastComments tab in the article editor. See Per-Article Settings.

## Thread identifiers

Each article's comment thread is identified by `joomla-article-<id>`, using the article's numeric ID, so the thread stays the same when the article's title, alias or category changes. The page URL sent with the thread is the article's canonical URL, without tracking parameters such as `utm_source`.

<sup>Note!</sup> The comment widget renders on the single-article view only. Category, blog, featured and archive views show a comment count when **Comment Counts in Listings** is on.
