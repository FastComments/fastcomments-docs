Sites that still run Joomla 3.9 or 3.10 use a separate package, FastComments for Joomla 3. It has the same features, settings and thread identifiers as the package for Joomla 4.4 and later, and also replaces K2's own comments on K2 items.

It needs Joomla 3.9 or 3.10 and PHP 5.6 or later. K2 is optional.

## Install the Joomla 3 package

1. Download `pkg_fastcomments-joomla3-<version>.zip` from the [latest Joomla 3 release](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. In the Joomla administrator, go to `Extensions > Manage > Install` and upload the ZIP.
3. Follow the link in the confirmation message to the settings of **Content - FastComments**, enter your Tenant ID, and save.

The package installs the **Content - FastComments** plugin, a **K2 - FastComments** plugin, and the same four modules. Both plugins are enabled on install. New versions show up under `Extensions > Manage > Update`.

## K2 items

With K2 installed, FastComments shows in place of K2's own comments on each K2 item, and comment counts show in K2 listings. The K2 plugin uses the settings of **Content - FastComments**, and follows K2's own **Comments** options for each category and item: an item with comments turned off gets no widget and no count. Page sync and author emails work for K2 items as they do for articles.

The **K2** tab of **Content - FastComments** sets each item's thread identifier. **Item ID**, the default, names the thread after the bare K2 item ID, such as `9263`. The Disqus and JComments K2 plugins use the same identifier. **k2-item-ID** names it `k2-item-9263` instead.

## Moving K2 comments from Disqus

If your K2 items used the Disqus plugin, keep **K2 Thread Identifier** on **Item ID**. Then import your Disqus export under [Import](https://fastcomments.com/auth/my-account/manage-data/import) in your FastComments account and tick **Use Disqus Identifiers instead of page URLs**. Each K2 item then shows its old Disqus comments.

## Upgrading to Joomla 4.4 or later

The Joomla 3 package keeps working after the site's core is upgraded to Joomla 4.4, and Joomla then offers the package for Joomla 4.4 and later under `System > Update > Extensions`. You can also [download it](https://github.com/FastComments/fastcomments-joomla/releases/latest) and install it over the Joomla 3 package. It keeps the plugin settings, and articles keep their thread identifiers and comments.

<sup>Note!</sup> K2 runs on Joomla 3 only, so K2 items need a new home, such as Joomla articles, before the upgrade. To keep an item's comments after moving it, set the new article's **Thread Identifier** to the item's old identifier.

The source code and releases are at [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).
