L'editor visivo di Podpage può riscrivere l'HTML scritto a mano quando una pagina viene salvata. Podpage descrive la vista sorgente `<>` come adatta a embed e piccoli snippet, e fornisce un editor di codice per le pagine in cui l'HTML deve rimanere esattamente come scritto.

Se il widget smette di apparire dopo la modifica della pagina, l'editor visivo potrebbe aver modificato il codice di FastComments. Per evitare questo problema, passa la pagina all'editor di codice:

1. Nella dashboard di Podpage, vai su `Pages`, apri la pagina personalizzata e clicca su `Edit Page`.
2. Clicca su `Switch to the code editor` in cima all'editor. Podpage salva la pagina e la riapre nell'editor di codice.
3. Verifica che il codice di FastComments sia completo e, in caso contrario, incollalo di nuovo.
4. Clicca su `Save`.

Tornare all'editor visivo può causarne la riscrittura o la rimozione di parti dell'HTML della pagina al primo salvataggio della pagina.

#### Pagine Canvas

Una pagina personalizzata con `Page Style` impostato su `Canvas` non ha una colonna di contenuto, quindi il widget occupa l'intera larghezza della pagina. Le pagine di Podpage caricano Bootstrap 4, quindi al widget può essere data la larghezza standard del contenuto inserendo il codice di FastComments all'interno di un elemento con la classe `container`:

[inline-code-attrs-start title = 'Contenitore per una pagina Canvas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Incolla qui il codice di FastComments -->
</div>
[inline-code-end]