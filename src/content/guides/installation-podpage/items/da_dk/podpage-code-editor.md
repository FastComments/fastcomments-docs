Podpages visuelle editor kan omskrive håndskrevet HTML, når en side gemmes. Podpage beskriver `<>`-kildevisningen som velegnet til embeds og små kodestykker og tilbyder en kodeeditor til sider, hvor HTML'en skal forblive præcis som skrevet.

Hvis widgetten holder op med at blive vist, efter siden er redigeret, kan den visuelle editor have ændret FastComments-koden. For at forhindre dette, skift siden til kodeeditoren:

1. I Podpage-dashboardet, gå til `Pages`, åbn den brugerdefinerede side, og klik på `Edit Page`.
2. Klik på `Switch to the code editor` øverst i editoren. Podpage gemmer siden og genåbner den i kodeeditoren.
3. Kontrollér, at FastComments-koden er komplet, og indsæt den igen, hvis den ikke er.
4. Klik på `Save`.

At skifte tilbage til den visuelle editor kan få den til at omskrive eller fjerne dele af sidens HTML, første gang siden gemmes.

#### Canvas-sider

En brugerdefineret side med `Page Style` sat til `Canvas` har ingen indholdskolonne, så widgetten fylder hele sidens bredde. Podpage-sider indlæser Bootstrap 4, så widgetten kan få standardindholdsbredden ved at placere FastComments-koden inde i et element med klassen `container`:

[inline-code-attrs-start title = 'Container til en Canvas-side'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Indsæt FastComments-koden her -->
</div>
[inline-code-end]