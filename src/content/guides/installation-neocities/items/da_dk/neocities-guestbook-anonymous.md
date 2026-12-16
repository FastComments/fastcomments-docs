Som standard beder widgetten den besøgende om en e-mailadresse før den første kommentar. For en gæstebog kan dette slås fra, så besøgende kun skriver under med et navn.

1. Åbn [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) og opret en tilpasningsregel.
2. Indtast `guestbook` i feltet `URL ID`. Reglen gælder derefter kun for widgetten, hvis `urlId` er `guestbook`. Lad feltet stå tomt for at anvende reglen på alle sider.
3. Under `Anonymization` skal du aktivere `Allow Anonymous Comments`. E-mailfeltet bliver valgfrit.
4. For at fjerne e-mailfeltet skal du også aktivere `Hide Email Inputs`.
5. Gem reglen.

Disse indstillinger gemmes i FastComments-kontoen og er ikke en del af koden på siden.

Relaterede indstillinger er beskrevet i [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) og [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).