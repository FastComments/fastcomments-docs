Wagtail zawiera funkcję komentarzy w edytorze stron. Redaktorzy używają jej do pozostawiania notatek dotyczących pól strony i odpowiadania sobie nawzajem w panelu administracyjnym. Te komentarze nie są wyświetlane odwiedzającym witrynę i nie są powiązane z FastComments. Oba rozwiązania mogą być używane na tej samej stronie.

Komentarze administracyjne są domyślnie włączone. Są kontrolowane przez ustawienie Django:

[inline-code-attrs-start title = 'Wyłączanie komentarzy administracyjnych Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

To ustawienie nie ma wpływu na widżet FastComments. Komentarze FastComments są moderowane w Twoim [koncie FastComments](https://fastcomments.com/auth/my-account), a nie w panelu administracyjnym Wagtail.