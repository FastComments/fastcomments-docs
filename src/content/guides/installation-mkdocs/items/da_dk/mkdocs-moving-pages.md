Kommentatråden på en side identificeres ved dens [urlId](/guide-customizations-and-configuration.html#url-id), som skabelonerne i denne guide genererer fra sidens sti. Ændring af en sides titel eller sitets domæne påvirker ikke dens tråd.

Stien ændres, når du omdøber eller flytter Markdown-filen, eller når du ændrer `use_directory_urls`-indstillingen. Siden indlæser derefter en ny, tom tråd. De eksisterende kommentarer bevares under den tidligere sti.

For at bevare tråden, når du flytter en side, skal du sætte `comments_id` i front matter for den flyttede side til dens tidligere sti:

[inline-code-attrs-start title = 'Front Matter for en Flyttet Side'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Værdien skal matche den tidligere `urlId` nøjagtigt, inklusive de indledende og afsluttende skråstreger. For en side genereret fra `docs/guide/install.md` er værdien `/guide/install/`. Hvis `use_directory_urls` er `false`, er værdien `/guide/install.html`.

`comments_id` er en egenskab defineret af skabelonerne i denne guide og er ikke en MkDocs-indstilling. To sider med samme `comments_id` viser samme tråd.