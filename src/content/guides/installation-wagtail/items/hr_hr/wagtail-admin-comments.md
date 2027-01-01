Wagtail uključuje značajku komentara u uređivaču stranica. Urednici je koriste za ostavljanje bilješki na poljima stranice i za međusobno odgovaranje u administraciji. Ovi komentari nisu vidljivi posjetiteljima stranice i nisu povezani s FastComments. Oba se mogu koristiti na istoj stranici.

Administratorski komentari su omogućeni prema zadanim postavkama. Kontrolira ih Django postavka:

[inline-code-attrs-start title = 'Isključi Wagtail administracijske komentare'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Ova postavka nema utjecaja na FastComments widget. FastComments komentari se moderiraju u vašem [FastComments računu](https://fastcomments.com/auth/my-account), a ne u Wagtail administraciji.