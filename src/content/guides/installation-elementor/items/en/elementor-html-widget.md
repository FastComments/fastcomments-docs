Elementor's HTML widget accepts HTML, CSS, and JavaScript, and is included in the free Elementor plugin ([HTML widget](https://elementor.com/help/html-widget/)). Use it to add comments to an individual page, such as a landing page, without the FastComments plugin.

By default, only administrators can use the HTML widget. This can be changed in Elementor's Role Manager.

1. Open the page in the Elementor editor.
2. Drag the `HTML` widget from the widget panel to the position where the comments should appear.
3. Paste the following code into the `HTML Code` field:

[code-example-start config = {}; title = 'FastComments Elementor Code'; code-example-end]

Publish the page, or update it if it is already published.

If you are logged in to FastComments, the snippet above contains your tenant ID. If the tenant ID in the snippet is `demo`, log in and reload this page, or replace `demo` with [your tenant ID](https://fastcomments.com/auth/my-account/get-acct-code).

#### Comment Threads

The snippet identifies the comment thread by the page URL, so the same code can be pasted into several pages and each page has its own thread. To keep the thread when the URL changes, set a [URL ID](/guide-customizations-and-configuration.html#url-id) in the configuration, with a different value on each page.

#### Use One Method per Page

The HTML widget does not remove the WordPress comment section. If the page also shows the WordPress comment section, turn off `Allow Comments` in the page settings.

Do not add the snippet to posts that show comments through the FastComments plugin. The plugin identifies threads by the WordPress post ID and the snippet by the page URL, so the two would show different threads. The plugin's scheduled sync does not copy comments posted through the snippet to the WordPress database.
