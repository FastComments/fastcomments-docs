Ustvarite predlogo, ki vsebuje samo kodo pripomočka (widget), tako da jo lahko uporablja več vrst strani. V projektu, ustvarjenem z `wagtail start mysite`, so predloge projekta v mapi `mysite/templates/`. Ustvarite datoteko `mysite/templates/includes/fastcomments.html` z naslednjo vsebino:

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

Zamenjajte `demo` z ID-jem vašega najemnika (tenant ID), ki je prikazan v [odlomku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Če je vaš FastComments račun v regiji EU, naložite skripto iz `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in v konfiguracijski objekt dodajte `region: 'eu'`.

#### Vrednosti v predlogi

- `page.pk` je ID strani. Uporablja se kot [urlId](/guide-customizations-and-configuration.html#url-id), ki identificira nit komentarjev. Nit ostane povezana s stranjo, tudi ko se njen slug spremeni.
- `fullpageurl` izpiše absolutni URL strani. FastComments ga uporablja v obvestilnih e-poštnih sporočilih in povezavah za moderiranje.
- `page.title` se shrani skupaj z nito za uporabo v orodjih za moderiranje.

Filter `stringformat:"s"` izpiše ID brez oblikovanja števil. Če je v Django omogočena nastavitev `USE_THOUSAND_SEPARATOR`, se `{{ page.pk }}` lahko izpiše kot `1,234`, kar bi spremenilo identiteto niti. Filter `escapejs` uredi narekovaje in druge znake, tako da naslov ali URL ne more pokvariti niza JavaScript.

#### Ime gostitelja spletnega mesta

Wagtail zgradi absolutni URL iz polj `Hostname` in `Port` zapisa spletnega mesta, ki se ureja v Wagtail administraciji pod `Settings` → `Sites`. Nov projekt Wagtail ima zapis spletnega mesta z imenom gostitelja `localhost`. Nastavite ime gostitelja na svojo domeno, vrata pa na `443`, če spletno mesto uporablja HTTPS. Pri katerih koli drugih vratih Wagtail ustvari URL-je, ki se začnejo z `http://`.

Wagtail ne vrne URL-ja za stran, ki ne pripada nobenemu zapisu spletnega mesta. V tem primeru predloga izpusti `url`.

#### Predogledi

Wagtail nastavi `request.is_preview` na true, ko urejevalnik predogleda stran, predloga pa v predogledih ne izpiše pripomočka. Nova stran, ki še ni bila shranjena, še nima ID-ja, zato njen predogled nima niti za nalaganje. Za preverjanje pripomočka uporabite objavljeno stran.