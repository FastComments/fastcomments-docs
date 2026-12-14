There are a few endpoints to get the counts, depending on what you want and if you want to get them from a browser, server, or using the
API SDK.

## Public Comment Counts

You can get the public comment counts using the widgets above or using the APIs they use. These APIs remain unchanged since 2019 and
will never change.

[inline-code-attrs-start title = 'Single Count Endpoint'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

This will return a structure like:

[inline-code-attrs-start title = 'Single Count Endpoint Response'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

The `postfix` property is always included. 

[inline-code-attrs-start title = 'Bulk Count Endpoint'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

This will return a structure like:

[inline-code-attrs-start title = 'Bulk Count Endpoint Response'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

The `counts` object is only populated for pages that have counts, so treat a `urlId` missing from `counts` as zero comments. Each key in `counts` is the `urlId` exactly as you sent it. The `translations` map is always present as it is used for the widget.

You can request up to 2,000 `urlIds` per call. Requests with more return a `422` with the code `too-many-ids`. To get counts for more pages, split them across several calls.

The bulk endpoint is the best way to show counts for a list of pages, such as an article index or a category page. One call covers the whole list, from the browser or from your server. No API key is needed.

### Credits

Each call to the public count endpoints uses one Small Widget Credit, and no API credits. A bulk call uses one credit no matter how many `urlIds` it includes, so fetching the counts for a list of 50 articles in one bulk call costs 1 credit instead of 50.

### Public Endpoint Behavior / Caching

The public endpoints have a 60-second caching mechanism to handle spikes in traffic. Internally this is a per-thread LRU cache in memory on the server,
so you may see counts change slightly (go up then back down temporarily) when people are leaving lots of comments.

The public endpoints always return the *total* comment count, not the root comment count. 

### Server-Side APIs / SDK

The way to get comments from your server is to call the [Pages API](/guide-api.html#page-structure) and get the page object, which contains the total comment count
and root comment count. We provide SDKs which allow you to call this API without constructing the API request manually, and provide typed return values.

`GET /api/v1/pages/by-url-id` returns a single page. `GET /api/v1/pages` returns every page on your account in one response, with no pagination, so on a site with
many pages it is meant for an occasional full sync, not for rendering counts. To show counts for many pages at once, use the bulk count endpoint above.
