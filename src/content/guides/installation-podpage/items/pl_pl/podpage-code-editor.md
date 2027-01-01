Edytor wizualny Podpage może przepisywać ręcznie napisany kod HTML podczas zapisywania strony. Podpage opisuje widok źródłowy `<>` jako odpowiedni do osadzeń i małych fragmentów kodu, oraz udostępnia edytor kodu dla stron, na których HTML musi pozostać dokładnie taki, jak został napisany.

Jeśli widżet przestaje się pojawiać po edycji strony, edytor wizualny mógł zmienić kod FastComments. Aby temu zapobiec, przełącz stronę na edytor kodu:

1. W panelu Podpage przejdź do `Pages`, otwórz stronę niestandardową i kliknij `Edit Page`.
2. Kliknij `Switch to the code editor` u góry edytora. Podpage zapisuje stronę i otwiera ją ponownie w edytorze kodu.
3. Sprawdź, czy kod FastComments jest kompletny, a jeśli nie, wklej go ponownie.
4. Kliknij `Save`.

Przełączenie z powrotem na edytor wizualny może spowodować, że przy pierwszym zapisaniu strony przepisze on lub usunie części kodu HTML strony.

#### Strony Canvas

Strona niestandardowa z ustawionym `Page Style` na `Canvas` nie ma kolumny z treścią, więc widżet wypełnia pełną szerokość strony. Strony Podpage ładują Bootstrap 4, więc widżetowi można nadać standardową szerokość treści, umieszczając kod FastComments wewnątrz elementu z klasą `container`:

[inline-code-attrs-start title = 'Kontener dla strony Canvas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Wklej tutaj kod FastComments -->
</div>
[inline-code-end]