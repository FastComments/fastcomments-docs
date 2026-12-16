Per impostazione predefinita, il widget chiede al visitatore un indirizzo email prima del primo commento. Per un guestbook, questa opzione può essere disattivata in modo che i visitatori firmino solo con un nome.

1. Apri la [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) e crea una regola di personalizzazione.
2. Inserisci `guestbook` nel campo `URL ID`. La regola si applica quindi solo al widget il cui `urlId` è `guestbook`. Lascia il campo vuoto per applicare la regola a tutte le pagine.
3. In `Anonymization`, attiva `Allow Anonymous Comments`. Il campo email diventa opzionale.
4. Per rimuovere il campo email, attiva anche `Hide Email Inputs`.
5. Salva la regola.

Queste impostazioni sono memorizzate nell'account FastComments e non fanno parte del codice nella pagina.

Le impostazioni correlate sono descritte in [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) e [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).