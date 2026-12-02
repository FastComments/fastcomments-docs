Dudas retningslinjer for brugerdefineret kode anbefaler at oprette en backup af siden, før du tilføjer brugerdefineret kode, og at teste koden på en separat testside først.

Dudas preview kører over HTTPS. FastComments-koden indlæser sit script over HTTPS, så den er kompatibel med preview og editoren.

For at forhåndsvise en side uden for editorens iframe skal du ændre editor-linket til følgende form, hvor `xxxxx` er side-id'et fra dit editor-link:

[inline-code-attrs-start title = 'Duda Preview URL'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Kommentartråde identificeres via sidens URL. En tråd, der oprettes fra en preview-URL, er adskilt fra tråden på den publicerede side, så tjek det endelige resultat på den publicerede side.

Duda Support hjælper ikke med fejlfinding af brugerdefineret kode. Ved problemer med kommentar-widgetten kan du kontakte FastComments support.