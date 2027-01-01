De pagina die de record toont, moet de component importeren en de waarden van de record eraan doorgeven. In dit voorbeeld heeft de pagina een blogpost geladen in een variabele genaamd `post`:

[inline-code-attrs-start title = 'Comments op een blogpostpagina'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In de JSX van de pagina, na de post-inhoud:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

De variabelenaam, de veldnamen en het pad zijn afhankelijk van jouw project. Als het project de `@` import-alias niet definieert, gebruik dan een relatief pad naar de component.

#### Waarden

- `urlId` identificeert de commentaardraad. Gebruik een waarde die niet verandert, zoals het database-ID van de record. Als in plaats daarvan de slug wordt gebruikt, start het wijzigen van de slug een nieuwe draad. Zie [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` wordt gebruikt in notificatie-e-mails en moderatielinks. Gebruik het adres van de gepubliceerde app, zodat links in e-mails niet naar de Lovable-preview verwijzen.
- `pageTitle` wordt samen met de draad opgeslagen voor gebruik in moderatietools.

Op een pagina die geen record toont, gebruik je een vaste waarde voor `urlId`, zoals `urlId="about"`. Elke pagina die een eigen draad moet hebben, heeft een andere waarde nodig.

Wanneer een bezoeker van de ene post naar de andere gaat zonder een volledige paginalading, verandert de `urlId`-prop en laadt de widget de draad van de nieuwe post. Dit vereist `fastcomments-react` 4.1.4 of later. Om een oudere versie bij te werken, vraag je Lovable in de projectchat om `fastcomments-react` bij te werken naar de nieuwste versie.

De preview en de gepubliceerde app gebruiken dezelfde `urlId`-waarden, dus reacties die in de preview zijn geplaatst verschijnen ook in de gepubliceerde app.