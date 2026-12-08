The package installs four module types. Joomla does not place them on any page until you do.

| Module | Description |
|---|---|
| **FastComments - Widget** | Comments, live chat, collab chat or image chat on any page. |
| **FastComments - Recent Comments** | The latest comments across your site. |
| **FastComments - Recent Discussions** | The pages with the latest discussion activity. |
| **FastComments - Top Pages** | Your most-commented pages. |

## Add a module

1. Go to `Content > Site Modules` and click `New`.
2. Choose one of the `FastComments - ...` modules.
3. Choose a template position, such as a sidebar.
4. Use **Menu Assignment** and **Access** to choose the pages it shows on and who sees it.
5. Save.

The modules use the plugin's Tenant ID, region and SSO settings. Recent Comments, Recent Discussions and Top Pages can set their own Tenant ID, and Recent Comments and Recent Discussions set the number of items to show (1 to 50). The Advanced tab has the Layout, Module Class and Caching options of core modules.

<div class="screenshot white-bg">
    <div class="title">Recent Comments in a Sidebar</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments in a Sidebar" />
</div>

## Widget module

<div class="screenshot white-bg">
    <div class="title">Widget Module Set Up as a Site-Wide Live Chat</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Widget Module Set Up as a Site-Wide Live Chat" />
</div>

| Setting | Description |
|---|---|
| **Widget** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, or Image Chat. |
| **Thread Identifier** | Empty gives each page its own thread: an article page uses the article's thread, other pages use their URL. A value makes every page the module shows on share that thread, such as `site-chat` for a site-wide live chat. |
| **Content Selector** | For Collab Chat and Image Chat, a CSS selector for the element to attach to. |

The Widget module places FastComments on pages the plugin does not cover, such as contact pages, category pages and third-party components. On an article page it can add a different widget to the article's thread, such as a live chat beside the plugin's comments. It does not repeat a widget that the page already shows for the same thread, so a Comments module on an article where the plugin shows comments renders nothing.
