De styling en het gedrag van de widget kunnen worden aangepast aan uw site, zowel op de FastComments widget-aanpassingspagina als door opties toe te voegen aan het configuratieobject in de snippet.

Zie de [Aanpassingsdocumentatie](/guide-customizations-and-configuration.html) voor de beschikbare opties.

Om ingelogde Craft-gebruikers weer te geven als auteurs van reacties, gebruikt u [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). De SSO-verificatiehash is een HMAC-SHA256-hash die wordt berekend met uw FastComments API-geheim, dus deze moet worden gegenereerd in server-side PHP-code en worden doorgegeven aan de template. Bereken deze niet in browser-JavaScript en stel het API-geheim niet bloot in de output van een template.