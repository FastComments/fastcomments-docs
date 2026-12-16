Den samme kode kan indsættes uændret på hver side, der skal have kommentarer. Hver side får sin egen kommentartråd, identificeret ved sidens adresse.

Neocities serverer en HTML-fil uden `.html`-endelsen og omdirigerer `/about.html` til `/about`. En side har derfor én adresse og én tråd.

Neocities har ikke sidemaler, så koden tilføjes til hver HTML-fil separat. Et websted, der er bygget med en statisk site-generator og uploadet til Neocities, kan placere koden én gang i generatorens layoutfil.

## Bevar en tråd, når en fil omdøbes

Omdøbning eller flytning af en fil ændrer sidens adresse. Siden viser derefter en ny, tom tråd, og de eksisterende kommentarer forbliver knyttet til den gamle adresse.

For at holde kommentarerne knyttet til en side uanset filnavnet, skal du angive en fast `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments-kode med en fast urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Brug en anden `urlId` på hver side. Sider, der bruger samme `urlId`, viser samme tråd. Se [Hvordan kommentarer knyttes til sider og artikler](/guide-customizations-and-configuration.html#url-id) for detaljer.