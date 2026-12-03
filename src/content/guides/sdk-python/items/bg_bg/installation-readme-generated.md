### Инсталиране от GitHub

Инсталирайте директно от release таг (препоръчително, напълно възпроизводимо):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Закачете тага, а не клон, за да са детерминистични билдовете. Същата форма работи и в `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Всеки тагнат [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) също има прикачен изграден wheel файл, ако предпочитате да инсталирате бинарелен артефакт директно.

### Съдържание на библиотеката

Тази библиотека съдържа два модула: генерирания API клиент и основната Python библиотека, която съдържа ръчно написани помощни средства за по-лесна работа с API, включително поддръжка на SSO.

- [Документация на API клиентската библиотека](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Документация на основната библиотека, включително SSO примери](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Публични срещу защитени API

За API клиента има три класа: `DefaultApi`, `PublicApi` и `ModerationApi`. `DefaultApi` съдържа методи, които изискват вашия API ключ, а `PublicApi` съдържа методи, които могат да се извикват директно от браузър/мобилно устройство и т.н. без автентикация. `ModerationApi` предоставя обширен набор от живи и бързи API за модерация. Всеки метод на `ModerationApi` приема параметър `sso` и може да се автентикира чрез SSO или сесийна бисквитка на FastComments.com.