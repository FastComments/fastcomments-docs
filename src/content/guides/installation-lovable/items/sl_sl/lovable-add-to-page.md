Stran, ki prikazuje zapis, mora uvoziti komponento in ji posredovati vrednosti zapisa. V tem primeru je stran naložila objavo v spremenljivko z imenom `post`:

[inline-code-attrs-start title = 'Komentarji na strani objave na blogu'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// V JSX strani, po vsebini objave:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Ime spremenljivke, imena polj in pot so odvisni od vašega projekta. Če projekt ne definira uvoznega aliasa `@`, uporabite relativno pot do komponente.

#### Vrednosti

- `urlId` identificira niti komentarjev. Uporabite vrednost, ki se ne spreminja, na primer ID zapisa v podatkovni zbirki. Če namesto tega uporabite slug, sprememba sluga začne novo nit. Glejte [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` se uporablja v e-poštnih obvestilih in povezavah za moderiranje. Uporabite naslov objavljene aplikacije, da povezave v e-pošti ne kažejo na predogled Lovable.
- `pageTitle` se shrani skupaj z nito za uporabo v orodjih za moderiranje.

Na strani, ki ne prikazuje zapisa, uporabite fiksno vrednost za `urlId`, na primer `urlId="about"`. Vsaka stran, ki naj ima svojo nit, potrebuje drugačno vrednost.

Ko obiskovalec preide z ene objave na drugo brez polnega nalaganja strani, se spremeni prop `urlId` in pripomoček naloži nit nove objave. To zahteva `fastcomments-react` 4.1.4 ali novejšo različico. Za posodobitev starejše različice prosite Lovable v projektnem klepetu, naj posodobi `fastcomments-react` na najnovejšo različico.

Predogled in objavljena aplikacija uporabljata iste vrednosti `urlId`, zato se komentarji, objavljeni v predogledu, pojavijo tudi v objavljeni aplikaciji.