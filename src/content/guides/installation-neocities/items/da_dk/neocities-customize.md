Styling- og widgetindstillinger er beskrevet i [Customization Documentation](/guide-customizations-and-configuration.html).

Indstillinger, der sættes i kode, placeres i objektet, der sendes til `window.FastCommentsUI`. Indstillinger, der ikke kræver kode, kan sættes i [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget).

## Mørk baggrund

Widgetten registrerer en mørk sidebaggrund og skifter til lys tekst. Hvis registreringen ikke matcher sitets design, sæt `hasDarkBackground` i koden. Se [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Brugerdefineret CSS

Widgetten renderes inde i en iframe, så Neocities-sittets CSS-filer gælder ikke for den. Tilføj styles til widgetten under `Custom CSS` i Widget Customization UI, eller send dem med indstillingen `customCSS`. Se [Custom Styling](/guide-customizations-and-configuration.html#custom-css).

For at fjerne widgettens standardstyles og style den fra en tom base, se [Disabling All Default Styles](/guide-customizations-and-configuration.html#no-styles).