Utwórz szablon zawierający tylko kod widżetu, aby różne typy stron mogły z niego korzystać. W projekcie utworzonym za pomocą `wagtail start mysite` szablony ogólnoprojektowe znajdują się w `mysite/templates/`. Utwórz plik `mysite/templates/includes/fastcomments.html` o następującej zawartości:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Zamień `demo` na swój identyfikator najemcy (tenant ID), który jest widoczny we [fragmencie kodu na Twoim koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Jeśli Twoje konto FastComments znajduje się w regionie UE, wczytaj skrypt z `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodaj `region: 'eu'` do obiektu konfiguracyjnego.

#### Wartości w szablonie

- `page.pk` to identyfikator strony. Jest używany jako [urlId](/guide-customizations-and-configuration.html#url-id), który identyfikuje wątek komentarzy. Wątek pozostaje przypisany do strony, gdy zmienia się jej slug.
- `fullpageurl` zwraca bezwzględny adres URL strony. FastComments używa go w e-mailach z powiadomieniami oraz w linkach do moderacji.
- `page.title` jest zapisywany wraz z wątkiem i wykorzystywany w narzędziach moderacji.

Filtr `stringformat:"s"` zwraca identyfikator bez formatowania liczb. Przy włączonej opcji `USE_THOUSAND_SEPARATOR` w Django, `{{ page.pk }}` może zostać wyrenderowane jako `1,234`, co zmieniłoby tożsamość wątku. Filtr `escapejs` escapuje cudzysłowy i inne znaki, dzięki czemu tytuł lub adres URL nie mogą zepsuć ciągu znaków w JavaScripcie.

#### Nazwa hosta witryny

Wagtail buduje bezwzględny adres URL na podstawie pól `Hostname` i `Port` rekordu witryny, który edytuje się w panelu administracyjnym Wagtail w sekcji `Settings` → `Sites`. Nowy projekt Wagtail ma rekord witryny z nazwą hosta `localhost`. Ustaw nazwę hosta na swoją domenę, a port na `443`, jeśli witryna korzysta z HTTPS. Przy innym porcie Wagtail generuje adresy URL zaczynające się od `http://`.

Wagtail nie zwraca adresu URL dla strony, która nie należy do żadnego rekordu witryny. W takim przypadku szablon pomija `url`.

#### Podglądy

Wagtail ustawia `request.is_preview` na true, gdy redaktor wyświetla podgląd strony, a szablon nie renderuje wtedy widżetu. Nowa strona, która nie została jeszcze zapisana, nie ma jeszcze identyfikatora, więc jej podgląd nie ma wątku do wczytania. Aby sprawdzić widżet, użyj opublikowanej strony.