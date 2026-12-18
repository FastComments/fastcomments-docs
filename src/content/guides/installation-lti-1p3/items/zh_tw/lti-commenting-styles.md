每當講師透過 LMS 編輯器或內容選擇器(LTI Deep Linking 放置位置)新增 FastComments 時,FastComments 會詢問要使用哪種留言風格。這些與我們的 Moodle、Open LMS、Chamilo 和 Open edX 外掛相同的三種風格。

<div class="screenshot white-bg">
    <div class="title">留言風格選擇器</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="FastComments 留言風格選擇器,包含 Comments、Collab Chat 和 Collab Chat + Comments 選項" />
</div>

#### Comments

一個討論串形式的討論。使用者可以發表留言、回覆、投票以及使用提及功能。預設選取 **Comments**,並加入與先前版本整合相同的留言串。

未經選擇器啟動的啟動程序,例如從 Moodle 的活動選擇器新增的 FastComments 活動,一律使用此風格。

#### Collab Chat

用於對閱讀材料進行社交註解。講師為閱讀材料命名並貼上其文字。標題、清單、連結、表格和格式都會保留,而圖片在透過 `https` 載入時也會保留。

學生在 LMS 中開啟閱讀材料,反白任何段落,並在緊鄰該段落開啟的聊天中討論該段落。課程中的每個人都能看到被反白的段落,並可以加入每個討論。學生透過 LTI 啟動登入,就像留言一樣。

#### Collab Chat + Comments

相同的閱讀材料加上行內討論,並在其下方附有討論串形式的留言區,用於對閱讀材料整體進行討論。

#### 關於閱讀材料的注意事項

- **每個放置位置都有自己獨立的討論。** 複製到另一門課程或下學期課程的閱讀材料,在該處會從全新的討論開始。閱讀材料的文字是共用的。
- **若要修改請新增新的閱讀材料。** 反白標記會錨定到閱讀材料的確切文字。一旦學生開始討論,請為修訂版本新增新的閱讀材料。
- **貼上的內容會被清理。** 當閱讀材料儲存時,腳本、樣式、嵌入框架以及其他任何非純文件格式的內容都會被移除。清理後的閱讀材料最多可達約 500 KB 的文字。
- **圖片從其原始主機載入。** 貼入閱讀材料的圖片會從其託管位置載入,不會傳送 LMS 頁面位址,但該主機確實會看到學生的 IP 位址。