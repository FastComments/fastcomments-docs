小工具可能會顯示如下所示的授權錯誤：

<div class="screenshot white-bg">
    <div class="title">缺少網域設定</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="缺少網域設定" />
</div>

此錯誤表示頁面的網域不在您的 FastComments 帳戶允許的網域清單中。

請在您帳戶的[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)新增您的 Wagtail 網站所使用的網域。如果專案在 `Settings` → `Sites` 下有多個網站，或有獨立的測試環境網域，請新增每個應載入留言的網域。

小工具在 `localhost` 上可以正常運作，無需將其新增為網域。