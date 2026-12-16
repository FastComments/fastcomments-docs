By default, the widget asks a visitor for an email address before the first comment. For a guestbook, this can be turned off so that visitors sign with only a name.

1. Open the [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) and create a customization rule.
2. Enter `guestbook` in the `URL ID` field. The rule then applies only to the widget whose `urlId` is `guestbook`. Leave the field empty to apply the rule to every page.
3. Under `Anonymization`, enable `Allow Anonymous Comments`. The email field becomes optional.
4. To remove the email field, also enable `Hide Email Inputs`.
5. Save the rule.

These settings are stored in the FastComments account and are not part of the code on the page.

Related settings are described in [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs), and [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).
