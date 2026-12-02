Ο Visual Editor φορτώνει το URL προεπισκόπησης του frontend, που ορίζεται στις Settings > Visual Editor, μέσα σε ένα iframe. Το Storyblok απαιτεί η προεπισκόπηση να σερβίρεται μέσω HTTPS. Το widget του FastComments εκτελείται σε αυτή τη σελίδα όπως στον δημόσιο ιστότοπο, επομένως υπόκειται στον ίδιο έλεγχο domain.

Υπάρχουν δύο τρόποι διαχείρισης του widget στον Visual Editor.

#### Εμφάνιση του Widget στον Visual Editor

Προσθέστε το domain του URL προεπισκόπησης στη [σελίδα διαμόρφωσης domains](https://fastcomments.com/auth/my-account/configure-domains) του λογαριασμού σας στο FastComments. Το widget στην προεπισκόπηση φορτώνει το ίδιο thread με τη δημόσια σελίδα, επειδή το `urlId` είναι το UUID του story και στα δύο σημεία. Τα σχόλια που δημοσιεύονται από την προεπισκόπηση είναι πραγματικά σχόλια σε αυτό το thread.

#### Απόκρυψη του Widget στον Visual Editor

Ο Visual Editor προσθέτει παραμέτρους query στο URL προεπισκόπησης, μεταξύ των οποίων το `_storyblok`, που περιέχει το αριθμητικό ID του story που επεξεργάζεται. Το frontend μπορεί να ελέγξει για αυτή την παράμετρο και να παραλείψει το widget. Στη διαδρομή από το [Add a FastComments Block for Editors](#storyblok-fastcomments-block), η παράλειψη του `storyUuid` κάνει το block να μην αποδίδει τίποτα:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

Η ανάγνωση του `searchParams` κάνει το Next.js να αποδίδει τη σελίδα τη στιγμή του αιτήματος αντί κατά τη στιγμή του build. Αν η προεπισκόπηση εκτελείται ως ξεχωριστή ανάπτυξη, μπορεί αντί αυτού να ελέγχεται μια μεταβλητή περιβάλλοντος που ορίζεται μόνο σε αυτή την ανάπτυξη, κάτι που διατηρεί τις δημόσιες σελίδες στατικές.

Αυτό το παράδειγμα δείχνει μόνο τη διαχείριση των σχολίων. Η φόρτωση περιεχομένου draft και των live updates στον Visual Editor καλύπτονται στον [οδηγό visual preview του Storyblok για Next.js](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).