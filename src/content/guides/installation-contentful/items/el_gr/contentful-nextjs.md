Αυτό το παράδειγμα χρησιμοποιεί το Next.js App Router και τη [βιβλιοθήκη FastComments για Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, η οποία υποστηρίζει Next.js 13 έως 16 με React 18 ή 19.

[inline-code-attrs-start title = 'Εγκατάσταση της βιβλιοθήκης FastComments για Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Η παρακάτω σελίδα είναι ένα server component για τη διαδρομή `/blog/[slug]`. Ανακτά την καταχώρηση με τη συνάρτηση `getPostBySlug` από το προηγούμενο βήμα και εμφανίζει το widget σχολίων με το αναγνωριστικό της καταχώρησης ως `urlId`:

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω απόσπασμα περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Σημειώσεις για το παράδειγμα:

- Το στοιχείο `FastComments` δηλώνει μόνο του το `'use client'`, ώστε να μπορεί να εμφανιστεί από ένα server component χωρίς wrapper.
- Ο πελάτης Contentful εκτελείται μόνο στον διακομιστή σε αυτή τη σελίδα, οπότε το access token δεν αποστέλλεται στον browser και οι μεταβλητές περιβάλλοντος δεν χρειάζονται το πρόθεμα `NEXT_PUBLIC_`.
- Η ιδιότητα `key` αναγκάζει το React να φορτώσει ένα νέο widget όταν ο αναγνώστης μεταβαίνει από μια καταχώρηση σε άλλη.
- Το `params` είναι ένα promise στο Next.js 15 και μεταγενέστερα. Στο Next.js 13 και 14 είναι ένα απλό αντικείμενο, και το `await` σε αυτό επιστρέφει το ίδιο αντικείμενο.
- Για λογαριασμούς στην περιοχή της ΕΕ, προσθέστε `region="eu"` στο στοιχείο.

Το widget σχολίων χρησιμοποιεί το τρέχον URL της σελίδας ως σύνδεσμο για τα email ειδοποιήσεων και τη σελίδα διαμεσολάβησης. Για να συνδέσετε τα σχόλια με ένα διαφορετικό URL, περάστε μια ιδιότητα `url`. Δείτε [Πώς τα Σχόλια Συνδέονται με Σελίδες και Άρθρα](/guide-customizations-and-configuration.html#url-id).

Για εφαρμογές React που δεν χρησιμοποιούν Next.js, η [βιβλιοθήκη React](/guide-lib-react.html) παρέχει το στοιχείο `FastCommentsCommentWidget`, το οποίο δέχεται τις ίδιες ιδιότητες `tenantId` και `urlId`.