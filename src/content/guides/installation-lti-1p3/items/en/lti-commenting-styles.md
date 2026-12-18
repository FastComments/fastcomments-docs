Whenever an instructor adds FastComments through the LMS editor or content picker (an LTI Deep Linking placement), FastComments asks which commenting style to use. These are the same three styles as our Moodle, Open LMS, Chamilo and Open edX plugins.

<div class="screenshot white-bg">
    <div class="title">The Commenting Style Picker</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="The FastComments commenting style picker with Comments, Collab Chat, and Collab Chat + Comments options" />
</div>

#### Comments

A threaded discussion. Users post comments, reply, vote, and use mentions. **Comments** is selected by default and adds the same comment thread as earlier versions of the integration.

Launches that do not go through the picker, such as a FastComments activity added from Moodle's activity chooser, always use this style.

#### Collab Chat

For social annotation of a reading. The instructor gives the reading a title and pastes its text. Headings, lists, links, tables and formatting are kept, and images are kept when they load over `https`.

Students open the reading in the LMS, highlight any passage, and discuss that passage in a chat that opens right next to it. Everyone in the course sees the highlighted passages and can join each discussion. Students are signed in through the LTI launch, just like comments.

#### Collab Chat + Comments

The same reading with inline discussions, plus a threaded comment section below it for discussion of the reading as a whole.

#### Notes on Readings

- **Each placement has its own discussions.** A reading copied into another course, or into next term's course, starts with fresh discussions there. The reading's text is shared.
- **Add a new reading for changes.** Highlights are anchored to the exact text of the reading. Once students have started discussing it, add a new reading for a revised version.
- **Pasted content is cleaned.** Scripts, styles, embedded frames and anything else that is not plain document formatting are removed when the reading is saved. Readings can be up to about 500 KB of text after cleaning.
- **Images load from their original host.** An image pasted into a reading is loaded from wherever it is hosted, without sending the LMS page address, but that host does see the student's IP address.
