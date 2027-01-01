Параметры стилизации и конфигурации виджета описаны в [Документации по кастомизации](/guide-customizations-and-configuration.html).

В теме Material for MkDocs параметры конфигурации добавляются в объект `config` в файле `docs/javascripts/fastcomments.js`. В темах `mkdocs` и `readthedocs` они добавляются в объект, передаваемый в `window.FastCommentsUI` в файле `overrides/main.html`.

После изменения любого из этих файлов выполните сборку и развертывание сайта заново.