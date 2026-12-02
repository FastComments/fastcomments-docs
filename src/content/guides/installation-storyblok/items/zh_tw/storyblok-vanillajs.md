從模板渲染 HTML 的前端，或未使用 FastComments 框架函式庫的前端，可以透過 FastComments VanillaJS 腳本載入小工具。模板會將故事的 `uuid` 寫入小工具容器上的 `data-story-uuid` 屬性，而腳本會將其作為 `urlId` 傳遞給小工具。

在渲染故事的模板中，於留言應出現的位置加入以下內容。將 `STORY_UUID` 替換為輸出故事 `uuid` 的模板表達式。

[inline-code-attrs-start title = 'Storyblok FastComments 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

如果您已登入 FastComments，上述程式碼片段會包含您的租戶 ID。否則，請將 `demo` 替換為您的租戶 ID。

對於 EU 區域的帳戶，請從 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 載入腳本，並在設定物件中加入 `region: 'eu'`。

在於瀏覽器中取得故事的單頁應用程式中，請直接將 `story.uuid` 傳遞給 `urlId`，而不是從屬性讀取。`@storyblok/api-client` 支援目前版本的 Chrome、Edge、Firefox 與 Safari。

FastComments 也為其他前端框架提供函式庫。每個函式庫都接受一個 `urlId` 選項，以相同方式接收故事 UUID：

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)