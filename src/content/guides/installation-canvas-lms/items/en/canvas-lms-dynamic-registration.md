FastComments also supports LTI 1.3 Dynamic Registration in Canvas. Instead of creating a Developer Key and copying a Client ID by hand, Canvas registers FastComments for you, and a registration code links it to your FastComments account.

#### Get a Registration Code

1. Go to <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">your FastComments LTI 1.3 Configuration page</a>.
2. Leave **Platform** on **Auto-detect** and click **Generate URL**.
3. Keep the URL that appears. The code is the last part of it. It expires 30 minutes after you generate it and works once.

#### Register FastComments in Canvas

1. Log in to Canvas as an administrator and go to **Admin** > your account > **Apps** > **Manage**.
2. Click **Install a New App**, choose **Dynamic Registration**, and enter this **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas opens a FastComments screen asking for a registration code. Paste the URL from the previous step (or only the code at the end of it) and click **Connect**.
4. Review the app in Canvas and finish the install. FastComments requests the **Assignment View**, **Rich Content Editor** and **Link Selection** (module item) placements and the **Public** privacy level, so names, emails and avatars are used to sign students and instructors in.

The new configuration appears on <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">your FastComments Canvas LTI page</a>, and launches work the same way as a configuration made with a Developer Key. Continue with [Add to a Course](#canvas-lms-add-to-course).

If the code screen says the code was not found, it has expired or was already used. Generate a new URL and try again.
