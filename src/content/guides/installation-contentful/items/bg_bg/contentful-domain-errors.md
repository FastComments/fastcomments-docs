Уиджетът може да покаже грешка при оторизация като следната:

<div class="screenshot white-bg">
    <div class="title">Липсва конфигурация на домейн</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Липсва конфигурация на домейн" />
</div>

Тази грешка означава, че домейнът на страницата не е в списъка с разрешени домейни за вашия FastComments акаунт.

Добавете домейна на фронтенда, който визуализира вашите Contentful записи, на [страницата за конфигурация на домейни](https://fastcomments.com/auth/my-account/configure-domains) на вашия акаунт. Собствените домейни на Contentful не е необходимо да се добавят, защото уиджетът работи на страниците на фронтенда. Ако сайтът се сервира и от други домейни, като например staging или preview deployments, добавете и тези домейни.