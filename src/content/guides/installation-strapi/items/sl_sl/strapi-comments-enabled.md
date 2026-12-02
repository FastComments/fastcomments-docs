Logično (Boolean) polje na vrsti vsebine omogoča urednikom, da za posamezne vnose izklopijo komentarje. Frontend prebere polje in upodobi pripomoček (widget) le, kadar so komentarji omogočeni.

#### Dodajanje polja v Content-Type Builder

Content-Type Builder je na voljo le, ko Strapi deluje v razvojnem načinu.

1. Odprite Content-Type Builder in izberite vrsto zbirke, na primer Article.
2. Kliknite Add another field in izberite Boolean.
3. Vnesite `commentsEnabled` kot ime. V naprednih nastavitvah nastavite privzeto vrednost na `true`.
4. Kliknite Finish, nato pa kliknite Save.

Content-Type Builder zapiše polje v datoteko `schema.json` vrste vsebine, na primer `src/api/article/content-types/article/schema.json`. Atribut je mogoče dodati tudi neposredno v to datoteko:

[inline-code-attrs-start title = 'Atribut v schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Preverjanje polja v frontendu

REST API vrne polje skupaj z ostalimi polji vnosa. V Next.js strani iz 2. koraka upodobite komponento `FastComments` le, kadar polje ni `false`:

[inline-code-attrs-start title = 'Pogojno upodabljanje'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Če ste prijavljeni v FastComments, zgornji izrezek vsebuje vaš tenant ID. V nasprotnem primeru zamenjajte `demo` s svojim tenant ID.

Preverjanje uporablja `!== false`, tako da vnosi brez vrednosti za to polje, na primer vnosi, ustvarjeni pred dodajanjem polja, še vedno prikazujejo komentarje.

Skritje pripomočka ne izbriše obstoječih komentarjev vnosa. Ti se znova prikažejo, ko je polje spet nastavljeno na `true`.