itslearning 已通過 1EdTech 認證為 LTI Advantage Complete 平台。該認證涵蓋 LTI 1.3、Deep Linking 2.0、Names and Role Provisioning Services 2.0 以及 Assignment and Grade Services 2.0。請參閱 [1EdTech 對 itslearning 的認證列表](https://site.imsglobal.org/certifications?query=itslearning)。

itslearning 並未提供 LTI Dynamic Registration 的文件說明，因此在 FastComments <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 設定頁面</a> 產生的註冊 URL 並不用於 itslearning。此連線是透過手動交換設定值來建立的：

1. 您向 itslearning 支援團隊申請註冊，並提供 FastComments 的端點。
2. itslearning 會回傳一組 Client ID、Deployment ID 以及其平台端點。
3. FastComments 支援團隊會在您的 FastComments 帳號上註冊這些值。
4. 系統管理員在 **Administration** > **Manage apps** 下新增 FastComments 應用程式。
5. 教師將 FastComments 加入課程計畫中。

課程中的每個 FastComments 項目都會擁有自己的留言串，並以 LTI resource link ID 作為識別鍵。