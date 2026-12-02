Skripte se učitavaju kada se Hexo pokrene. Ako je `hexo server` već pokrenut, zaustavite ga i pokrenite ponovno kako bi učitao `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Pokreni lokalni poslužitelj'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Otvorite objavu na `http://localhost:4000/` kako biste provjerili pojavljuje li se widget za komentare ispod sadržaja objave.

Kada se widget pojavi kako se očekuje, generirajte i postavite site svojim uobičajenim postupkom, na primjer:

[inline-code-attrs-start title = 'Generiraj i postavi'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` uklanja datoteku predmemorije i prethodno generirane datoteke, tako da se sve objave regeneriraju s novom skriptom.