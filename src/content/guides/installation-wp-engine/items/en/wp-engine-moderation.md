Comments are moderated on the FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) page instead of the `Comments` screen in the WordPress admin. The FastComments plugin page in the WordPress admin links to it. The full reference is the [Moderation guide](/guide-moderation.html).

#### Choosing How Much Is Reviewed

The number of comments that need review depends on the approval settings on the [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) page:

- `Automatically Approve Comments` shows comments as soon as they are posted, unless they are detected as spam. With this setting off, every comment is hidden until a moderator approves it.
- `Only Auto Approve For Approved Users` requires approval of a commenter's first comment only. After one of their comments has been approved, their later comments are shown without review.
- `Only Auto Approve Verified Comments` requires approval only for comments from commenters who have not verified their email address.
- `Automatically Un-Approve Flagged Comments` hides a comment after it has been flagged by the number of readers you set, so that readers can remove a comment before a moderator sees it.

These settings are described in [How Approvals Work](/guide-moderation.html#moderation-approvals) and [Flagging](/guide-moderation.html#flagging).

#### Working Through the Queue

- Bulk actions approve, delete, mark as spam, or mark as reviewed all selected comments. `Select All` can be extended to every comment that matches the current filter, not only the comments on the current page. See [Bulk Actions](/guide-moderation.html#bulk-actions).
- A commenter can be banned from any of their comments, by email address or by IP address, either permanently or with a shadow ban. See [Banning Users](/guide-moderation.html#banning-users).
- The moderation page has [keyboard shortcuts](/guide-moderation.html#keyboard-shortcuts), [filters](/guide-moderation.html#filters), and [search](/guide-moderation.html#search).
- Profanity is masked automatically using a word blacklist that you can edit. See [Masking Profanity](/guide-moderation.html#profanity-mask).

Moderation actions apply immediately to visitors who have the page open. The WP Engine cache does not need to be cleared, because comments are not part of the cached HTML.

#### Moderating by Email

Administrators and moderators can receive a digest email daily, weekly, or monthly. The digest lists the three most recent comments that need review. Each one has links that approve it, mark it as spam, or open it for a reply, without logging in first. The frequency is set on the [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) page. See [Moderation Via Email](/guide-moderation.html#moderation-via-email).

These emails are sent by FastComments and do not use the email configuration of the WordPress site.

#### Moderating From the Post

A moderator who is logged in can act on a comment from the comment thread on the post itself: pin, edit, delete, delete and ban the commenter, approve or hide, and mark as spam or not spam. `Close Thread` in the menu at the top of the comment area stops new comments on that post. See [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

A post with `Allow comments` turned off in the WordPress editor shows its existing comments as read-only.

#### Sharing the Work

- Moderators are added with a name and an email address on the [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) page. They do not need a WordPress account on the WP Engine site. See [Adding Moderators](/guide-moderation.html#moderators-adding).
- When the plugin's SSO option is enabled, WordPress users are logged in to the comment widget with their WordPress account. Add your WordPress administrators to [Users & Administrators](https://fastcomments.com/auth/my-account/users) and your moderators to Comment Moderators with the same email addresses.
- The moderators page shows, for each moderator, the number of comments approved, reviewed, deleted, edited, and marked as spam, and the number of users banned. See [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) limit which comments a moderator sees.

#### Automated and Managed Moderation

[AI Agents](/guide-ai-agents.html) respond to events such as a new comment or a flag threshold and can mark spam, ban users, and write replies. Each agent starts in dry run mode, in which it records the actions it would take without taking them.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) is moderation of your queue by FastComments moderators under your guidelines.
