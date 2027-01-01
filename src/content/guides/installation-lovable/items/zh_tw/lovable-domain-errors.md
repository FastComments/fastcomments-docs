小工具可能會顯示如下所示的授權錯誤：

<div class="screenshot white-bg">
    <div class="title">缺少網域設定</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="缺少網域設定" />
</div>

此錯誤表示頁面的網域不在您的 FastComments 帳戶允許的網域清單中。

在您帳戶的[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)中新增每個應載入留言的網域：

- 已發佈的地址，其格式為 `your-app.lovable.app`。Business 和 Enterprise 方案的工作區可以使用格式為 `app-name.workspace-subdomain.lovable.app` 的地址。
- 您的自訂網域（如果應用程式有的話）。Lovable 在付費方案中提供自訂網域。當自訂網域設為主要網域時，`lovable.app` 地址和應用程式的其他網域會重新導向至該網域。
- 預覽（如果小工具也應在預覽中載入）。預覽有自己的地址。在新分頁中開啟預覽，並從瀏覽器的網址列複製主機名稱。

請新增完整的主機名稱，包括 `lovable.app` 之前的部分。不要只新增 `lovable.app`，因為其他 Lovable 使用者的應用程式也發佈在同一個網域上。

如果您在 Lovable 專案設定中變更 URL 子網域，已發佈的應用程式會移至新的 `lovable.app` 地址。請將新地址新增至您的 FastComments 帳戶。