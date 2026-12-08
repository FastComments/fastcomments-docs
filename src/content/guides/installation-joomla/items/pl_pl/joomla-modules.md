Pakiet instaluje cztery typy modułów. Joomla nie umieszcza ich na żadnej stronie, dopóki tego nie zrobisz.

| Moduł | Opis |
|---|---|
| **FastComments - Widget** | Komentarze, czat na żywo, czat współpracy lub czat obrazkowy na dowolnej stronie. |
| **FastComments - Recent Comments** | Najnowsze komentarze w całej witrynie. |
| **FastComments - Recent Discussions** | Strony z najnowszą aktywnością dyskusji. |
| **FastComments - Top Pages** | Twoje strony z największą liczbą komentarzy. |

## Dodawanie modułu

1. Przejdź do `Content > Site Modules` i kliknij `New`.
2. Wybierz jeden z modułów `FastComments - ...`.
3. Wybierz pozycję szablonu, np. pasek boczny.
4. Użyj **Menu Assignment** i **Access**, aby wybrać strony, na których moduł się wyświetla, oraz kto go widzi.
5. Zapisz.

Moduły korzystają z Tenant ID, regionu i ustawień SSO wtyczki. Recent Comments, Recent Discussions i Top Pages mogą ustawiać własne Tenant ID, a Recent Comments i Recent Discussions określają liczbę wyświetlanych elementów (od 1 do 50). Zakładka Advanced zawiera opcje Layout, Module Class i Caching znane z modułów systemowych.

<div class="screenshot white-bg">
    <div class="title">Recent Comments w pasku bocznym</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments w pasku bocznym" />
</div>

## Moduł Widget

<div class="screenshot white-bg">
    <div class="title">Moduł Widget skonfigurowany jako czat na żywo dla całej witryny</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Moduł Widget skonfigurowany jako czat na żywo dla całej witryny" />
</div>

| Ustawienie | Opis |
|---|---|
| **Widget** | Komentarze, Czat na żywo, Czat współpracy, Czat współpracy + Komentarze lub Czat obrazkowy. |
| **Thread Identifier** | Puste pole daje każdej stronie własny wątek: strona artykułu używa wątku artykułu, pozostałe strony używają swojego adresu URL. Wartość sprawia, że wszystkie strony, na których wyświetla się moduł, współdzielą ten wątek, np. `site-chat` dla czatu na żywo w całej witrynie. |
| **Content Selector** | Dla Czatu współpracy i Czatu obrazkowego: selektor CSS elementu, do którego należy się podpiąć. |

Moduł Widget umieszcza FastComments na stronach, których nie obejmuje wtyczka, takich jak strony kontaktowe, strony kategorii i komponenty zewnętrzne. Na stronie artykułu może dodać inny widget do wątku artykułu, np. czat na żywo obok komentarzy wtyczki. Nie powtarza widgetu, który strona już wyświetla dla tego samego wątku, więc moduł Comments na artykule, gdzie wtyczka pokazuje komentarze, nie renderuje niczego.