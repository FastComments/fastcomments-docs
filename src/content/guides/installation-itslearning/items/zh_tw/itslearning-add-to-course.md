itslearning 應用程式會擴充課程的 **Add** 選單，而使用應用程式建立的資源可以加入到計畫中。

#### 將 FastComments 加入計畫

1. 開啟課程並點擊計畫的標題。如果計畫不在課程首頁上，請在 **Plans** 分頁下尋找。
2. 在 **Resources and activities** 區段中，點擊 **Add**。
3. 點擊 **Show all** 以列出所有可用的資源類型。
4. 選擇 **FastComments**。
5. 在計畫的 **Visibility** 設定與資源的設定中，開啟 **Visible for students**。

從課程的 **Resources** 分頁而非從計畫加入的資源，不會被加入到計畫中。

#### 討論串識別

每個 FastComments 資源都有自己獨立的留言討論串，以 LTI 資源連結 ID 作為識別鍵。
#### 鎖定公開存取（建議）

預設情況下，FastComments 的留言資料是公開可讀取的。任何能猜出討論串 URL 或 API 端點的人都可以檢視其留言，即使是在 itslearning 之外。對於課程討論，請將檢視權限限制為從 itslearning 啟動 FastComments 的使用者。

開啟您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> 並建立一條啟用 **Require SSO To View Comments** 的規則，然後將安全層級設定為 **Secure SSO**，使討論串只能透過已簽署的 LTI 啟動載入。

完整的操作說明（包括如何將規則範圍限制在單一網域或頁面），請參閱 [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments)。