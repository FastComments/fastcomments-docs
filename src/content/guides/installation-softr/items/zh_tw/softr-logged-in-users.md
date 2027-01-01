本指南中的程式碼片段並不會將 FastComments 連接到 Softr 使用者帳戶。已登入 Softr 應用程式的訪客不會自動登入 FastComments。

Softr 為自訂程式碼記錄了 `window.logged_in_user` 物件，其中包含 `softr_user_email` 和 `softr_user_full_name` 屬性。這些值是在瀏覽器中讀取的，並不能證明訪客的身分。

若要安全地連接使用者帳戶，需要使用單一登入（SSO），並搭配在伺服器上簽署的酬載（payload）。請參閱 [SSO 文件](/guide-customizations-and-configuration.html#sso)。

請勿將 FastComments API 密鑰放在自訂程式碼區塊中。該區塊中的程式碼會傳送到每個造訪該頁面訪客的瀏覽器。