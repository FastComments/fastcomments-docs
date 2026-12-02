Booleova polja na tipu sadržaja omogućuju urednicima isključivanje komentara za pojedinačne unose. Frontend čita polje i renderira widget samo kada su komentari omogućeni.

#### Dodavanje polja u Content-Type Builderu

Content-Type Builder dostupan je samo kada Strapi radi u razvojnom (development) načinu.

1. Otvorite Content-Type Builder i odaberite tip kolekcije, na primjer Article.
2. Kliknite Add another field i odaberite Boolean.
3. Unesite `commentsEnabled` kao naziv. U naprednim postavkama postavite zadanu vrijednost na `true`.
4. Kliknite Finish, a zatim Save.

Content-Type Builder zapisuje polje u datoteku `schema.json` tipa sadržaja, na primjer `src/api/article/content-types/article/schema.json`. Atribut se može dodati i izravno u tu datoteku:

[inline-code-attrs-start title = 'Atribut u schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Provjera polja u frontendu

REST API vraća polje zajedno s ostalim poljima unosa. U Next.js stranici iz koraka 2 renderirajte komponentu `FastComments` samo kada polje nije `false`:

[inline-code-attrs-start title = 'Uvjetno renderiranje'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. U suprotnom, zamijenite `demo` svojim tenant ID-om.

Provjera koristi `!== false` kako bi unosi bez vrijednosti za to polje, na primjer unosi stvoreni prije dodavanja polja, i dalje prikazivali komentare.

Sakrivanje widgeta ne briše postojeće komentare unosa. Oni se ponovno prikazuju kada se polje postavi natrag na `true`.