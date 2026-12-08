Il plugin aggiunge una scheda **FastComments** all'editor degli articoli nel pannello di amministrazione e nel front end.

<div class="screenshot white-bg">
    <div class="title">Scheda FastComments nell'editor degli articoli</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="Scheda FastComments nell'editor degli articoli" />
</div>

| Impostazione | Descrizione |
|---|---|
| **Comments** | **Use plugin settings** applica le regole di categoria del plugin. **Show** e **Hide** le sovrascrivono per questo articolo. |
| **Thread Identifier** | Se vuoto, viene usato `joomla-article-<id>`. Imposta un valore per utilizzare un thread diverso. |

Un Thread Identifier personalizzato ha due usi:

- **Mantenere un thread importato.** Se i commenti sono stati importati da un altro sistema con un identificatore diverso, ad esempio il vecchio URL dell'articolo, inserisci quell'identificatore per mostrare i commenti importati nell'articolo.
- **Condividere un thread tra più articoli.** Gli articoli con lo stesso identificatore mostrano gli stessi commenti. Quando uno di essi viene eliminato, la sincronizzazione delle pagine lascia il thread condiviso al suo posto.