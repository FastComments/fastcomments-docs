Настройки доступа для читателей `Private` и `Mixed` в Document360 определяют, кто может открывать статью. Они не управляют доступом к комментариям, которые хранятся в FastComments. По умолчанию данные комментариев в FastComments общедоступны.

Код в этом руководстве не передает данные вошедшего в систему читателя Document360 в FastComments. Читатели приватной базы знаний комментируют так же, как и читатели публичной.

FastComments может аутентифицировать комментаторов с помощью Single Sign-On (SSO) и может ограничить чтение и написание комментариев только пользователями SSO. Безопасный SSO требует сервера, который создает подписанный payload для каждого пользователя. FastComments не предоставляет готовую интеграцию SSO для Document360.

См. [документацию по SSO](/guide-customizations-and-configuration.html#sso) и [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).