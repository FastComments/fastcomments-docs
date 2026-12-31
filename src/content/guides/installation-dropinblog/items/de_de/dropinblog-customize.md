Styling- und Widget-Optionen sind in der [Customization Documentation](/guide-customizations-and-configuration.html) beschrieben.

Im Code gesetzte Optionen gehören in das Objekt innerhalb von `window.fcConfigs` im Smart Snippet, neben `tenantId`. Optionen, die keinen Code erfordern, können in der [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) festgelegt werden, ohne das Snippet zu bearbeiten.

## Dunkle Hintergründe

Das Widget erkennt einen dunklen Seitenhintergrund und wechselt zu hellem Text. Wenn die Erkennung nicht zum Design des Blogs passt, setzen Sie `hasDarkBackground` im Code. Siehe [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Benutzerdefiniertes CSS

Das Widget wird innerhalb eines iframes gerendert, daher gelten die Blog-Design-Einstellungen in DropInBlog und das CSS Ihrer Website nicht für das Widget. Fügen Sie Stile für das Widget unter `Custom CSS` in der Widget Customization UI hinzu oder übergeben Sie sie mit der Option `customCSS`. Siehe [Custom Styling](/guide-customizations-and-configuration.html#custom-css).