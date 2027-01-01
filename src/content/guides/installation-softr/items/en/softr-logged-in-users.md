The snippets in this guide do not connect FastComments to Softr user accounts. Visitors who are logged in to the Softr app are not logged in to FastComments automatically.

Softr documents a `window.logged_in_user` object for custom code, with the properties `softr_user_email` and `softr_user_full_name`. These values are read in the browser and are not proof of the visitor's identity.

Connecting user accounts securely requires single sign-on (SSO) with a payload that is signed on a server. See the [SSO Documentation](/guide-customizations-and-configuration.html#sso).

Do not put a FastComments API secret in a Custom Code block. Code in the block is sent to the browser of every visitor to the page.
