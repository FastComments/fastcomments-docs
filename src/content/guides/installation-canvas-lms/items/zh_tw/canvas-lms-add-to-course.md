#### 留言在您的課程中如何顯示

一旦啟用 LTI 整合並安裝了外部應用程式,FastComments 會根據您設定的放置位置自動運作:

#### 作業檢視

如果啟用了 **Assignment View**(作業檢視)放置位置,留言會自動顯示在課程中每個作業的下方。學生和講師在檢視作業時會看到一個巢狀留言區。每個作業都不需要額外設定。

每個作業都有自己獨立的留言串。

#### 富內容編輯器按鈕

如果啟用了 **Editor Button**(編輯器按鈕)放置位置,講師可以將 FastComments 新增到任何使用富內容編輯器的內容中:

1. 編輯 **Page**(頁面)、**Quiz**(測驗)或 **Announcement**(公告)。
2. 在富內容編輯器工具列中,點擊 **FastComments** 按鈕。
3. 選擇留言樣式:**Comments**(留言)、**Collab Chat**(協作聊天)或 **Collab Chat + Comments**(協作聊天 + 留言)。對於 Collab Chat 樣式,請為閱讀材料命名並貼上其文字。請參閱 [Commenting Styles](#canvas-lms-commenting-styles)。
4. 點擊 **Add**(新增)。FastComments 會嵌入到內容中。
5. 儲存頁面。

當學生檢視該頁面時,嵌入的 FastComments 會載入該頁面專屬的留言串。

**看到的是 FastComments 連結而不是嵌入內容?** 在 2026 年 12 月之前,編輯器按鈕插入的是指向討論區的連結,而不是嵌入它。這些連結仍然有效:學生可以從中開啟討論區。若要將其嵌入頁面,請使用編輯器按鈕再次新增 FastComments。嵌入的留言串是新的,因此如果舊連結已有學生應該仍能找到的討論,請保留舊連結。

#### 模組

講師也可以將 FastComments 作為模組項目新增,這是指派 Collab Chat 閱讀材料的常用方式:

1. 開啟課程的 **Modules**(模組)頁面。
2. 點擊模組上的 **+** 以新增項目,並選擇 **External Tool**(外部工具)。
3. 在清單中點擊 **FastComments**。
4. 選擇留言樣式,對於 Collab Chat,請為閱讀材料命名並貼上其文字。點擊 **Add**(新增)。
5. 點擊 **Add Item**(新增項目)。當您準備好讓學生看到時,請發布該項目。

Canvas 會根據閱讀材料的標題顯示模組項目的頁面標題。學生開啟該項目並看到閱讀材料,並附有 Collab Chat。

**FastComments 沒有列在 External Tool 下?** 模組項目放置位置是在 2026 年 12 月新增的。Canvas 在儲存 Developer Key 時會讀取工具的放置位置,因此在該時間之前建立的金鑰僅提供 Assignment View 和 Editor Button 放置位置。Canvas 管理員可以開啟 **Admin > Developer Keys**,編輯 FastComments 金鑰,然後再次儲存,讓 Canvas 從您的 Configuration URL 重新載入設定。如果 FastComments 是在此之前透過 Dynamic Registration 安裝的,請<a href="https://fastcomments.com/auth/my-account/help" target="_blank">聯絡我們</a>,我們將協助您新增該放置位置。在此期間,Editor Button 已提供所有留言樣式。

#### 自動 SSO

在每個放置位置中,學生會透過其 Canvas 帳戶自動登入。姓名、電子郵件和頭像會透過 LTI 啟動同步,無需單獨登入。

#### 鎖定公開存取(建議)

預設情況下,FastComments 留言資料是公開可讀的。任何能猜到留言串 URL 或 API 端點的人都可以檢視其留言,即使是在 Canvas 之外。對於課程討論,您幾乎肯定希望將檢視權限限制為僅限已註冊的學生。

開啟您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> 並建立一條啟用 **Require SSO To View Comments**(需要 SSO 才能檢視留言)的規則,然後將安全層級設定為 **Secure SSO**,這樣留言串只能透過已簽署的 LTI 啟動載入。

完整的操作說明(包括如何將規則範圍限制在單一網域或頁面)請參閱 [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments)。