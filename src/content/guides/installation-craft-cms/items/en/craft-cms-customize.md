The widget's styling and behavior can be changed to match your site, either in the FastComments widget customization page or by adding options to the configuration object in the snippet.

See the [Customization Documentation](/guide-customizations-and-configuration.html) for the available options.

To show signed-in Craft users as the comment authors, use [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). The SSO verification hash is an HMAC-SHA256 hash computed with your FastComments API secret, so it must be generated in server-side PHP code and passed to the template. Do not compute it in browser JavaScript or expose the API secret in a template's output.
