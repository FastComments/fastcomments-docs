The widget may show an authorization error like the following:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

This error means the domain of the page is not in the list of domains allowed for your FastComments account.

An LTI launch from itslearning loads the comment thread on a page served by `fastcomments.com`, so the itslearning domain does not need to be added for LTI launches.

If you also embed the FastComments widget code directly in other pages, add the domain of those pages on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account.
