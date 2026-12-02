Pole typu boolean w typie dokumentu pozwala redaktorom wyłączać komentarze dla poszczególnych dokumentów. Frontend odczytuje to pole i renderuje widżet tylko wtedy, gdy komentarze są włączone.

#### Dodanie pola do schematu

Dodaj pole `commentsEnabled` do schematu typu dokumentu w swoim projekcie Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // istniejące pola, takie jak title i slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` ustawia pole na `true` w dokumentach utworzonych w Studio po dodaniu pola. Istniejące dokumenty nie zawierają klucza `commentsEnabled`, dopóki redaktor nie ustawi tego pola, a GROQ zwraca `null` dla brakującego klucza.

#### Sprawdzenie pola we frontendzie

Dodaj pole do projekcji GROQ:

[inline-code-attrs-start title = 'Zapytanie GROQ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Na stronie Next.js z Kroku 2 renderuj komponent `FastComments` tylko wtedy, gdy pole nie ma wartości `false`:

[inline-code-attrs-start title = 'Renderowanie warunkowe'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

Jeśli jesteś zalogowany do FastComments, powyższy fragment kodu zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Sprawdzenie używa `!== false`, dzięki czemu dokumenty bez wartości tego pola nadal wyświetlają komentarze. Aby zamiast tego ukryć komentarze w dokumentach bez wartości, użyj `post.commentsEnabled === true`.

Ukrycie widżetu nie usuwa istniejących komentarzy dokumentu. Zostaną one ponownie wyświetlone, gdy pole zostanie ustawione z powrotem na `true`.