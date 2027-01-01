Wagtail inkluderer en kommentarfunktion i sideeditoren. Redaktører bruger den til at efterlade noter om en sides felter og til at svare hinanden i admin-grænsefladen. Disse kommentarer vises ikke til besøgende på siden, og de er ikke relateret til FastComments. Begge kan bruges på samme side.

Admin-kommentarer er aktiveret som standard. De styres af en Django-indstilling:

[inline-code-attrs-start title = 'Slå Wagtail Admin-kommentarer fra'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Denne indstilling har ingen effekt på FastComments-widgetten. FastComments-kommentarer modereres i din [FastComments-konto](https://fastcomments.com/auth/my-account), ikke i Wagtail admin.