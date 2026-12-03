### Встановлення з GitHub

Встановлюйте безпосередньо з тегу релізу (рекомендовано, повністю відтворювано):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Фіксуйте тег, а не гілку, щоб збірки були детермінованими. Та сама форма працює в `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Кожен тегований [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) також має прикріплений зібраний wheel-файл, якщо ви віддаєте перевагу встановленню бінарного артефакту безпосередньо.

### Вміст бібліотеки

Ця бібліотека містить два модулі: згенерований API-клієнт та основну Python-бібліотеку, яка містить написані вручну утиліти для полегшення роботи з API, включно з підтримкою SSO.

- [Документація клієнтської бібліотеки API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Документація основної бібліотеки, включно з прикладами SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Публічні та захищені API

Для API-клієнта є три класи: `DefaultApi`, `PublicApi` та `ModerationApi`. `DefaultApi` містить методи, що вимагають ваш API-ключ, а `PublicApi` містить методи, які можна викликати безпосередньо з браузера/мобільного пристрою тощо без автентифікації. `ModerationApi` надає розширений набір швидких API для модерації в реальному часі. Кожен метод `ModerationApi` приймає параметр `sso` і може автентифікуватися через SSO або сесійний cookie FastComments.com.