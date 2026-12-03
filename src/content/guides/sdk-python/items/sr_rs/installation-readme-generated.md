### Инсталација са GitHub-а

Инсталирајте директно из release тага (препоручено, потпуно репродуковиво):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Закључајте таг уместо гране како би build-ови били детерминистички. Исти облик ради и у `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Сваки означени [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) такође има приложен изграђени wheel фајл, уколико радије инсталирате бинарни артефакат директно.

### Садржај библиотеке

Ова библиотека садржи два модула: генерисани API клијент и основну Python библиотеку која садржи ручно писане услужне функције које олакшавају рад са API-јем, укључујући подршку за SSO.

- [Документација API клијент библиотеке](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Документација основне библиотеке, укључујући SSO примере](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Јавни наспрам заштићених API-ја

За API клијент постоје три класе: `DefaultApi`, `PublicApi` и `ModerationApi`. Класа `DefaultApi` садржи методе које захтевају ваш API кључ, док `PublicApi` садржи методе које се могу позивати директно из прегледача/мобилног уређаја/итд. без аутентификације. Класа `ModerationApi` пружа опсежан скуп API-ја за модерацију у реалном времену. Сваки метод класе `ModerationApi` прихвата `sso` параметар и може се аутентификовати путем SSO-а или FastComments.com сесијског колачија.