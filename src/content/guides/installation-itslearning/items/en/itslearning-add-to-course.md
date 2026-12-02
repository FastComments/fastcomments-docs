itslearning apps extend the **Add** menu of a course, and resources created with an app can be added to a plan.

#### Add FastComments to a Plan

1. Open the course and click the title of the plan. If the plan is not on the course front page, find it under the **Plans** tab.
2. In the **Resources and activities** section, click **Add**.
3. Click **Show all** to list every resource type available to you.
4. Select **FastComments**.
5. In the plan's **Visibility** setting and the resource's settings, turn on **Visible for students**.

Resources added from the course **Resources** tab instead of a plan are not added to a plan.

#### Thread Identity

Each FastComments resource has its own comment thread, keyed on the LTI resource link ID.
#### Lock Down Public Access (Recommended)

By default, FastComments comment data is publicly readable. Anyone who can guess a thread's URL or API endpoint can view its comments, even outside itslearning. For course discussions, restrict viewing to users who launch FastComments from itslearning.

Open your <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> and create a rule with **Require SSO To View Comments** enabled, then set the security level to **Secure SSO** so threads can only be loaded through the signed LTI launch.

See [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) for the full walkthrough, including how to scope the rule to a single domain or page.
