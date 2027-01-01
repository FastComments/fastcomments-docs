Stranica koja prikazuje zapis treba uvesti komponentu i proslijediti joj vrijednosti zapisa. U ovom primjeru, stranica je učitala objavu na blogu u varijablu pod nazivom `post`:

[inline-code-attrs-start title = 'Komentari na stranici objave na blogu'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Naziv varijable, nazivi polja i putanja ovise o vašem projektu. Ako projekt ne definira `@` alias za uvoz, koristite relativnu putanju do komponente.

#### Vrijednosti

- `urlId` identificira nit komentara. Koristite vrijednost koja se ne mijenja, poput ID-a zapisa iz baze podataka. Ako se umjesto toga koristi slug, promjena sluga pokreće novu nit. Pogledajte [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` se koristi u e-porukama s obavijestima i linkovima za moderaciju. Koristite adresu objavljene aplikacije, kako linkovi u e-porukama ne bi upućivali na Lovable pregled.
- `pageTitle` se pohranjuje s niti za upotrebu u alatima za moderaciju.

Na stranici koja ne prikazuje zapis, koristite fiksnu vrijednost za `urlId`, npr. `urlId="about"`. Svaka stranica koja treba imati vlastitu nit treba drugačiju vrijednost.

Kada posjetitelj prelazi s jedne objave na drugu bez potpunog ponovnog učitavanja stranice, `urlId` prop se mijenja i widget učitava nit nove objave. To zahtijeva `fastcomments-react` 4.1.4 ili noviji. Za ažuriranje starije verzije, zatražite od Lovable u razgovoru projekta da ažurira `fastcomments-react` na najnoviju verziju.

Pregled i objavljena aplikacija koriste iste `urlId` vrijednosti, pa se komentari objavljeni u pregledu pojavljuju i u objavljenoj aplikaciji.