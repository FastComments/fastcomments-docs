Logično polje na tipu dokumenta omogoča urednikom, da izklopijo komentarje za posamezne dokumente. Frontend prebere polje in upodobi pripomoček (widget) le, ko so komentarji omogočeni.

#### Dodajanje polja v shemo

Dodajte polje `commentsEnabled` v shemo tipa dokumenta v vašem projektu Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // obstoječa polja, kot sta title in slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` nastavi polje na `true` pri dokumentih, ustvarjenih v Studiu po dodajanju polja. Obstoječi dokumenti ne vsebujejo ključa `commentsEnabled`, dokler ga urednik ne nastavi, GROQ pa za manjkajoči ključ vrne `null`.

#### Preverjanje polja v frontendu

Dodajte polje v GROQ projekcijo:

[inline-code-attrs-start title = 'GROQ poizvedba'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Na strani Next.js iz 2. koraka upodobite komponento `FastComments` le, ko polje ni `false`:

[inline-code-attrs-start title = 'Pogojno upodabljanje'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika (tenant ID). Sicer zamenjajte `demo` z vašim ID-jem najemnika.

Preverjanje uporablja `!== false`, tako da dokumenti brez vrednosti za polje še vedno prikazujejo komentarje. Če želite namesto tega skriti komentarje pri dokumentih brez vrednosti, uporabite `post.commentsEnabled === true`.

Skritje pripomočka ne izbriše obstoječih komentarjev dokumenta. Ti se znova prikažejo, ko je polje spet nastavljeno na `true`.