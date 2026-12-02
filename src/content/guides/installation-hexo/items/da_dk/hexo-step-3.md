Scripts indlæses, når Hexo starter. Hvis `hexo server` allerede kører, så stop den og start den igen, så den indlæser `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Start den lokale server'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Åbn et opslag på `http://localhost:4000/` for at kontrollere, at kommentar-widgetten vises under opslagets indhold.

Når widgetten vises som forventet, kan du generere og deploye sitet med din sædvanlige arbejdsgang, for eksempel:

[inline-code-attrs-start title = 'Generér og deploy'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` fjerner cache-filen og de tidligere genererede filer, så alle opslag genskabes med det nye script.