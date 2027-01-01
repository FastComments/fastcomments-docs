Stranica koja prikazuje zapis treba da uveze komponentu i prosledi joj vrednosti zapisa. U ovom primeru, stranica je učitala blog objavu u promenljivu pod nazivom `post`:

[inline-code-attrs-start title = 'Komentari na stranici blog objave'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Naziv promenljive, nazivi polja i putanja zavise od vašeg projekta. Ako projekat ne definiše `@` alias za uvoz, koristite relativnu putanju do komponente.

#### Vrednosti

- `urlId` identifikuje nit komentara. Koristite vrednost koja se ne menja, kao što je ID zapisa u bazi podataka. Ako se umesto toga koristi slug, promena slug-a započinje novu nit. Pogledajte [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` se koristi u e-mailovima sa obaveštenjima i linkovima za moderaciju. Koristite adresu objavljene aplikacije, kako linkovi u e-mailovima ne bi ukazivali na Lovable pregled.
- `pageTitle` se čuva sa niti radi korišćenja u alatima za moderaciju.

Na stranici koja ne prikazuje zapis, koristite fiksnu vrednost za `urlId`, na primer `urlId="about"`. Svaka stranica koja treba da ima svoju nit treba da ima drugačiju vrednost.

Kada posetilac prelazi sa jedne objave na drugu bez punog učitavanja stranice, `urlId` prop se menja i vidžet učitava nit nove objave. Ovo zahteva `fastcomments-react` 4.1.4 ili noviji. Da biste ažurirali stariju verziju, zatražite od Lovable-a u projektnom ćaskanju da ažurira `fastcomments-react` na najnoviju verziju.

Pregled i objavljena aplikacija koriste iste `urlId` vrednosti, tako da se komentari objavljeni u pregledu pojavljuju i u objavljenoj aplikaciji.