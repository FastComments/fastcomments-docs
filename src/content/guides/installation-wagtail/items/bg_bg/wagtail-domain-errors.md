Уиджетът може да покаже грешка при оторизация като следната:

<div class="screenshot white-bg">
    <div class="title">Липсва конфигурация на домейн</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Липсва конфигурация на домейн" />
</div>

Тази грешка означава, че домейнът на страницата не е в списъка с разрешени домейни за вашия FastComments акаунт.

Добавете домейна, от който се сервира вашият Wagtail сайт, на [страницата за конфигурация на домейни](https://fastcomments.com/auth/my-account/configure-domains) на вашия акаунт. Ако проектът има няколко сайта под `Settings` → `Sites`, или отделен staging домейн, добавете всеки домейн, който трябва да зарежда коментари.

Уиджетът работи на `localhost` без да се добавя като домейн.