W Strapi 5 dokument grupuje wersje roboczą i opublikowaną wpisu dla każdego języka, a REST API identyfikuje dokument po jego `documentId`. Użycie `documentId` jako identyfikatora wątku FastComments sprawia, że komentarze pozostają przypisane do wpisu nawet po zmianie jego sluga, tytułu lub adresu URL.

Frontend zazwyczaj wczytuje wpis po jego slugu. Przykłady w tym przewodniku używają typu kolekcji z mnogim API ID `articles` oraz pola `slug`. Zastąp je nazwami własnego typu treści i pola.

[inline-code-attrs-start title = 'Znajdowanie wpisu po slugu'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Odpowiedź zawiera pasujące wpisy w tablicy `data`. Każdy wpis zawiera swój `documentId`:

[inline-code-attrs-start title = 'Odpowiedź'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Użyj `data[0].documentId` jako identyfikatora wątku. Nie używaj liczbowego `id`: w Strapi 5 różni się ono między wersjami językowymi tego samego dokumentu.

#### Dostęp do REST API

Typy treści są domyślnie prywatne. Aby umożliwić frontendowi odczyt wpisów, wykonaj jedną z następujących czynności:

- W panelu administracyjnym otwórz Users & Permissions plugin > Roles, edytuj rolę Public, włącz akcję `find` dla typu treści i kliknij Save.
- Utwórz token Read-only w Settings > Global settings > API Tokens i wysyłaj go w nagłówku `Authorization: Bearer <token>`. Wysyłaj token wyłącznie z kodu po stronie serwera, aby nie był ujawniany przeglądarkom.

#### Opublikowana treść i wersje językowe

REST API zwraca opublikowaną wersję dokumentów, chyba że żądanie ustawia `status=draft`. `documentId` jest taki sam dla wersji roboczej i opublikowanej.

Wszystkie wersje językowe dokumentu współdzielą jeden `documentId`, więc każda wersja językowa wpisu wyświetla ten sam wątek komentarzy. Aby zachować osobny wątek dla każdej wersji językowej, połącz obie wartości, na przykład `documentId + '-' + locale`.

#### Strapi 4

W Strapi 4 odpowiedź REST API nie zawiera `documentId`. Każdy wpis ma liczbowe `id`, a jego pola są zagnieżdżone pod `attributes`. Użyj `data[0].id` jako identyfikatora wątku i odczytuj pola z `data[0].attributes`.