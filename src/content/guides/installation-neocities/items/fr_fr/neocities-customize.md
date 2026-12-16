Les options de style et du widget sont décrites dans la [Documentation de personnalisation](/guide-customizations-and-configuration.html).

Les options définies dans le code vont dans l'objet passé à `window.FastCommentsUI`. Les options ne nécessitant pas de code peuvent être définies dans l'[Interface de personnalisation du widget](https://fastcomments.com/auth/my-account/customize-widget).

## Fonds sombres

Le widget détecte un fond de page sombre et passe en texte clair. Si la détection ne correspond pas au design du site, définissez `hasDarkBackground` dans le code. Voir [Prise en charge des fonds sombres](/guide-customizations-and-configuration.html#has-dark-background).

## CSS personnalisé

Le widget est rendu dans une iframe, les fichiers CSS du site Neocities ne s'appliquent donc pas à lui. Ajoutez les styles du widget sous `Custom CSS` dans l'interface de personnalisation du widget, ou passez-les avec l'option `customCSS`. Voir [Style personnalisé](/guide-customizations-and-configuration.html#custom-css).

Pour supprimer les styles par défaut du widget et le styliser à partir d'une base vide, voir [Désactivation de tous les styles par défaut](/guide-customizations-and-configuration.html#no-styles).