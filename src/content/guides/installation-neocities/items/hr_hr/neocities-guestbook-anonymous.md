Prema zadanim postavkama, widget od posjetitelja traži adresu e-pošte prije prvog komentara. Za knjigu gostiju to se može isključiti kako bi posjetitelji potpisivali samo imenom.

1. Otvorite [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) i stvorite pravilo prilagodbe.
2. U polje `URL ID` unesite `guestbook`. Pravilo se tada primjenjuje samo na widget čiji je `urlId` `guestbook`. Ostavite polje prazno da se pravilo primijeni na svaku stranicu.
3. Pod `Anonymization` omogućite `Allow Anonymous Comments`. Polje za e-poštu postaje neobavezno.
4. Da biste uklonili polje za e-poštu, omogućite i `Hide Email Inputs`.
5. Spremite pravilo.

Ove se postavke pohranjuju u FastComments računu i nisu dio koda na stranici.

Povezane postavke opisane su u [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) i [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).