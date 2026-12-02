Skrypty są ładowane przy starcie Hexo. Jeśli `hexo server` jest już uruchomiony, zatrzymaj go i uruchom ponownie, aby załadował `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Uruchom serwer lokalny'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Otwórz post pod adresem `http://localhost:4000/`, aby sprawdzić, czy widżet komentarzy pojawia się pod treścią posta.

Gdy widżet pojawi się zgodnie z oczekiwaniami, wygeneruj i wdróż witrynę przy użyciu swojego zwykłego przepływu pracy, na przykład:

[inline-code-attrs-start title = 'Generowanie i wdrażanie'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` usuwa plik cache i wcześniej wygenerowane pliki, dzięki czemu wszystkie posty są generowane ponownie z nowym skryptem.