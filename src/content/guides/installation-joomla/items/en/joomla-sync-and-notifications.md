The plugin's **Sync and Notifications** tab keeps FastComments up to date with your articles and emails authors about new comments. Both features need the API Secret.

<div class="screenshot white-bg">
    <div class="title">Sync and Notifications Settings</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Sync and Notifications Settings" />
</div>

## Page sync

With **Sync Pages** on (the default), saving an article updates its title and URL in FastComments, so the moderation dashboard and the Recent Discussions and Top Pages modules show the current title. Deleting an article, by emptying it from the trash, deletes its comments in FastComments. A thread that another article still uses through a Thread Identifier is not deleted.

## Author emails

With **Email Authors** on, the plugin emails an article's author when a new comment on the article is approved. It uses Joomla's mail settings. The plugin receives comments through a FastComments webhook:

1. In your FastComments account, go to [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Add a webhook for new and updated comments with this URL, replacing `example.com` with your site's address:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

The plugin verifies each request's HMAC signature with your API Secret and rejects unsigned requests with HTTP 403.

Each comment sends at most one email. A comment held for moderation sends its email when it is approved, if that happens within a day of posting. Spam and comments by the article's author send no email.
