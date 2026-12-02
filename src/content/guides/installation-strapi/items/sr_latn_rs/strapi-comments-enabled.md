Polje tipa Boolean na tipu sadržaja omogućava urednicima da isključe komentare za pojedinačne unose. Frontend čita to polje i prikazuje vidžet samo kada su komentari omogućeni.

#### Dodavanje polja u Content-Type Builder-u

Content-Type Builder je dostupan samo kada Strapi radi u development režimu.

1. Otvorite Content-Type Builder i izaberite tip kolekcije, na primer Article.
2. Kliknite na Add another field i izaberite Boolean.
3. Unesite `commentsEnabled` kao naziv. U naprednim podešavanjima postavite podrazumevanu vrednost na `true`.
4. Kliknite na Finish, a zatim na Save.

Content-Type Builder upisuje polje u `schema.json` datoteku tipa sadržaja, na primer `src/api/article/content-types/article/schema.json`. Atribut se može dodati i direktno u tu datoteku:

[inline-code-attrs-start title = 'Atribut u schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Provera polja na frontendu

REST API vraća to polje zajedno sa ostalim poljima unosa. U Next.js stranici iz Koraka 2, prikažite `FastComments` komponentu samo kada polje nije `false`:

[inline-code-attrs-start title = 'Uslovno prikazivanje'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Provera koristi `!== false` tako da unosi bez vrednosti za to polje, na primer unosi kreirani pre nego što je polje dodato, i dalje prikazuju komentare.

Sakrivanje vidžeta ne briše postojeće komentare unosa. Oni se ponovo prikazuju kada se polje vrati na `true`.