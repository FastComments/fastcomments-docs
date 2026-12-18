將 FastComments 加入 Framer 最簡單的方式是使用 FastComments 程式碼元件。它不需要撰寫任何程式碼，且會自動調整大小以符合留言串，因此無需管理固定高度。

1. 開啟 [Framer Marketplace 上的 FastComments](https://www.framer.com/marketplace/components/fastcomments/) 並將其加入您的專案。
2. 將元件拖放到頁面上。若要讓每篇部落格文章或其他 CMS 項目擁有各自的留言串，請改為將其拖放到 CMS 集合頁面範本上。
3. 在選取元件的狀態下，於右側的屬性面板中設定 **Tenant ID**。您可以在 [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret) 找到您的 Tenant ID。
4. [將您網站的網域加入您的 FastComments 帳戶](https://fastcomments.com/auth/my-account/configure-domains)，如果您有使用 `framer.website` 或 `framer.app` 網域，也請一併加入，然後發佈您的網站。

<div class="screenshot white-bg">
    <div class="title">FastComments 元件屬性</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments 元件屬性" />
</div>

Framer 畫布會顯示元件的預留位置。實際的小工具會在預覽模式及您已發佈的網站上執行。

元件的原始碼位於 [GitHub](https://github.com/FastComments/fastcomments-framer)，如果您想手動將其貼入新的程式碼檔案中也可以。