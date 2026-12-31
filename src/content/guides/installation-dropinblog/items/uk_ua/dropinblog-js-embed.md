Розумний фрагмент (Smart Snippet) працює на сайтах, які додають DropInBlog через його JS-вбудовування — `Blog Script` та `Blog Container` з розділу `Code & Layout` у DropInBlog. Це рекомендований метод, оскільки DropInBlog розміщує секцію коментарів безпосередньо після вмісту публікації.

Сайт, який використовує JS-вбудовування, може натомість додати код FastComments на власну сторінку, поруч із кодом DropInBlog. Використовуйте це, коли секцію коментарів потрібно розмістити поза контейнером блогу, наприклад, у частині макета сторінки, яку DropInBlog не рендерить. Не використовуйте обидва методи одночасно, інакше секція коментарів буде додана двічі.

DropInBlog показує список публікацій і кожну публікацію на одній сторінці, відкриваючи публікацію шляхом додавання `?p=` та slug публікації до адреси. Наведений нижче код завантажує секцію коментарів лише тоді, коли адреса містить `?p=`, тому список публікацій і сторінки категорій не показуватимуть її. Якщо блог використовує SEO Supercharger від DropInBlog для чистих URL публікацій, адреси не містять `?p=`, тому натомість використовуйте Розумний фрагмент.

Вставте код у HTML сторінки блогу, безпосередньо після `Blog Container`:

[inline-code-attrs-start title = 'JS-вбудовування DropInBlog з FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Перший рядок — це `Blog Container`, який уже є на сторінці. Залиште `Blog Script` від DropInBlog там, де він є.

За допомогою цього методу секція коментарів з'являється під усім, що DropInBlog рендерить для публікації, включаючи посилання `Back to Blog` і пов'язані публікації. Щоб показати її безпосередньо після вмісту публікації, використовуйте Розумний фрагмент.