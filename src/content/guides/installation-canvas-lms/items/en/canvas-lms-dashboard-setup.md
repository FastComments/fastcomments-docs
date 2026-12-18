#### Navigate to LTI Config

Go to <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">your FastComments LTI Config</a>.

The setup page uses a guided wizard that walks you through each step. You will start at **Step 1: Create**.

#### Create a New LTI Configuration

Fill in the following fields:

- **Configuration Name** - an optional label to identify this configuration (useful if you connect multiple Canvas instances).
- **Platform URL** - your Canvas instance URL (e.g. `https://yourschool.instructure.com`). This field is required.

#### Choose Placements

Below the Platform URL, you can choose where FastComments appears in your Canvas courses. Both placements are enabled by default:

- **Assignment View** - comments appear automatically below assignments.
- **Rich Content Editor Button** - instructors can embed FastComments in Pages, Quizzes, and Announcements using the toolbar button in the Rich Content Editor.

You can enable one or both. At least one placement must be enabled.

FastComments is also always available as a module item (**Modules > + > External Tool**), which is how instructors usually add a Collab Chat reading. See [Commenting Styles](#canvas-lms-commenting-styles).

Click **Create Configuration**.

#### Copy the Configuration URL

After creating the configuration, the wizard advances to **Step 2: Connect**. A prominent **Configuration URL** is displayed at the top of the page with a **Copy** button.

Copy this URL. You will need it in the next step to create a Developer Key in Canvas.

The page also shows numbered instructions for what to do in Canvas, plus fields to enter the **Client ID** and optional **Deployment ID** once you have them.
