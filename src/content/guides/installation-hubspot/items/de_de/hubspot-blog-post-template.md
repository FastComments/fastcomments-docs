Eine Blogartikel-Vorlage mit Code (eine Vorlagendatei, annotiert mit `templateType: blog_post`) kann das Widget mit HubL rendern. Diese Methode setzt `urlId` auf die Beitrags-ID, die gleich bleibt, wenn sich der URL-Slug des Beitrags ändert.

Das Erstellen und Bearbeiten von Vorlagen im Design-Manager erfordert die Berechtigung „Design-Tools" in HubSpot.

1. Gehen Sie in Ihrem HubSpot-Konto zu `Content` > `Design Manager`. Wenn Ihr Konto ein Menü `More` anzeigt, gehen Sie zu `More` > `Content` > `Design Manager`.
2. Klicken Sie im Finder auf die von Ihrem Blog verwendete Blogartikel-Vorlage. Die Vorlage wird im Code-Editor angezeigt.
3. Suchen Sie den Block, der das HubSpot-Kommentarmodul ausgibt. Im Boilerplate-Theme von HubSpot sieht er so aus:

[inline-code-attrs-start title = 'HubSpot-Kommentarmodul in einer Blogartikel-Vorlage'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

4. Ersetzen Sie diesen Block durch den folgenden Snippet. Wenn die Vorlage keinen Kommentarblock enthält, fügen Sie den Snippet nach dem Element ein, das `content.post_body` ausgibt.

[inline-code-attrs-start title = 'HubSpot-Blogartikel-Vorlagen-Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

5. Verwenden Sie das Dropdown-Menü `Preview`, um die Vorlage zu prüfen, und klicken Sie dann auf `Publish changes`.

Ersetzen Sie `demo` durch Ihre Tenant-ID, die im [Code-Snippet in Ihrem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

Der Snippet verwendet diese HubL-Variablen:

- `content.id`: die eindeutige ID des Blogartikels. Sie wird als [urlId](/guide-customizations-and-configuration.html#url-id) verwendet, sodass jeder Beitrag seinen eigenen Thread hat.
- `content.absolute_url`: die vollständige URL des Beitrags. FastComments verwendet sie, um in Benachrichtigungs-E-Mails und auf der Moderationsseite auf den Beitrag zu verlinken.
- `content.name`: der Titel des Beitrags, der mit dem Thread gespeichert wird, um ihn in den Moderationstools zu verwenden.

Der Filter `escape_js` maskiert die Werte, damit Anführungszeichen in einem Titel oder einer URL den JavaScript-String nicht zerstören.

Wenn die Blogartikel-Vorlage zu einem Theme gehört, das nicht direkt bearbeitet werden kann, z. B. einem aus dem HubSpot-Marktplatz installierten Theme, beschreibt HubSpots [Dokumentation zu Child-Themes](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes), wie Sie ein Child-Theme erstellen und die Vorlagen des Parent-Themes überschreiben. Die Anzahl der Child-Themes, die ein Konto haben kann, hängt von seinem HubSpot-Abonnement ab.