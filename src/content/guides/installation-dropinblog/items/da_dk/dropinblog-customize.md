Styling- og widgetindstillinger er beskrevet i [Customization Documentation](/guide-customizations-and-configuration.html).

Indstillinger, der sættes i kode, placeres i objektet inde i `window.fcConfigs` i Smart Snippet, ved siden af `tenantId`. Indstillinger, der ikke kræver kode, kan sættes i [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget), uden at redigere snippet'en.

## Mørke baggrunde

Widget'en registrerer en mørk sidebaggrund og skifter til lys tekst. Hvis registreringen ikke matcher bloggens design, så sæt `hasDarkBackground` i koden. Se [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Brugerdefineret CSS

Widget'en renderes inde i en iframe, så blogdesignindstillingerne i DropInBlog og dit websteds CSS gælder ikke for den. Tilføj styles til widget'en under `Custom CSS` i Widget Customization UI, eller send dem med `customCSS`-indstillingen. Se [Custom Styling](/guide-customizations-and-configuration.html#custom-css).