Pole typu Boolean w typie treści pozwala redaktorom wyłączać komentarze dla poszczególnych wpisów. Frontend odczytuje to pole i renderuje widżet tylko wtedy, gdy komentarze są włączone.

#### Dodanie pola w kreatorze typów treści

Kreator typów treści (Content-Type Builder) jest dostępny tylko wtedy, gdy Strapi działa w trybie deweloperskim.

1. Otwórz kreator typów treści i wybierz typ kolekcji, na przykład Article.
2. Kliknij Add another field i wybierz Boolean.
3. Wpisz `commentsEnabled` jako nazwę. W ustawieniach zaawansowanych ustaw wartość domyślną na `true`.
4. Kliknij Finish, a następnie kliknij Save.

Kreator typów treści zapisuje pole w pliku `schema.json` typu treści, na przykład `src/api/article/content-types/article/schema.json`. Atrybut można również dodać bezpośrednio do tego pliku:

[inline-code-attrs-start title = 'Atrybut w schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Sprawdzenie pola we frontendzie

REST API zwraca to pole wraz z pozostałymi polami wpisu. Na stronie Next.js z Kroku 2 renderuj komponent `FastComments` tylko wtedy, gdy pole nie ma wartości `false`:

[inline-code-attrs-start title = 'Renderowanie warunkowe'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Jeśli jesteś zalogowany do FastComments, powyższy fragment kodu zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Warunek używa `!== false`, dzięki czemu wpisy bez wartości tego pola, na przykład wpisy utworzone przed dodaniem pola, nadal wyświetlają komentarze.

Ukrycie widżetu nie usuwa istniejących komentarzy wpisu. Zostaną one ponownie wyświetlone, gdy pole zostanie ustawione z powrotem na `true`.