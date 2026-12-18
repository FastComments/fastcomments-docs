Найпростіший спосіб додати FastComments до Framer — це компонент коду FastComments. Він не потребує коду та самостійно підлаштовує розмір під гілку коментарів, тому не потрібно керувати фіксованими висотами.

1. Відкрийте [FastComments на Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) і додайте його до свого проєкту.
2. Розмістіть компонент на сторінці. Щоб кожен пост у блозі або інший елемент CMS мав власну гілку, розмістіть його на шаблоні сторінки колекції CMS.
3. Вибравши компонент, встановіть **Tenant ID** на панелі властивостей праворуч. Свій Tenant ID можна знайти на сторінці [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Додайте домен свого сайту до облікового запису FastComments](https://fastcomments.com/auth/my-account/configure-domains), включно з доменом `framer.website` або `framer.app`, якщо ви його використовуєте, а потім опублікуйте свій сайт.

<div class="screenshot white-bg">
    <div class="title">Властивості компонента FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Властивості компонента FastComments" />
</div>

На полотні Framer відображається заповнювач для компонента. Живий віджет працює в режимі попереднього перегляду та на опублікованому сайті.

Вихідний код компонента доступний на [GitHub](https://github.com/FastComments/fastcomments-framer), якщо ви бажаєте вставити його вручну у новий файл коду.