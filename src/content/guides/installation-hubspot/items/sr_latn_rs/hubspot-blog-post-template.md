Šablon kodirane objave na blogu (fajl šablona označen sa `templateType: blog_post`) može da renderuje vidžet pomoću HubL-a. Ovaj metod postavlja `urlId` na ID objave, koji ostaje isti kada se promeni URL slug objave.

Za kreiranje i uređivanje šablona u design manager-u potrebna je dozvola Design tools u HubSpot-u.

1. U svom HubSpot nalogu idite na `Content` > `Design Manager`. Ako vaš nalog prikazuje meni `More`, idite na `More` > `Content` > `Design Manager`.
2. U pretraživaču kliknite na šablon objave na blogu koji koristi vaš blog. Šablon se prikazuje u code editor-u.
3. Pronađite blok koji prikazuje HubSpot comments modul. U HubSpot-ovom boilerplate theme-u izgleda ovako:

[inline-code-attrs-start title = 'HubSpot Comments modul u šablonu objave na blogu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

4. Zamenite taj blok isječkom ispod. Ako šablon nema blok za komentare, dodajte isječak nakon elementa koji prikazuje `content.post_body`.

[inline-code-attrs-start title = 'Isječak za HubSpot šablon objave na blogu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

5. Koristite padajući meni `Preview` da biste proverili šablon, a zatim kliknite na `Publish changes`.

Zamenite `demo` svojim tenant ID-om, koji je prikazan u [code isječku u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).

Isječak koristi sledeće HubL promenljive:

- `content.id`: jedinstveni ID objave na blogu. Koristi se kao [urlId](/guide-customizations-and-configuration.html#url-id), tako da svaka objava ima svoju nit.
- `content.absolute_url`: puni URL objave. FastComments ga koristi za povezivanje sa objavom iz emailova sa notifikacijama i stranice za moderaciju.
- `content.name`: naslov objave, čuva se sa niti radi korišćenja u alatima za moderaciju.

Filter `escape_js` escapuje vrednosti tako da navodnici u naslovu ili URL-u ne prekidaju JavaScript string.

Ako šablon objave na blogu pripada theme-u koji se ne može direktno uređivati, kao što je theme instaliran sa HubSpot marketplace-a, HubSpot-ova [dokumentacija o child themes](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) opisuje kako da kreirate child theme i zamenite šablone nadređenog theme-a. Broj child themes koje jedan nalog može da ima zavisi od njegove HubSpot pretplate.