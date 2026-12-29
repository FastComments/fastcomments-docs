Откроется редактор сниппетов. Над областью содержимого выберите `Code View`, затем вставьте следующий код в область содержимого:

[inline-code-attrs-start title = 'Умный сниппет FastComments для DropInBlog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Когда вы вошли в FastComments, сниппет содержит ваш ID арендатора вместо `demo`. Если по-прежнему отображается `tenantId: 'demo'`, войдите в систему и перезагрузите эту страницу или замените `demo` на ваш ID арендатора.

В поле `Snippet Name` справа введите название, например `FastComments`. Название отображается только внутри DropInBlog. Оставьте переключатель `Active` включённым.

<div class="screenshot white-bg">
    <div class="title">Код FastComments в редакторе сниппетов</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Код FastComments, вставленный в Code View редактора умного сниппета DropInBlog" />
</div>

При сохранении сниппета редактор переформатирует код и добавляет `<br>` внутри `<div>`. Это не влияет на раздел комментариев.