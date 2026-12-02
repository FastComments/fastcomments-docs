Każdy wpis w Contentful ma unikalny identyfikator we właściwości `sys.id`. Właściwości `sys` w Contentful nie można edytować, więc identyfikator pozostaje ten sam, gdy redaktor zmienia slug, tytuł lub inne pole wpisu. Przekazanie `sys.id` do FastComments jako `urlId` sprawia, że wątek komentarzy wpisu pozostaje powiązany z wpisem, nawet gdy zmieni się jego slug lub struktura adresów URL witryny.

Przykłady w tym przewodniku korzystają z biblioteki JavaScript dla Contentful, `contentful`, która działa w Node.js i w przeglądarce:

[inline-code-attrs-start title = 'Instalacja biblioteki Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Poniższy moduł tworzy klienta Content Delivery API i wyszukuje wpis na blogu po jego slug. Zakłada, że istnieje typ treści o identyfikatorze `blogPost` z polem `slug`. Identyfikator space oraz token dostępu do Content Delivery API są odczytywane ze zmiennych środowiskowych.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` zwraca kolekcję, której tablica `items` zawiera pasujące wpisy. Każdy wpis ma obiekt `sys`, który zawiera identyfikator, oraz obiekt `fields` z wartościami pól typu treści. Dla wpisu zwróconego powyżej identyfikatorem wątku komentarzy jest `entry.sys.id`, na przykład `5PeGS2SoZGSa4GuiQsigQu`.

Wymagania Content Delivery API dotyczące tego zapytania:

- `content_type` jest wymagane zawsze, gdy zapytanie filtruje po `fields`.
- Filtr równości `'fields.slug': slug` nie działa na polach typu long text (typ API `Text`). Pole slug musi być polem krótkiego tekstu (typ API `Symbol`).