Styling and configuration options for the widget are described in the [Customization Documentation](/guide-customizations-and-configuration.html).

With the Next.js library, configuration options are passed as props of the `FastComments` component. With the VanillaJS script, they are added to the object passed to `window.FastCommentsUI`. Many options can also be changed without code on the widget customization page of your FastComments account.

To show signed-in users of your site as the comment authors, use [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). The SSO verification hash is an HMAC-SHA256 hash computed with your FastComments API secret, so it must be generated in server-side code, such as a Next.js server component, and passed to the widget. Do not compute it in browser JavaScript or include the API secret in client-side code.
