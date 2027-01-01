Napravite predložak koji sadrži samo kod widgeta, tako da ga nekoliko vrsta stranica može koristiti. U projektu stvorenom s `wagtail start mysite`, predlošci cijelog projekta nalaze se u `mysite/templates/`. Napravite `mysite/templates/includes/fastcomments.html` sa sljedećim sadržajem:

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

Zamijenite `demo` svojim ID-om stanara (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako je vaš FastComments račun u EU regiji, učitajte skriptu s `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracijski objekt.

#### Vrijednosti u predlošku

- `page.pk` je ID stranice. Koristi se kao [urlId](/guide-customizations-and-configuration.html#url-id), koji identificira nit komentara. Nit ostaje povezana sa stranicom kada se njezin slug promijeni.
- `fullpageurl` ispisuje apsolutni URL stranice. FastComments ga koristi u e-pošti s obavijestima i u poveznicama za moderaciju.
- `page.title` se sprema s niti za upotrebu u alatima za moderaciju.

Filter `stringformat:"s"` ispisuje ID bez formatiranja brojeva. Kada je omogućena Django postavka `USE_THOUSAND_SEPARATOR`, `{{ page.pk }}` može se prikazati kao `1,234`, što bi promijenilo identitet niti. Filter `escapejs` izbjegava navodnike i druge znakove tako da naslov ili URL ne mogu pokvariti JavaScript niz.

#### Naziv hosta stranice

Wagtail gradi apsolutni URL iz `Hostname` i `Port` zapisa stranice (site), koji se uređuje u Wagtail administraciji pod `Settings` → `Sites`. Novi Wagtail projekt ima zapis stranice s nazivom hosta `localhost`. Postavite naziv hosta na svoju domenu, a port na `443` ako stranica koristi HTTPS. S bilo kojim drugim portom, Wagtail generira URL-ove koji počinju s `http://`.

Wagtail ne vraća URL za stranicu koja ne pripada nijednom zapisu stranice. Predložak u tom slučaju izostavlja `url`.

#### Pretpregledi

Wagtail postavlja `request.is_preview` na true kada urednik pregledava stranicu u pretpregledu, a predložak ne ispisuje widget u pretpregledima. Nova stranica koja još nije spremljena nema ID, pa njezin pretpregled nema nit za učitavanje. Za provjeru widgeta koristite objavljenu stranicu.