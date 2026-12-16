Styling- und Widget-Optionen sind in der [Customization Documentation](/guide-customizations-and-configuration.html) beschrieben.

Optionen, die im Code gesetzt werden, gehören in das Objekt, das an `window.FastCommentsUI` übergeben wird. Optionen, die keinen Code erfordern, können in der [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) gesetzt werden.

## Dunkle Hintergründe

Das Widget erkennt einen dunklen Seitenhintergrund und wechselt zu hellem Text. Wenn die Erkennung nicht zum Design der Website passt, setzen Sie `hasDarkBackground` im Code. Siehe [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Benutzerdefiniertes CSS

Das Widget wird innerhalb eines iframes gerendert, daher gelten die CSS-Dateien der Neocities-Website nicht für es. Fügen Sie Stile für das Widget unter `Custom CSS` in der Widget Customization UI hinzu oder übergeben Sie sie mit der Option `customCSS`. Siehe [Custom Styling](/guide-customizations-and-configuration.html#custom-css).

Um die Standardstile des Widgets zu entfernen und es von einer leeren Basis aus zu gestalten, siehe [Disabling All Default Styles](/guide-customizations-and-configuration.html#no-styles).