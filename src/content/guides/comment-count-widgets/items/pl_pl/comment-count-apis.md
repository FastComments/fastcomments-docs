Istnieje kilka endpointów do pobierania liczby komentarzy, w zależności od tego, czego potrzebujesz i czy chcesz pobrać je z przeglądarki, serwera, czy za pomocą
API SDK.

## Publiczne liczniki komentarzy

Publiczne liczniki komentarzy możesz pobrać za pomocą powyższych widgetów lub API, z których korzystają. Te API pozostają niezmienione od 2019 roku i
nigdy się nie zmienią.

[inline-code-attrs-start title = 'Endpoint pojedynczego licznika'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Zwróci to strukturę typu:

[inline-code-attrs-start title = 'Odpowiedź endpointu pojedynczego licznika'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

Właściwość `postfix` jest zawsze dołączana.

[inline-code-attrs-start title = 'Endpoint zbiorczego licznika'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Zwróci to strukturę typu:

[inline-code-attrs-start title = 'Odpowiedź endpointu zbiorczego licznika'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

Obiekt `counts` jest wypełniany tylko dla stron, które mają liczniki, więc brak `urlId` w `counts` należy traktować jako zero komentarzy. Każdy klucz w `counts` to `urlId` dokładnie w takiej formie, w jakiej go wysłałeś. Mapa `translations` jest zawsze obecna, ponieważ jest używana przez widget.

W jednym wywołaniu możesz zażądać maksymalnie 2 000 `urlIds`. Żądania z większą liczbą zwracają `422` z kodem `too-many-ids`. Aby pobrać liczniki dla większej liczby stron, podziel je na kilka wywołań.

Endpoint zbiorczy to najlepszy sposób na wyświetlenie liczników dla listy stron, takiej jak indeks artykułów lub strona kategorii. Jedno wywołanie obejmuje całą listę, zarówno z przeglądarki, jak i z serwera. Nie jest potrzebny klucz API.

### Kredyty

Każde wywołanie publicznych endpointów licznika zużywa jeden Small Widget Credit i żadnych kredytów API. Wywołanie zbiorcze zużywa jeden kredyt niezależnie od liczby zawartych `urlIds`, więc pobranie liczników dla listy 50 artykułów w jednym wywołaniu zbiorczym kosztuje 1 kredyt zamiast 50.

### Zachowanie publicznych endpointów / cache

Publiczne endpointy mają mechanizm cache o czasie życia 60 sekund, aby obsłużyć skoki ruchu. Wewnętrznie jest to cache LRU w pamięci, per wątek, na serwerze,
więc możesz zauważyć, że liczniki lekko się zmieniają (chwilowo rosną, a potem spadają), gdy użytkownicy dodają dużo komentarzy.

Publiczne endpointy zawsze zwracają *całkowitą* liczbę komentarzy, a nie liczbę komentarzy głównych.

### API / SDK po stronie serwera

Sposobem na pobranie komentarzy z serwera jest wywołanie [Pages API](/guide-api.html#page-structure) i pobranie obiektu strony, który zawiera całkowitą liczbę komentarzy
i liczbę komentarzy głównych. Oferujemy SDK, które pozwalają wywołać to API bez ręcznego konstruowania żądania API i zapewniają typowane wartości zwracane.

`GET /api/v1/pages/by-url-id` zwraca pojedynczą stronę. `GET /api/v1/pages` zwraca wszystkie strony na Twoim koncie w jednej odpowiedzi, bez paginacji, więc na stronie z
wieloma stronami jest przeznaczone do sporadycznej pełnej synchronizacji, a nie do wyświetlania liczników. Aby wyświetlić liczniki dla wielu stron jednocześnie, użyj powyższego endpointu zbiorczego licznika.