Siden, der viser posten, skal importere komponenten og give den postens værdier. I dette eksempel har siden indlæst et blogindlæg i en variabel ved navn `post`:

[inline-code-attrs-start title = 'Kommentarer på en blogindlægsside'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Variabelnavnet, feltnavnene og stien afhænger af dit projekt. Hvis projektet ikke definerer `@`-import-aliasset, skal du bruge en relativ sti til komponenten.

#### Værdier

- `urlId` identificerer kommentartråden. Brug en værdi, der ikke ændrer sig, f.eks. postens database-ID. Hvis slug'en bruges i stedet, starter en ændring af slug'en en ny tråd. Se [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` bruges i notifikations-e-mails og moderationslinks. Brug adressen på den publicerede app, så links i e-mails ikke peger på Lovable-preview'en.
- `pageTitle` gemmes sammen med tråden til brug i moderationsværktøjer.

På en side, der ikke viser en post, skal du bruge en fast værdi for `urlId`, f.eks. `urlId="about"`. Hver side, der skal have sin egen tråd, skal have en anden værdi.

Når en besøgende bevæger sig fra ét indlæg til et andet uden en fuld sideindlæsning, ændres `urlId`-prop'en, og widget'en indlæser det nye indlægs tråd. Dette kræver `fastcomments-react` 4.1.4 eller nyere. For at opdatere en ældre version kan du bede Lovable i projektchatten om at opdatere `fastcomments-react` til den nyeste version.

Preview'en og den publicerede app bruger de samme `urlId`-værdier, så kommentarer skrevet i preview'en vises også i den publicerede app.