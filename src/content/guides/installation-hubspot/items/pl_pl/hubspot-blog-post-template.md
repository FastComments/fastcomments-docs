Szablon wpisu na blogu z kodem (plik szablonu z adnotacją `templateType: blog_post`) może renderować widżet za pomocą HubL. Ta metoda ustawia `urlId` na ID wpisu, które pozostaje takie samo, gdy zmienia się slug URL wpisu.

Tworzenie i edytowanie szablonów w design manager wymaga uprawnienia Design tools w HubSpot.

1. W swoim koncie HubSpot przejdź do `Content` > `Design Manager`. Jeśli Twoje konto wyświetla menu `More`, przejdź do `More` > `Content` > `Design Manager`.
2. W finderze kliknij szablon wpisu na blogu używany przez Twój blog. Szablon zostanie wyświetlony w edytorze kodu.
3. Znajdź blok, który wyświetla moduł komentarzy HubSpot. W motywie boilerplate HubSpot wygląda to tak:

[inline-code-attrs-start title = 'Moduł komentarzy HubSpot w szablonie wpisu na blogu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

4. Zastąp ten blok poniższym fragmentem kodu. Jeśli szablon nie zawiera bloku komentarzy, dodaj fragment po elemencie, który wyświetla `content.post_body`.

[inline-code-attrs-start title = 'Fragment kodu szablonu wpisu na blogu HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

5. Użyj menu rozwijanego `Preview`, aby sprawdzić szablon, a następnie kliknij `Publish changes`.

Zastąp `demo` swoim tenant ID, który jest widoczny we [fragmencie kodu w Twoim koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Fragment kodu używa następujących zmiennych HubL:

- `content.id`: unikalny ID wpisu na blogu. Jest używany jako [urlId](/guide-customizations-and-configuration.html#url-id), dzięki czemu każdy wpis ma własny wątek.
- `content.absolute_url`: pełny URL wpisu. FastComments używa go do linkowania do wpisu w e-mailach powiadomień oraz na stronie moderacji.
- `content.name`: tytuł wpisu, przechowywany wraz z wątkiem do wykorzystania w narzędziach moderacji.

Filtr `escape_js` escapuje wartości, tak aby cudzysłowy w tytule lub URL nie zepsuły ciągu znaków JavaScript.

Jeśli szablon wpisu na blogu należy do motywu, którego nie można edytować bezpośrednio, na przykład motywu zainstalowanego z marketplace HubSpot, dokumentacja HubSpot dotycząca [motywów podrzędnych (child themes)](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) opisuje, jak utworzyć motyw podrzędny i nadpisać szablony motywu nadrzędnego. Liczba motywów podrzędnych, jakie może mieć konto, zależy od subskrypcji HubSpot.