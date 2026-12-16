Ten sam kod można wkleić bez zmian na każdą stronę, która ma zawierać komentarze. Każda strona otrzymuje własny wątek komentarzy, identyfikowany przez adres strony.

Neocities serwuje plik HTML bez rozszerzenia `.html` i przekierowuje `/about.html` na `/about`. Strona ma więc jeden adres i jeden wątek.

Neocities nie ma szablonów stron, więc kod jest dodawany do każdego pliku HTML osobno. Witryna zbudowana za pomocą generatora stron statycznych i przesłana na Neocities może umieścić kod raz w pliku layoutu generatora.

## Zachowanie wątku po zmianie nazwy pliku

Zmiana nazwy lub przeniesienie pliku zmienia adres strony. Strona wyświetla wtedy nowy, pusty wątek, a istniejące komentarze pozostają przypisane do starego adresu.

Aby komentarze pozostały przypisane do strony niezależnie od nazwy pliku, ustaw stały `urlId`:

[inline-code-attrs-start title = 'Kod FastComments dla Neocities ze stałym urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Użyj innego `urlId` na każdej stronie. Strony używające tego samego `urlId` wyświetlają ten sam wątek. Szczegóły znajdziesz w [Jak komentarze są powiązane ze stronami i artykułami](/guide-customizations-and-configuration.html#url-id).