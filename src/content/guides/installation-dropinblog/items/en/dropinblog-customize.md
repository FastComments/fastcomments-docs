Styling and widget options are described in the [Customization Documentation](/guide-customizations-and-configuration.html).

Options set in code go in the object inside `window.fcConfigs` in the Smart Snippet, next to `tenantId`. Options that do not require code can be set in the [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget), without editing the snippet.

## Dark Backgrounds

The widget detects a dark page background and switches to light text. If the detection does not match the design of the blog, set `hasDarkBackground` in the code. See [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Custom CSS

The widget renders inside an iframe, so the blog design settings in DropInBlog and the CSS of your website do not apply to it. Add styles for the widget under `Custom CSS` in the Widget Customization UI, or pass them with the `customCSS` option. See [Custom Styling](/guide-customizations-and-configuration.html#custom-css).
