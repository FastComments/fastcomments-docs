Styling and widget options are described in the [Customization Documentation](/guide-customizations-and-configuration.html).

Options set in code go in the object passed to `window.FastCommentsUI`. Options that do not require code can be set in the [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget).

## Dark Backgrounds

The widget detects a dark page background and switches to light text. If the detection does not match the design of the site, set `hasDarkBackground` in the code. See [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Custom CSS

The widget renders inside an iframe, so the CSS files of the Neocities site do not apply to it. Add styles for the widget under `Custom CSS` in the Widget Customization UI, or pass them with the `customCSS` option. See [Custom Styling](/guide-customizations-and-configuration.html#custom-css).

To remove the default styles of the widget and style it from an empty base, see [Disabling All Default Styles](/guide-customizations-and-configuration.html#no-styles).
