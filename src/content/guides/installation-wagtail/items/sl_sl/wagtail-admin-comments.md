Wagtail vključuje funkcijo komentarjev v urejevalniku strani. Uredniki jo uporabljajo za puščanje opomb o poljih strani in za medsebojne odgovore v skrbniškem vmesniku. Ti komentarji niso prikazani obiskovalcem spletnega mesta in niso povezani s FastComments. Obe funkciji lahko uporabljata na istem spletnem mestu.

Skrbniški komentarji so privzeto omogočeni. Nadzira jih nastavitev Django:

[inline-code-attrs-start title = 'Izklop Wagtail skrbniških komentarjev'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Ta nastavitev ne vpliva na pripomoček FastComments. Komentarji FastComments se moderirajo v vašem [FastComments računu](https://fastcomments.com/auth/my-account), ne v Wagtail skrbniškem vmesniku.