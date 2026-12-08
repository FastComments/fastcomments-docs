Wtyczka dodaje zakładkę **FastComments** w edytorze artykułów w panelu administracyjnym oraz na stronie frontowej.

<div class="screenshot white-bg">
    <div class="title">Zakładka FastComments w edytorze artykułów</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="Zakładka FastComments w edytorze artykułów" />
</div>

| Ustawienie | Opis |
|---|---|
| **Comments** | **Use plugin settings** stosuje reguły kategorii zdefiniowane w ustawieniach wtyczki. **Show** i **Hide** nadpisują je dla tego artykułu. |
| **Thread Identifier** | Puste pole używa `joomla-article-<id>`. Ustaw wartość, aby użyć innego wątku. |

Niestandardowy Thread Identifier ma dwa zastosowania:

- **Zachowanie zaimportowanego wątku.** Jeśli komentarze zostały zaimportowane z innego systemu pod innym identyfikatorem, na przykład starym adresem URL artykułu, wpisz ten identyfikator, aby wyświetlić zaimportowane komentarze w artykule.
- **Współdzielenie wątku między artykułami.** Artykuły z tym samym identyfikatorem wyświetlają te same komentarze. Gdy jeden z nich zostanie usunięty, synchronizacja stron pozostawia wspólny wątek na miejscu.