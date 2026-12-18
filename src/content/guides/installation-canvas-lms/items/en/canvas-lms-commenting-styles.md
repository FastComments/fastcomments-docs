Every time an instructor adds FastComments to a Page, Quiz, Announcement or Module, FastComments asks which commenting style to use. These are the same three styles as our Moodle, Open LMS, Chamilo and Open edX plugins.

<div class="screenshot white-bg">
    <div class="title">Choosing a Commenting Style in Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="The FastComments commenting style picker inside the Canvas Link Resource from External Tool dialog" />
</div>

#### Comments

A threaded discussion. Users post comments, reply, vote, and use mentions. **Comments** is selected by default and adds the same comment thread as earlier versions of the integration, so instructors who only want comments click **Add** and are done.

Comments below assignments (the **Assignment View** placement) always use this style. Nothing is asked there.

#### Collab Chat

For social annotation of a reading. The instructor gives the reading a title and pastes its text (from a document, a web page or anywhere else). Headings, lists, links, tables and formatting are kept. Images are kept when they load over `https`.

Students open the reading in Canvas, highlight any passage, and discuss that passage in a chat that opens right next to it. Everyone in the course sees the highlighted passages and can join each discussion. A bar above the reading shows how many discussions there are and who is online.

<div class="screenshot white-bg">
    <div class="title">A Collab Chat Reading in a Canvas Module</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="A reading in Canvas with a highlighted passage and the Collab Chat bar showing one discussion" />
</div>

#### Collab Chat + Comments

The same reading with inline discussions, plus a threaded comment section below it for discussion of the reading as a whole.

#### Notes on Readings

- **Each placement has its own discussions.** A reading added to two courses, or copied into next term's course, starts with fresh discussions in each one. The reading's text is shared.
- **Add a new reading for changes.** Highlights are anchored to the exact text of the reading. Once students have started discussing it, add a new reading for a revised version rather than expecting the old discussions to move over.
- **Pasted content is cleaned.** Scripts, styles, embedded frames and anything else that is not plain document formatting are removed when the reading is saved. Readings can be up to about 500 KB of text after cleaning.
- **Images load from their original host.** An image pasted into a reading is loaded from wherever it is hosted, without sending the Canvas page address, but that host does see the student's IP address. Use images from hosts your institution trusts.
