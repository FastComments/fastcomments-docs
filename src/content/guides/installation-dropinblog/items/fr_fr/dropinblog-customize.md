Les options de style et de widget sont décrites dans la [Documentation de personnalisation](/guide-customizations-and-configuration.html).

Les options définies dans le code vont dans l'objet à l'intérieur de `window.fcConfigs` dans le Smart Snippet, à côté de `tenantId`. Les options qui ne nécessitent pas de code peuvent être définies dans l'[Interface de personnalisation du widget](https://fastcomments.com/auth/my-account/customize-widget), sans modifier le snippet.

## Fonds sombres

Le widget détecte un fond de page sombre et passe en texte clair. Si la détection ne correspond pas au design du blog, définissez `hasDarkBackground` dans le code. Voir [Prise en charge des fonds sombres](/guide-customizations-and-configuration.html#has-dark-background).

## CSS personnalisé

Le widget est rendu dans une iframe, donc les paramètres de design du blog dans DropInBlog et le CSS de votre site web ne s'y appliquent pas. Ajoutez les styles du widget sous `Custom CSS` dans l'interface de personnalisation du widget, ou passez-les avec l'option `customCSS`. Voir [Style personnalisé](/guide-customizations-and-configuration.html#custom-css).