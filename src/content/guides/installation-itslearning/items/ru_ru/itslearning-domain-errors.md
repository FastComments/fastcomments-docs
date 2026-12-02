Виджет может показать ошибку авторизации, подобную следующей:

<div class="screenshot white-bg">
    <div class="title">Отсутствует конфигурация домена</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Отсутствует конфигурация домена" />
</div>

Эта ошибка означает, что домен страницы отсутствует в списке доменов, разрешённых для вашего аккаунта FastComments.

Запуск LTI из itslearning загружает ветку комментариев на странице, обслуживаемой `fastcomments.com`, поэтому домен itslearning не нужно добавлять для запусков LTI.

Если вы также встраиваете код виджета FastComments напрямую на другие страницы, добавьте домен этих страниц на [странице конфигурации доменов](https://fastcomments.com/auth/my-account/configure-domains) вашего аккаунта.