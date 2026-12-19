#### How Comments Appear in Your Courses

Once the LTI integration is enabled and the External App is installed, FastComments works automatically based on the placements you configured:

#### Assignment View

If the **Assignment View** placement is enabled, comments appear automatically below every assignment in the course. Students and instructors see a threaded comment section when they view an assignment. No extra setup is needed per assignment.

Each assignment gets its own separate comment thread.

#### Rich Content Editor Button

If the **Editor Button** placement is enabled, instructors can add FastComments to any content that uses the Rich Content Editor:

1. Edit a **Page**, **Quiz**, or **Announcement**.
2. In the Rich Content Editor toolbar, click the **FastComments** button.
3. Choose a commenting style: **Comments**, **Collab Chat**, or **Collab Chat + Comments**. For the Collab Chat styles, give the reading a title and paste its text. See [Commenting Styles](#canvas-lms-commenting-styles).
4. Click **Add**. FastComments is embedded into the content.
5. Save the page.

When students view the page, the embedded FastComments loads with a thread unique to that page.

**Seeing a FastComments link instead?** Before December 2026, the editor button inserted a link to the discussion rather than embedding it. Those links still work: students can open the discussion from them. To embed it in the page, add FastComments again with the editor button. The embedded thread is a new one, so keep the old link if it already has a discussion students should still find.

#### Modules

Instructors can also add FastComments as a module item, which is the usual way to assign a Collab Chat reading:

1. Open the course's **Modules** page.
2. Click **+** on a module to add an item, and choose **External Tool**.
3. Click **FastComments** in the list.
4. Choose a commenting style, and for Collab Chat give the reading a title and paste its text. Click **Add**.
5. Click **Add Item**. Publish the item when you are ready for students to see it.

Canvas shows the module item's page title from the reading's title. Students open the item and see the reading, with Collab Chat attached to it.

**FastComments is not listed under External Tool?** The module item placement was added in December 2026. Canvas reads a tool's placements when the Developer Key is saved, so keys created before then only offer the Assignment View and Editor Button placements. A Canvas admin can add it by opening **Admin > Developer Keys**, editing the FastComments key, and saving it again so Canvas reloads the configuration from your Configuration URL. If FastComments was installed through Dynamic Registration before then, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">contact us</a> and we will help you add the placement. The Editor Button already offers every commenting style in the meantime.

#### Automatic SSO

In every placement, students are signed in via their Canvas account automatically. Names, emails, and avatars are synced through the LTI launch, no separate login is needed.

#### Lock Down Public Access (Recommended)

By default, FastComments comment data is publicly readable. Anyone who can guess a thread's URL or API endpoint can view its comments, even outside Canvas. For course discussions you almost certainly want to restrict viewing to enrolled students only.

Open your <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> and create a rule with **Require SSO To View Comments** enabled, then set the security level to **Secure SSO** so threads can only be loaded through the signed LTI launch.

See [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) for the full walkthrough, including how to scope the rule to a single domain or page.
