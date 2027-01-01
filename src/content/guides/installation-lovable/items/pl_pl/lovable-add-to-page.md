Strona wyświetlająca rekord powinna zaimportować komponent i przekazać mu wartości rekordu. W tym przykładzie strona załadowała wpis na blogu do zmiennej o nazwie `post`:

[inline-code-attrs-start title = 'Komentarze na stronie wpisu na blogu'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// W JSX strony, po treści wpisu:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Nazwa zmiennej, nazwy pól i ścieżka zależą od Twojego projektu. Jeśli projekt nie definiuje aliasu importu `@`, użyj ścieżki względnej do komponentu.

#### Wartości

- `urlId` identyfikuje wątek komentarzy. Użyj wartości, która się nie zmienia, na przykład identyfikatora rekordu w bazie danych. Jeśli zamiast tego używany jest slug, zmiana sluga rozpoczyna nowy wątek. Zobacz [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` jest używany w e-mailach z powiadomieniami i linkach do moderacji. Użyj adresu opublikowanej aplikacji, aby linki w e-mailach nie wskazywały na podgląd Lovable.
- `pageTitle` jest przechowywany wraz z wątkiem do wykorzystania w narzędziach moderacji.

Na stronie, która nie wyświetla rekordu, użyj stałej wartości dla `urlId`, na przykład `urlId="about"`. Każda strona, która ma mieć własny wątek, potrzebuje innej wartości.

Gdy odwiedzający przechodzi z jednego wpisu do innego bez pełnego przeładowania strony, prop `urlId` się zmienia i widżet ładuje wątek nowego wpisu. Wymaga to `fastcomments-react` w wersji 4.1.4 lub nowszej. Aby zaktualizować starszą wersję, poproś Lovable w czacie projektu o zaktualizowanie `fastcomments-react` do najnowszej wersji.

Podgląd i opublikowana aplikacja używają tych samych wartości `urlId`, więc komentarze dodane w podglądzie pojawiają się również w opublikowanej aplikacji.