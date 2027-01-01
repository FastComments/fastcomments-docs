Виџет може да прикаже грешку ауторизације као следећа:

<div class="screenshot white-bg">
    <div class="title">Недостаје конфигурација домена</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Недостаје конфигурација домена" />
</div>

Ова грешка значи да домен странице није на листи домена дозвољених за ваш FastComments налог.

Додајте домен са ког се сервира ваш Wagtail сајт на [страници за конфигурацију домена](https://fastcomments.com/auth/my-account/configure-domains) свог налога. Ако пројекат има више сајтова под `Settings` → `Sites`, или засебан staging домен, додајте сваки домен са ког треба да се учитавају коментари.

Виџет ради на `localhost` без додавања као домен.