當多個區段共用同一個版面配置模板時，可以將小工具新增至版面配置一次，而不是新增至每個項目模板。版面配置也會為不屬於項目的模板進行渲染，因此請將程式碼包在對 `entry` 變數的檢查中：

[inline-code-attrs-start title = 'Craft CMS 版面配置程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

當 Craft 渲染項目 URL 的請求時，會提供 `entry` 變數。這包括單一區段中的項目，例如以 single 建置的首頁，因此這些頁面也會顯示小工具。若要將留言限制在特定區段，請改為依照[將小工具新增至項目模板](#craft-cms-add-widget)中的說明，將小工具新增至這些區段的模板。

使用 `{% set %}` 指派名為 `entry` 的自有變數的模板也會通過此檢查。

請使用此方法或逐區段方法其中之一，不要同時使用兩者，以免小工具在同一頁面上輸出兩次。