留言在 FastComments 的 [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) 頁面上進行審核，而不是在 WordPress 管理後台的 `Comments` 畫面。WordPress 管理後台中的 FastComments 外掛頁面會連結到該頁面。完整參考資料請見[審核指南](/guide-moderation.html)。

#### 選擇審核的嚴格程度

需要審核的留言數量取決於 [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) 頁面上的核准設定：

- `Automatically Approve Comments` 會在留言發佈後立即顯示，除非被偵測為垃圾訊息。關閉此設定後，每則留言都會隱藏，直到審核員核准為止。
- `Only Auto Approve For Approved Users` 僅要求核准留言者的第一則留言。在其留言獲得核准後，後續留言將無需審核即可顯示。
- `Only Auto Approve Verified Comments` 僅要求核准尚未驗證電子郵件地址的留言者所發的留言。
- `Automatically Un-Approve Flagged Comments` 會在留言被您設定數量的讀者檢舉後將其隱藏，讓讀者能在審核員看到之前移除留言。

這些設定在 [How Approvals Work](/guide-moderation.html#moderation-approvals) 與 [Flagging](/guide-moderation.html#flagging) 中有詳細說明。

#### 處理審核佇列

- 批次操作可對所有選取的留言進行核准、刪除、標記為垃圾訊息或標記為已審核。`Select All` 可以擴展到符合目前篩選條件的所有留言，而不僅限於目前頁面上的留言。請參閱 [Bulk Actions](/guide-moderation.html#bulk-actions)。
- 可以從留言者的任何留言封鎖該留言者，方式包括透過電子郵件地址或 IP 位址，可以是永久封鎖或影子封鎖（shadow ban）。請參閱 [Banning Users](/guide-moderation.html#banning-users)。
- 審核頁面提供[鍵盤快速鍵](/guide-moderation.html#keyboard-shortcuts)、[篩選器](/guide-moderation.html#filters)與[搜尋](/guide-moderation.html#search)功能。
- 不雅用語會透過可編輯的單字黑名單自動遮蔽。請參閱 [Masking Profanity](/guide-moderation.html#profanity-mask)。

審核操作會立即套用於已開啟該頁面的訪客。無需清除 Pagely 快取，因為留言不屬於快取 HTML 的一部分。

#### 透過電子郵件審核

管理員與審核員可以每日、每週或每月收到摘要電子郵件。摘要會列出三則最近需要審核的留言。每則留言都附有連結，可直接核准、標記為垃圾訊息或開啟回覆，無需先登入。頻率可在 [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) 頁面上設定。請參閱 [Moderation Via Email](/guide-moderation.html#moderation-via-email)。

這些電子郵件由 FastComments 發送，不使用 WordPress 網站的電子郵件設定。

#### 從文章中審核

已登入的審核員可以直接在文章本身的留言串中對留言採取行動：置頂、編輯、刪除、刪除並封鎖留言者、核准或隱藏，以及標記為垃圾訊息或非垃圾訊息。留言區頂端選單中的 `Close Thread` 會停止該文章的新留言。請參閱 [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget)。

在 WordPress 編輯器中關閉 `Allow comments` 的文章，其現有留言會以唯讀方式顯示。

#### 分擔審核工作

- 審核員可在 [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) 頁面上透過姓名與電子郵件地址新增。他們不需要在 Pagely 網站上擁有 WordPress 帳號。請參閱 [Adding Moderators](/guide-moderation.html#moderators-adding)。
- 當外掛的 SSO 選項啟用時，WordPress 使用者會以其 WordPress 帳號登入留言小工具。請將您的 WordPress 管理員加入 [Users & Administrators](https://fastcomments.com/auth/my-account/users)，並以相同的電子郵件地址將審核員加入 Comment Moderators。
- 審核員頁面會顯示每位審核員核准、審核、刪除、編輯與標記為垃圾訊息的留言數量，以及封鎖的使用者數量。請參閱 [Moderator Stats](/guide-moderation.html#moderator-stats)。
- [Moderation Groups](/guide-moderation.html#moderation-groups) 可限制審核員能看到哪些留言。

#### 自動化與託管審核

[AI Agents](/guide-ai-agents.html) 會回應諸如新留言或檢舉門檻等事件，並可標記垃圾訊息、封鎖使用者以及撰寫回覆。每個代理程式一開始都處於 dry run 模式，在此模式下它會記錄原本會採取的行動，但不會實際執行。

[Human Moderation Services](/guide-moderation.html#human-moderation-services) 是由 FastComments 審核員依照您的準則審核您的佇列。