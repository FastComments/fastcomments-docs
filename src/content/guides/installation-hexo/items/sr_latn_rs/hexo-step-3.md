Skripte se učitavaju kada se Hexo pokrene. Ako je `hexo server` već pokrenut, zaustavite ga i pokrenite ponovo kako bi učitao `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Pokreni lokalni server'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Otvorite objavu na `http://localhost:4000/` da proverite da li se vidžet za komentare pojavljuje ispod sadržaja objave.

Kada se vidžet pojavi kako se očekuje, generišite i objavite sajt svojim uobičajenim tokom rada, na primer:

[inline-code-attrs-start title = 'Generiši i objavi'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` uklanja fajl keša i prethodno generisane fajlove, tako da se sve objave regenerišu sa novom skriptom.