Neocities sends a `Content-Security-Policy` header with every page. The header limits which external resources a page can load and contact.

Until October 31, 2026, the policy for free accounts blocked scripts from requesting data from other websites and blocked forms from submitting to other websites. Comment widgets that depend on either of these did not work on free accounts.

Since that date, free accounts use a relaxed policy:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy for Free Accounts'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

The FastComments code loads one script from `cdn.fastcomments.com` and renders the comment section in an iframe served from `fastcomments.com`. This policy allows both. No Supporter plan and no change to the site are required.

If the comment section does not appear, open the browser developer console on the page and check for messages that mention `Content-Security-Policy`.
