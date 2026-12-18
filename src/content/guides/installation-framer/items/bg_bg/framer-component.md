Най-лесният начин да добавите FastComments към Framer е чрез компонента FastComments code. Не изисква код и се оразмерява според нишката с коментари, така че няма фиксиране височини за управление.

1. Отворете [FastComments в Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) и го добавете към проекта си.
2. Поставете компонента на страница. За да има всяка блог публикация или друг CMS елемент собствена нишка, поставете го в шаблона на CMS колекцията вместо това.
3. С избрания компонент задайте **Tenant ID** в панела с свойства вдясно. Вашият Tenant ID можете да намерите на [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Добавете домейна на сайта си към акаунта си в FastComments](https://fastcomments.com/auth/my-account/configure-domains), включително домейна ви `framer.website` или `framer.app`, ако използвате такъв, и след това публикувайте сайта си.

<div class="screenshot white-bg">
    <div class="title">Свойства на компонента FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Свойства на компонента FastComments" />
</div>

Платното на Framer показва заместител за компонента. Живият уиджет работи в Preview и на публикувания ви сайт.

Изходният код на компонента е на [GitHub](https://github.com/FastComments/fastcomments-framer), ако предпочитате да го поставите ръчно в нов кодов файл.