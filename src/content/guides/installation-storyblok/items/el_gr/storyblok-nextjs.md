Αυτό το παράδειγμα χρησιμοποιεί το Next.js App Router και τη [βιβλιοθήκη FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, η οποία υποστηρίζει Next.js 13 έως 16 με React 18 ή 19.

[inline-code-attrs-start title = 'Εγκατάσταση της βιβλιοθήκης FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Η παρακάτω σελίδα είναι ένα server component για τη διαδρομή `/blog/[slug]`. Υποθέτει ότι οι αναρτήσεις του blog είναι stories σε έναν φάκελο με slug `blog`, οπότε το πλήρες slug μιας ανάρτησης είναι `blog/<slug>`. Αποδίδει το περιεχόμενο του story με το `StoryblokBlock` και στη συνέχεια το widget σχολίων, με το UUID του story ως `urlId`:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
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

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω απόσπασμα περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Σημειώσεις για το παράδειγμα:

- Το στοιχείο `FastComments` δηλώνει μόνο του το `'use client'`, οπότε μπορεί να αποδοθεί από ένα server component χωρίς wrapper.
- Ο πελάτης API του Storyblok εκτελείται μόνο στον διακομιστή σε αυτή τη σελίδα, οπότε το access token δεν αποστέλλεται στον browser και το `STORYBLOK_DELIVERY_API_TOKEN` δεν χρειάζεται το πρόθεμα `NEXT_PUBLIC_`.
- Το prop `key` κάνει το React να προσαρτήσει ένα νέο widget όταν ο αναγνώστης μεταβαίνει από ένα story σε άλλο.
- Το `params` είναι ένα promise στο Next.js 15 και μεταγενέστερα. Στο Next.js 13 και 14 είναι ένα απλό αντικείμενο, και το `await` σε αυτό επιστρέφει το ίδιο αντικείμενο.
- Για λογαριασμούς στην περιοχή της ΕΕ, προσθέστε `region="eu"` στο στοιχείο `FastComments`. Αυτή η ρύθμιση είναι ανεξάρτητη από την περιοχή του χώρου Storyblok.

Το widget σχολίων χρησιμοποιεί το τρέχον URL της σελίδας ως σύνδεση για τα email ειδοποιήσεων και τη σελίδα συντονισμού. Για να συνδέσετε σχόλια με διαφορετικό URL, περάστε ένα prop `url`. Δείτε [Πώς τα Σχόλια Συνδέονται με Σελίδες και Άρθρα](/guide-customizations-and-configuration.html#url-id).

Για εφαρμογές React που δεν χρησιμοποιούν Next.js, η [βιβλιοθήκη React](/guide-lib-react.html) παρέχει το στοιχείο `FastCommentsCommentWidget`, το οποίο δέχεται τα ίδια props `tenantId` και `urlId`.

Για να επιτρέψετε στους συντάκτες να επιλέγουν ποια stories έχουν σχόλια και πού εμφανίζεται το widget στο story, αποδώστε το widget από ένα block αντί αυτού, όπως περιγράφεται στο [Προσθήκη ενός Block FastComments για Συντάκτες](#storyblok-fastcomments-block).