Il thread dei commenti è identificato dall'ID della pagina Wagtail, quindi il thread segue il record della pagina.

- Spostare una pagina, o cambiarne lo slug, ne mantiene l'ID. La pagina conserva i suoi commenti.
- Copiare una pagina crea una nuova pagina con un nuovo ID. La copia inizia con un thread vuoto, e la pagina originale conserva i suoi commenti.
- Un alias di una pagina è una pagina separata con il proprio ID. Ha il proprio thread.

#### Pagine Tradotte

In Wagtail, ogni traduzione di una pagina è una pagina separata con il proprio ID. Per impostazione predefinita, ogni traduzione ha quindi il proprio thread di commenti.

Le traduzioni della stessa pagina condividono lo stesso valore `translation_key`, un UUID. Il modulo `simple_translation` di Wagtail mantiene questo valore quando copia una pagina in un'altra lingua. Per mostrare un unico thread di commenti su tutte le traduzioni di una pagina, usa la chiave di traduzione come `urlId` in `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Un Thread per Tutte le Traduzioni'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail assegna a una pagina un nuovo `translation_key` quando la pagina viene copiata nell'esploratore di pagine, quindi una copia ha comunque il proprio thread.

Scegli il valore prima che il sito abbia commenti. Cambiare `urlId` su un sito live fa sì che ogni pagina carichi un thread diverso, e i commenti nei thread esistenti non vengono più mostrati.