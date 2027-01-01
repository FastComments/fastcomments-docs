Nit komentarjev je identificirana z ID-jem strani Wagtail, zato nit sledi zapisu strani.

- Premik strani ali sprememba njenega slug-a ohrani njen ID. Stran obdrži svoje komentarje.
- Kopiranje strani ustvari novo stran z novim ID-jem. Kopija se začne s prazno nitjo, izvirna stran pa obdrži svoje komentarje.
- Alias strani je ločena stran z lastnim ID-jem. Ima svojo nit.

#### Prevedene strani

V Wagtailu je vsak prevod strani ločena stran z lastnim ID-jem. Privzeto ima zato vsak prevod svojo nit komentarjev.

Prevodi iste strani si delijo isto vrednost `translation_key`, UUID. Wagtailov modul `simple_translation` ohrani to vrednost, ko kopira stran v drug jezik. Če želite prikazati eno nit komentarjev na vseh prevodih strani, uporabite prevajalni ključ kot `urlId` v `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Ena nit za vse prevode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail dodeli strani nov `translation_key`, ko je stran kopirana v raziskovalcu strani, zato kopija še vedno ima svojo nit.

Izberite vrednost, preden ima spletno mesto komentarje. Sprememba `urlId` na živem spletnem mestu povzroči, da vsaka stran pri nalaganju prikaže drugo nit, komentarji v obstoječih nitih pa niso več prikazani.