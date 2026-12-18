Самый простой способ добавить FastComments во Framer — это компонент FastComments. Он не требует кода и сам подстраивается под размер ветки комментариев, поэтому не нужно управлять фиксированной высотой.

1. Откройте [FastComments в Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) и добавьте его в свой проект.
2. Перетащите компонент на страницу. Чтобы у каждого поста блога или другого элемента CMS была своя ветка комментариев, перетащите его на шаблон страницы коллекции CMS.
3. Выбрав компонент, задайте **Tenant ID** на панели свойств справа. Ваш Tenant ID можно найти на странице [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Добавьте домен вашего сайта в аккаунт FastComments](https://fastcomments.com/auth/my-account/configure-domains), включая домен `framer.website` или `framer.app`, если вы его используете, затем опубликуйте сайт.

<div class="screenshot white-bg">
    <div class="title">Свойства компонента FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Свойства компонента FastComments" />
</div>

На холсте Framer отображается заполнитель компонента. Живой виджет работает в режиме Preview и на опубликованном сайте.

Исходный код компонента доступен на [GitHub](https://github.com/FastComments/fastcomments-framer), если вы предпочитаете вставить его вручную в новый файл кода.