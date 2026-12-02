With the Lesson page open in the template editor:

1. In the left sidebar, select the `Lesson Body` section.
2. Click `Add Content` and select `Code` as the content type.
3. Paste the following code into the Code block.
4. Click `Save`.

[code-example-start config = {}; title = 'Kajabi Comments Code'; isFunctional = false; code-example-end]

If the snippet contains `tenantId: 'demo'`, you are not signed in to FastComments. Sign in and copy the snippet again, or replace `demo` with your tenant ID.

The code renders on every lesson page of the course. When `urlId` is not set, the widget uses the address of the current page as the thread identifier, so each lesson has a separate comment thread.
