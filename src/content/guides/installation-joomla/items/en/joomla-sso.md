With SSO, or single sign-on, users who are logged in to your Joomla site comment under their Joomla account. There are no separate accounts to create and no user sync to run. The settings are on the plugin's **Single Sign-On** tab.

<div class="screenshot white-bg">
    <div class="title">Single Sign-On Settings</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Single Sign-On Settings" />
</div>

## SSO modes

### None

The default. Visitors comment as guests or with a FastComments account.

### Secure

Signs each user's identity with your API Secret using [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), so FastComments can verify it. This is the only mode that prevents a visitor from posting as another user, and it is the recommended mode once the API Secret is set. Until an API Secret is entered, Secure works as None, so the widget never asks logged-in users to log in again.

### Simple

Passes the user's name, email and avatar to FastComments without a signature. No API Secret is needed.

## Other settings

| Setting | Description |
|---|---|
| **Commenter Name** | Show the Joomla **Name** or the **Username** on comments. |
| **Gravatar Avatars** | Use each user's Gravatar as their avatar. The Gravatar URL contains a hash of the user's email address. |

Joomla Super Users are passed to FastComments as administrators, so they can moderate from the comment widget. The widget's login and logout links go to Joomla's login page and logout task and return the user to the article.

<sup>(Optional)</sup> Add your administrators to [Users & Administrators](https://fastcomments.com/auth/my-account/users) and moderators to [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) to enable stat tracking for them.

## Changing the user data

Before the user data is signed, the plugin dispatches the `onFastCommentsUserData` event. A plugin can change the data, for example to add a `displayLabel` or set `isModerator` for a user group. The event's arguments are `subject` (the Joomla user), `userData` and `mode` (`secure` or `simple`). The [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) has an example plugin.

For how SSO works in general, see the [SSO section](/guide-customizations-and-configuration.html#sso) of the customization docs.
