該外掛會在管理員的文章編輯器以及前端新增一個 **FastComments** 分頁。

<div class="screenshot white-bg">
    <div class="title">文章編輯器中的 FastComments 分頁</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="文章編輯器中的 FastComments 分頁" />
</div>

| 設定 | 說明 |
|---|---|
| **Comments** | **使用外掛設定** 會套用外掛的分類規則。**顯示** 與 **隱藏** 會針對此文章覆蓋這些規則。 |
| **Thread Identifier** | 留空則使用 `joomla-article-<id>`。設定一個值即可使用不同的討論串。 |

自訂 Thread Identifier 有兩種用途：

- **保留已匯入的討論串。** 如果留言是從其他系統以不同的識別碼匯入的，例如文章的舊網址，請輸入該識別碼以在文章上顯示已匯入的留言。
- **在文章之間共用討論串。** 具有相同識別碼的文章會顯示相同的留言。當其中一篇文章被刪除時，頁面同步會保留共用的討論串。