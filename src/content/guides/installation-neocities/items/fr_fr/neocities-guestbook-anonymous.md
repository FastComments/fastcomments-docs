Par défaut, le widget demande une adresse e-mail au visiteur avant le premier commentaire. Pour un livre d'or, cela peut être désactivé afin que les visiteurs signent avec un simple nom.

1. Ouvrez l'[interface de personnalisation du widget](https://fastcomments.com/auth/my-account/customize-widget) et créez une règle de personnalisation.
2. Saisissez `guestbook` dans le champ `URL ID`. La règle s'applique alors uniquement au widget dont le `urlId` est `guestbook`. Laissez le champ vide pour appliquer la règle à toutes les pages.
3. Sous `Anonymization`, activez `Allow Anonymous Comments`. Le champ e-mail devient facultatif.
4. Pour supprimer le champ e-mail, activez également `Hide Email Inputs`.
5. Enregistrez la règle.

Ces paramètres sont stockés dans le compte FastComments et ne font pas partie du code de la page.

Les paramètres associés sont décrits dans [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) et [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).