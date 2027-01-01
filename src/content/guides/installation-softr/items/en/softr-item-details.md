These steps apply to Softr Classic apps.

An Item Details block displays every record on the same page. The record is selected by the URL, for example `https://yourapp.softr.app/item-details?recordId=XXXXX`. One Custom Code block on that page serves all records, and the code uses the record ID to identify the comment thread.

1. Open the page that contains the Item Details block in Softr Studio.
2. Add a block below the Item Details block, and select `Static`, then `Custom code`.
3. Open the block settings and paste the following code:

[inline-code-attrs-start title = 'FastComments Softr Item Details Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URLs end in /r/ followed by the record ID.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Without a record there is no thread to show.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Replace `demo` with your tenant ID, which is shown on the [account code page](https://fastcomments.com/auth/my-account/get-acct-code).

Publish the app, then open two records from your list. Each record has its own comment thread.

#### Record URLs

Softr documents two URL forms for a record: the `recordId` query parameter, and the SEO form `https://yourdomain.com/page-name/SEO-slug/r/recordID`. The code reads the record ID from either form.

If the URL contains no record ID, the code does not render the widget.

#### Using Several Item Details Pages

The thread is identified by the record ID and not by the page. If two Item Details pages display the same record, both show the same comments. To keep the threads separate, change the `softr-record-` prefix on one of the pages. See [URL ID](/guide-customizations-and-configuration.html#url-id) for details.
