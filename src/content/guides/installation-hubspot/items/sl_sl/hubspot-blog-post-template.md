Kodirana predloga objave na blogu (datoteka predloge, označena z `templateType: blog_post`), lahko upodobi pripomoček s HubL. Ta metoda nastavi `urlId` na ID objave, ki ostane enak, ko se spremeni URL-slug objave.

Ustvarjanje in urejanje predlog v upravitelju oblikovanja zahteva dovoljenje Orodja za oblikovanje v HubSpot.

1. V svojem HubSpot računu pojdite na `Content` > `Design Manager`. Če vaš račun prikazuje meni `More`, pojdite na `More` > `Content` > `Design Manager`.
2. V iskalniku kliknite predlogo objave na blogu, ki jo uporablja vaš blog. Predloga je prikazana v urejevalniku kode.
3. Poiščite blok, ki izpisuje modul komentarjev HubSpot. V HubSpotovi privzeti temi izgleda takole:

[inline-code-attrs-start title = 'Modul komentarjev HubSpot v predlogi objave na blogu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

4. Zamenjajte ta blok z spodnjim odsekom kode. Če predloga nima bloka s komentarji, dodajte odsek za elementom, ki izpisuje `content.post_body`.

[inline-code-attrs-start title = 'Odsek kode za predlogo objave na blogu HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

5. Uporabite spustni meni `Preview` za preverjanje predloge, nato kliknite `Publish changes`.

Zamenjajte `demo` z ID-jem svojega najemnika, ki je prikazan v [odseku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Odsek kode uporablja naslednje HubL spremenljivke:

- `content.id`: enolični ID objave na blogu. Uporablja se kot [urlId](/guide-customizations-and-configuration.html#url-id), tako da ima vsaka objava svojo nit.
- `content.absolute_url`: celoten URL objave. FastComments ga uporablja za povezavo do objave iz e-poštnih obvestil in strani za moderiranje.
- `content.name`: naslov objave, shranjen z nito za uporabo v orodjih za moderiranje.

Filter `escape_js` ubeži vrednosti, tako da narekovaji v naslovu ali URL-ju ne pokvarijo niza JavaScript.

Če predloga objave na blogu pripada temi, ki je ni mogoče neposredno urejati, na primer temi, nameščeni iz HubSpot tržnice, HubSpotova [dokumentacija o podrejenih temah](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) opisuje, kako ustvariti podrejeno temo in preglasiti predloge nadrejene teme. Število podrejenih tem, ki jih lahko ima račun, je odvisno od njegove HubSpot naročnine.