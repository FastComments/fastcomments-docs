Once the FastComments setup is complete, comments are no longer submitted to WordPress. The widget sends each comment from the visitor's browser to FastComments, where it is checked for spam before it is shown.

#### Native WordPress Comment Endpoints

The plugin blocks the two native ways of submitting a comment to WordPress. Requests to `wp-comments-post.php` and comment creation through the WordPress REST API are rejected with a `403` response. Bots that post directly to these endpoints no longer add rows to the `wp_comments` table.

Spam plugins that filter the native WordPress comment form, such as Akismet, do not check comments posted through FastComments. Spam filtering is done by FastComments instead.

#### Comments Imported From WordPress

The import during setup keeps the status each comment had in WordPress:

- Comments marked as spam in WordPress are imported as spam and remain hidden.
- Comments pending moderation are imported as not approved and remain hidden.
- Comments in the trash are not imported.

#### Spam Detection

Spam detection is enabled by default and runs when a comment is posted. A comment detected as spam is hidden until a moderator marks it `Not Spam`. Comments by administrators and moderators are not checked.

The detector learns from moderation. Marking a comment `Spam`, or marking a detected comment `Not Spam`, trains it. The `Spam Filter` setting selects which detector is used:

- `Naïve Bayes (Shared)`: a classifier trained by all FastComments accounts.
- `Naïve Bayes (Isolated)`: a classifier trained only by the moderation actions in your account.
- `LLM`: a large language model. This option is available on Flex, where it is billed by tokens used, and on Unlimited, where it is included.

FastComments also keeps a trust factor for each commenter on the site, based on factors such as how long they have been commenting, how many comments they have, and whether their comments have been pinned. The spam filter is less strict for commenters with a high trust factor.

The detectors and the trust factor are described in [Spam Detection](/guide-moderation.html#spam-detection).

#### Settings for High Spam Volume

The following settings are on the [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) page:

- `Block Spam` rejects a comment that looks like spam and asks the commenter to change it. The comment is not saved and does not enter the moderation queue.
- `How to Handle Repeat Comments` allows repeated comments, blocks them, or marks them as spam and holds them for moderation.
- `Only Auto Approve Verified Comments` hides comments from commenters who have not verified their email address until a moderator approves them.
- `Automatically Remove Unverified Comments` deletes comments that are still unverified after a period you choose. Unverified comments that a moderator approved are kept.
- `Automatically Send Profane Comments to Spam` hides comments that match the word blacklist and marks them as spam, instead of masking the matched words.

#### Spam and the Page Cache

Comments are loaded by the widget in the browser and are not part of the HTML that WP Engine caches. A comment that is marked as spam or removed disappears from the page without clearing the cache.
