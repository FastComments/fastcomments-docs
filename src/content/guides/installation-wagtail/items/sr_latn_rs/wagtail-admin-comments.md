Wagtail uključuje funkciju komentara u uređivaču stranica. Urednici je koriste da ostave napomene na poljima stranice i da odgovaraju jedni drugima u admin panelu. Ovi komentari se ne prikazuju posetiocima sajta i nisu povezani sa FastComments. Oba se mogu koristiti na istom sajtu.

Admin komentari su podrazumevano omogućeni. Kontrolisani su Django podešavanjem:

[inline-code-attrs-start title = 'Isključi Wagtail Admin Komentare'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Ovo podešavanje nema uticaja na FastComments vidžet. FastComments komentari se moderišu u vašem [FastComments nalogu](https://fastcomments.com/auth/my-account), a ne u Wagtail admin panelu.