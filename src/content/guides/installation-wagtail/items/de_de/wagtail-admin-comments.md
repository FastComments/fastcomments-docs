Wagtail enthält eine Kommentarfunktion im Seiteneditor. Redakteure nutzen sie, um Notizen zu den Feldern einer Seite zu hinterlassen und sich in der Admin-Oberfläche gegenseitig zu antworten. Diese Kommentare werden Besuchern der Website nicht angezeigt und stehen in keiner Verbindung zu FastComments. Beide können auf derselben Website verwendet werden.

Admin-Kommentare sind standardmäßig aktiviert. Sie werden über eine Django-Einstellung gesteuert:

[inline-code-attrs-start title = 'Wagtail-Admin-Kommentare deaktivieren'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Diese Einstellung hat keine Auswirkung auf das FastComments-Widget. FastComments-Kommentare werden in Ihrem [FastComments-Konto](https://fastcomments.com/auth/my-account) moderiert, nicht im Wagtail-Admin.