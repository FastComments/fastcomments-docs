Виджет FastComments загружается только на доменах, указанных на [странице конфигурации доменов](https://fastcomments.com/auth/my-account/configure-domains) вашего аккаунта. Добавьте каждый домен, на котором открывается сайт, включая production, staging и preview-хостнеймы.

#### Preview-URL

Приложение без основного домена в preview-режиме обслуживается на поддомене `*.pressdns.com`, и на preview-URL отключено всё кэширование ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Чтобы протестировать FastComments на preview-URL, добавьте этот хостнейм на странице конфигурации доменов.

#### Staging-сайты

Staging-сайт Pagely — это отдельное приложение со своим основным доменом, обычно поддоменом вроде `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Добавьте staging-домен на странице конфигурации доменов.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) копирует как файлы, так и базу данных, поэтому staging-сайт, клонированный с production, сохраняет настройки плагина FastComments. При этом staging-сайт использует тот же аккаунт FastComments и загружает те же ветки комментариев, что и production, поскольку плагин идентифицирует каждую ветку по ID записи WordPress. Комментарии, оставленные на staging, появляются на production-сайте. После тестирования удалите тестовые комментарии на странице модерации FastComments.

Скопированная база данных также содержит токен, связывающий плагин с FastComments, поэтому staging-сайт выполняет собственную синхронизацию комментариев с тем же аккаунтом. Деактивируйте плагин на staging, когда тестирование не проводится. Деактивация удаляет токен из базы данных staging и останавливает синхронизацию там. Это не затрагивает production-сайт.

#### Псевдонимы доменов

Если сайт отвечает на дополнительных доменах, добавленных в Atomic на вкладке `Domains` приложения ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), например `www.example.com`, добавьте каждый псевдоним также на странице конфигурации доменов.