Αντί να αποδίδεται το widget σε κάθε story μιας διαδρομής, το frontend μπορεί να το αποδίδει από ένα block. Οι συντάκτες προσθέτουν το block στα stories που πρέπει να έχουν σχόλια, στη θέση όπου πρέπει να εμφανίζονται τα σχόλια. Αυτό αντικαθιστά το `FastComments` component στη σελίδα από το [Add the Widget in Next.js](#storyblok-nextjs).

#### Δημιουργία του Block στο Storyblok

1. Στον χώρο σας στο Storyblok, ανοίξτε το Block Library και επιλέξτε + New Block.
2. Επιλέξτε τον τύπο block Nestable.
3. Εισάγετε `fastcomments` ως τεχνικό όνομα. Το block δεν χρειάζεται πεδία.

Οι συντάκτες μπορούν στη συνέχεια να προσθέσουν το block στο πεδίο blocks ενός story, όπως το πεδίο `body` του τύπου περιεχομένου `page`, στον Visual Editor. Στην απάντηση του API, το block εμφανίζεται στο πεδίο με `component: 'fastcomments'`.

#### Απόδοση του Block στο Frontend

Ένα component block λαμβάνει τα δεδομένα του block, τα οποία δεν περιλαμβάνουν το UUID του story. Το `StoryblokBlock` περνά οποιεσδήποτε props εκτός του `block` στο εγγεγραμμένο component, οπότε η σελίδα περνά το UUID του story προς τα κάτω ως prop `storyUuid`.

Δημιουργήστε το component για το block:

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω απόσπασμα περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Καταχωρίστε το στο `src/lib/storyblok.js`. Το κλειδί πρέπει να ταιριάζει με το τεχνικό όνομα του block:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Η περιοχή του Storyblok space σας: eu, us, ap, ca ή cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Περάστε το `storyUuid` από το component `page` στα blocks στο πεδίο `body` του:

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

Στη διαδρομή, περάστε το UUID του story στο κορυφαίο `StoryblokBlock`, και αφαιρέστε το component `FastComments` και το import του:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

Το component `page` στον οδηγό Next.js του Storyblok αποδίδει ήδη ένα στοιχείο `<main>`, οπότε η διαδρομή επιστρέφει το `StoryblokBlock` χωρίς wrapper.

Αν το block FastComments τοποθετηθεί μέσα σε άλλο block, όπως ένα grid, το component εκείνου του block πρέπει επίσης να περνά το `storyUuid` στα nested στοιχεία `StoryblokBlock` του. Διαφορετικά, το block FastComments δεν λαμβάνει UUID και δεν αποδίδει τίποτα.