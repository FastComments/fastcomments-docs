Αυτό το βήμα χρησιμοποιεί το Next.js App Router και τη [βιβλιοθήκη FastComments για Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, η οποία υποστηρίζει Next.js 13 έως 16 με React 18 ή 19. Εγκαταστήστε τη βιβλιοθήκη και τον Sanity client στο Next.js project:

[inline-code-attrs-start title = 'Εγκατάσταση πακέτων'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Εμφάνιση του Widget στη Σελίδα της Ανάρτησης

Η σελίδα είναι ένα Server Component. Αναζητά την ανάρτηση από το Sanity μέσω slug και περνά το `_id` της ανάρτησης στο widget σχολίων ως `urlId`. Δημιουργήστε το `app/posts/[slug]/page.tsx`, χρησιμοποιώντας τον client από το Βήμα 1:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω snippet περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Το παράδειγμα εισάγει τον client από το `sanity/client.ts` στη ρίζα του project. Προσαρμόστε τη διαδρομή εισαγωγής στη θέση του αρχείου του client σας. Αντικαταστήστε το `https://example.com/posts/` με το δημόσιο URL των σελίδων των αναρτήσεών σας.

- Το `urlId` ταυτοποιεί το νήμα σχολίων. Ορίζεται στο `_id` της ανάρτησης.
- Το `url` είναι ο σύνδεσμος προς τη σελίδα που χρησιμοποιεί το FastComments στις ειδοποιήσεις.
- Το `key` κάνει το React να τοποθετήσει ένα νέο widget όταν ο αναγνώστης μεταβαίνει από μια ανάρτηση σε άλλη.
- Το component `FastComments` δηλώνει μόνο του το `'use client'`, ώστε να μπορεί να εμφανιστεί από ένα Server Component χωρίς wrapper.

Στο Next.js 14 και παλαιότερα, το `params` είναι ένα απλό αντικείμενο αντί για Promise, και το `await` σε αυτό επιστρέφει το ίδιο αντικείμενο.

#### Λογαριασμοί ΕΕ

Αν ο λογαριασμός σας στο FastComments βρίσκεται στην περιοχή της ΕΕ, προσθέστε `region="eu"` στο component `FastComments`.