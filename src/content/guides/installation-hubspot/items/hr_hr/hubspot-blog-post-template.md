Predložak blog objave s kodom (datoteka predloška označena s `templateType: blog_post`) može renderirati widget pomoću HubL-a. Ova metoda postavlja `urlId` na ID objave, koji ostaje isti kada se URL slug objave promijeni.

Stvaranje i uređivanje predložaka u design manageru zahtijeva dozvolu Design tools u HubSpotu.

1. U svom HubSpot računu idite na `Content` > `Design Manager`. Ako vaš račun prikazuje izbornik `More`, idite na `More` > `Content` > `Design Manager`.
2. U pretraživaču kliknite predložak blog objave koji koristi vaš blog. Predložak se prikazuje u uređivaču koda.
3. Pronađite blok koji ispisuje HubSpot modul komentara. U HubSpotovoj boilerplate temi izgleda ovako:

[inline-code-attrs-start title = 'HubSpot modul komentara u predlošku blog objave'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Zamijenite taj blok isječkom u nastavku. Ako predložak nema blok komentara, dodajte isječak nakon elementa koji ispisuje `content.post_body`.

[inline-code-attrs-start title = 'Isječak HubSpot predloška blog objave'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Koristite padajući izbornik `Preview` za provjeru predloška, a zatim kliknite `Publish changes`.

Zamijenite `demo` svojim ID-om klijenta (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Isječak koristi sljedeće HubL varijable:

- `content.id`: jedinstveni ID blog objave. Koristi se kao [urlId](/guide-customizations-and-configuration.html#url-id), tako da svaka objava ima svoju vlastitu nit.
- `content.absolute_url`: puni URL objave. FastComments ga koristi za povezivanje na objavu iz e-poruka s obavijestima i stranice za moderaciju.
- `content.name`: naslov objave, pohranjuje se s niti radi korištenja u alatima za moderaciju.

Filter `escape_js` izbjegava (escape) vrijednosti tako da navodnici u naslovu ili URL-u ne pokvare JavaScript niz.

Ako predložak blog objave pripada temi koja se ne može izravno uređivati, poput teme instalirane s HubSpot marketplacea, HubSpotova [dokumentacija o podređenim temama](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) opisuje kako stvoriti podređenu temu (child theme) i nadjačati predloške nadređene teme. Broj podređenih tema koje račun može imati ovisi o njegovoj HubSpot pretplati.