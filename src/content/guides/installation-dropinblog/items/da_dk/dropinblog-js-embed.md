Smart Snippet fungerer på sider, der tilføjer DropInBlog med dets JS embed, `Blog Script` og `Blog Container` fra `Code & Layout` i DropInBlog. Det er den anbefalede metode, fordi DropInBlog placerer kommentarsektionen direkte efter indlæggets indhold.

En side, der bruger JS embed, kan i stedet tilføje FastComments-koden til sin egen side, ved siden af DropInBlog-koden. Brug dette, når kommentarsektionen skal placeres uden for blogcontaineren, for eksempel i en del af sidelayoutet, som DropInBlog ikke renderer. Brug ikke begge metoder, da kommentarsektionen ellers tilføjes to gange.

DropInBlog viser indlægslisten og hvert indlæg på samme side og åbner et indlæg ved at tilføje `?p=` og indlæggets slug til adressen. Følgende kode indlæser kun kommentarsektionen, når adressen indeholder `?p=`, så indlægslisten og kategorisiderne viser ikke en. Hvis bloggen bruger DropInBlog's SEO Supercharger til rene indlægs-URL'er, indeholder adresserne ikke `?p=`, så brug Smart Snippet i stedet.

Indsæt koden i blogsidens HTML, direkte efter `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS Embed Med FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Den første linje er `Blog Container`, som allerede er på siden. Lad `Blog Script` fra DropInBlog blive, hvor det er.

Med denne metode vises kommentarsektionen under alt, hvad DropInBlog renderer for indlægget, inklusive `Back to Blog`-linket og de relaterede indlæg. For at vise den direkte efter indlæggets indhold, brug Smart Snippet.