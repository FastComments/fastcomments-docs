Kommentargruppen identificeres via Wagtail-sidens ID, så gruppen følger sideoptegnelsen.

- Flytning af en side eller ændring af dens slug bevarer ID'et. Siden beholder sine kommentarer.
- Kopiering af en side opretter en ny side med et nyt ID. Kopien starter med en tom tråd, og den oprindelige side beholder sine kommentarer.
- Et alias for en side er en separat side med sit eget ID. Den har sin egen tråd.

#### Oversatte sider

I Wagtail er hver oversættelse af en side en separat side med sit eget ID. Som standard har hver oversættelse derfor sin egen kommentartråd.

Oversættelser af samme side deler samme `translation_key`-værdi, en UUID. Wagtails `simple_translation`-modul bevarer denne værdi, når den kopierer en side til et andet sprog. For at vise én kommentartråd på alle oversættelser af en side skal du bruge oversættelsesnøglen som `urlId` i `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Én tråd for alle oversættelser'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail giver en side en ny `translation_key`, når siden kopieres i sideoversigten, så en kopi stadig har sin egen tråd.

Vælg værdien, før siden har kommentarer. Ændring af `urlId` på et live-site får hver side til at indlæse en anden tråd, og kommentarer i de eksisterende tråde vises ikke længere.