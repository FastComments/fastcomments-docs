Denne guide tilføjer FastComments live kommentar-widget til artiklerne på et websted bygget med Pelican.

Pelican genererer statiske sider og gemmer ikke kommentarer. Dets standardtema, `notmyidea`, har indbygget understøttelse af Disqus. Hvis dit websted bruger det, se [Fjern Disqus-kommentarer](#pelican-remove-disqus).

Metoden i denne guide bruger Pelicans `THEME_TEMPLATES_OVERRIDES`-indstilling til at udvide temaets artikelskabelon fra en mappe i dit projekt. Det installerede tema redigeres ikke, så ændringen bevares, når temaet opdateres.

Denne guide kræver en FastComments-konto. [Du kan oprette en konto her.](https://fastcomments.com/auth/tenant-signup?packageId=flex)