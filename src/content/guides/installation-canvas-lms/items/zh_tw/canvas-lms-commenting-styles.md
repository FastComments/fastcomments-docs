每次講師將 FastComments 加入到頁面、測驗、公告或模組時，FastComments 會詢問要使用哪種留言風格。這三種風格與我們的 Moodle、Open LMS、Chamilo 和 Open edX 外掛相同。

<div class="screenshot white-bg">
    <div class="title">在 Canvas 中選擇留言風格</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Canvas「從外部工具連結資源」對話框中的 FastComments 留言風格選擇器" />
</div>

#### Comments

一個有層級的討論串。使用者可以發表留言、回覆、投票以及使用提及功能。預設選取 **Comments**,並加入與先前版本整合相同的留言串，因此只需要留言功能的講師點擊 **Add** 即可完成。

作業下方的留言(**Assignment View** 位置)一律使用此風格。該處不會詢問。

#### Collab Chat

用於對閱讀材料進行社交註解。講師為閱讀材料命名並貼上其文字(來自文件、網頁或其他任何地方)。標題、清單、連結、表格與格式都會保留。當圖片以 `https` 載入時也會保留。

學生在 Canvas 中開啟閱讀材料，反白任何段落，並在緊鄰該段落開啟的聊天中討論該段落。課程中的每個人都能看到被反白的段落，並可加入每個討論。閱讀材料上方的一個列會顯示有多少討論以及誰在線上。

<div class="screenshot white-bg">
    <div class="title">Canvas 模組中的 Collab Chat 閱讀材料</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="Canvas 中一篇閱讀材料，含有一個被反白的段落，以及顯示一個討論的 Collab Chat 列" />
</div>

#### Collab Chat + Comments

相同的閱讀材料加上行內討論，並在其下方附有一個有層級的留言區，用於討論整篇閱讀材料。

#### 關於閱讀材料的注意事項

- **每個位置都有自己獨立的討論。** 加入兩門課程的閱讀材料，或複製到下學期課程的閱讀材料，在每個課程中都以全新的討論開始。閱讀材料的文字是共用的。
- **修改時請新增一篇新的閱讀材料。** 反白標記會錨定到閱讀材料的確切文字。一旦學生開始討論，請為修訂版本新增一篇新的閱讀材料，而不要期望舊的討論會轉移過去。
- **貼上的內容會被清理。** 當閱讀材料儲存時，指令碼、樣式、內嵌框架以及任何非純文件格式的內容都會被移除。清理後的閱讀材料最多約可達 500 KB 的文字。
- **圖片從其原始主機載入。** 貼入閱讀材料的圖片會從其託管位置載入，不會傳送 Canvas 頁面位址，但該主機確實會看到學生的 IP 位址。請使用您機構信任的主機上的圖片。