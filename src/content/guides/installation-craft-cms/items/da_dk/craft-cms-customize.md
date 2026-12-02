Widgetens styling og adfærd kan ændres, så den matcher dit websted, enten på FastComments widget-tilpasningssiden eller ved at tilføje indstillinger til konfigurationsobjektet i snippet-koden.

Se [Tilpasningsdokumentationen](/guide-customizations-and-configuration.html) for de tilgængelige indstillinger.

For at vise indloggede Craft-brugere som kommentarforfattere skal du bruge [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). SSO-verifikationshashen er en HMAC-SHA256-hash, der beregnes med din FastComments API-hemmelighed, så den skal genereres i server-side PHP-kode og sendes til skabelonen. Beregn den ikke i browser-JavaScript, og afslør ikke API-hemmeligheden i en skabelons output.