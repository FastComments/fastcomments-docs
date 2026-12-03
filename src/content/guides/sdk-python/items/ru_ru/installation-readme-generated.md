### Установка с GitHub

Установите напрямую из тега релиза (рекомендуется, полностью воспроизводимо):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Фиксируйте тег, а не ветку, чтобы сборки были детерминированными. Тот же формат работает в `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

К каждому тегированному [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) также прикреплён собранный wheel, если вы предпочитаете устанавливать бинарный артефакт напрямую.

### Состав библиотеки

Эта библиотека содержит два модуля: сгенерированный API-клиент и основную Python-библиотеку, которая включает написанные вручную утилиты для упрощения работы с API, включая поддержку SSO.

- [Документация библиотеки API-клиента](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Документация основной библиотеки, включая примеры SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Публичные и защищённые API

В API-клиенте есть три класса: `DefaultApi`, `PublicApi` и `ModerationApi`. `DefaultApi` содержит методы, требующие ваш API-ключ, а `PublicApi` содержит методы, которые можно вызывать напрямую из браузера/мобильного устройства и т.д. без аутентификации. `ModerationApi` предоставляет обширный набор быстрых API для модерации в реальном времени. Каждый метод `ModerationApi` принимает параметр `sso` и может аутентифицироваться через SSO или cookie сессии FastComments.com.