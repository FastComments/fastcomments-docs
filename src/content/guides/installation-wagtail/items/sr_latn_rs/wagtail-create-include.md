Napravite šablon koji sadrži samo kod vidžeta, tako da ga nekoliko tipova stranica može koristiti. U projektu kreiranom sa `wagtail start mysite`, šabloni na nivou projekta se nalaze u `mysite/templates/`. Napravite `mysite/templates/includes/fastcomments.html` sa sledećim sadržajem:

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

Zamenite `demo` svojim tenant ID-om, koji je prikazan u [code snippet-u u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako je vaš FastComments nalog u EU regionu, učitajte skriptu sa `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracioni objekat.

#### Vrednosti u šablonu

- `page.pk` je ID stranice. Koristi se kao [urlId](/guide-customizations-and-configuration.html#url-id), koji identifikuje nit komentara. Nit ostaje vezana za stranicu kada se njen slug promeni.
- `fullpageurl` ispisuje apsolutni URL stranice. FastComments ga koristi u emailovima sa obaveštenjima i linkovima za moderaciju.
- `page.title` se čuva zajedno sa niti radi korišćenja u alatima za moderaciju.

Filter `stringformat:"s"` ispisuje ID bez formatiranja brojeva. Kada je Django podešavanje `USE_THOUSAND_SEPARATOR` omogućeno, `{{ page.pk }}` može da se prikaže kao `1,234`, što bi promenilo identitet niti. Filter `escapejs` escapuje navodnike i druge znakove tako da naslov ili URL ne mogu da prekinu JavaScript string.

#### Hostname sajta

Wagtail gradi apsolutni URL iz `Hostname` i `Port` zapisa sajta, koji se uređuje u Wagtail adminu pod `Settings` → `Sites`. Novi Wagtail projekat ima zapis sajta sa hostname-om `localhost`. Postavite hostname na svoj domen, a port na `443` ako sajt koristi HTTPS. Sa bilo kojim drugim portom, Wagtail generiše URL-ove koji počinju sa `http://`.

Wagtail ne vraća URL za stranicu koja ne pripada nijednom zapisu sajta. Šablon u tom slučaju izostavlja `url`.

#### Pregledi

Wagtail postavlja `request.is_preview` na true kada urednik pregleda stranicu, i šablon ne ispisuje vidžet u pregledima. Nova stranica koja još nije sačuvana nema ID, tako da njen pregled nema nit za učitavanje. Koristite objavljenu stranicu da proverite vidžet.