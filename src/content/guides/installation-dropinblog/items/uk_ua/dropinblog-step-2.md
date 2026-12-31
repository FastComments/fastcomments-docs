Відкривається редактор сніпета. Над областю вмісту виберіть `Code View`, а потім вставте наступний код в область вмісту:

[inline-code-attrs-start title = 'Розумний сніпет DropInBlog FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Коли ви увійшли в FastComments, сніпет містить ваш ID орендаря замість `demo`. Якщо досі відображається `tenantId: 'demo'`, увійдіть і перезавантажте цю сторінку, або замініть `demo` на ваш ID орендаря.

У полі `Snippet Name` праворуч введіть назву, наприклад `FastComments`. Назва відображається лише всередині DropInBlog. Залиште перемикач `Active` увімкненим.

<div class="screenshot white-bg">
    <div class="title">Код FastComments у редакторі сніпета</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Код FastComments, вставлений у Code View редактора розумного сніпета DropInBlog" />
</div>

Після збереження сніпета редактор переформатує код і додає `<br>` всередині `<div>`. Це не впливає на секцію коментарів.