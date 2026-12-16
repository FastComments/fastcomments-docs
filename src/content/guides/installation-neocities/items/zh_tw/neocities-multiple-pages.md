相同的程式碼可以原封不動地貼到每個需要留言的頁面。每個頁面都會擁有自己的留言串，並以頁面的網址作為識別。

Neocities 在提供 HTML 檔案時不含 `.html` 副檔名，並會將 `/about.html` 重新導向至 `/about`。因此每個頁面只有一個網址與一個留言串。

Neocities 沒有頁面範本，所以程式碼必須分別加入每個 HTML 檔案。若是使用靜態網站產生器建置並上傳至 Neocities 的網站，則只需將程式碼加入產生器的版面配置檔案一次即可。

## 重新命名檔案時保留留言串

重新命名或移動檔案會改變頁面的網址。此時頁面會顯示一個全新的空白留言串，而現有的留言仍會附加在舊網址上。

若要讓留言無論檔案名稱為何都固定附加在頁面上，請設定固定的 `urlId`：

[inline-code-attrs-start title = '使用固定 urlId 的 Neocities FastComments 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

每個頁面請使用不同的 `urlId`。使用相同 `urlId` 的頁面會顯示相同的留言串。詳情請參閱[留言如何與頁面及文章綁定](/guide-customizations-and-configuration.html#url-id)。