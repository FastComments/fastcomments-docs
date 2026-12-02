Αυτό το βήμα χρησιμοποιεί το Next.js App Router και τη [βιβλιοθήκη FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, η οποία υποστηρίζει Next.js 13 έως 16 με React 18 ή 19. Εγκαταστήστε τη βιβλιοθήκη στο έργο Next.js:

[inline-code-attrs-start title = 'Εγκατάσταση της βιβλιοθήκης FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Εμφάνιση του Widget στη Σελίδα Καταχώρησης

Η σελίδα είναι ένα Server Component. Ανακτά την καταχώρηση από το Strapi μέσω slug και περνά το `documentId` της καταχώρησης στο widget σχολίων ως `urlId`. Δημιουργήστε το `app/articles/[slug]/page.tsx`:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω απόσπασμα περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Ορίστε τα `STRAPI_URL` και `STRAPI_API_TOKEN` στο περιβάλλον της εφαρμογής Next.js, για παράδειγμα στο `.env.local`. Αν ο ρόλος Public έχει την άδεια `find`, αφαιρέστε την επιλογή `headers`. Αντικαταστήστε το `https://example.com/articles/` με το δημόσιο URL των σελίδων των άρθρων σας.

- Το `urlId` ταυτοποιεί το νήμα σχολίων. Ορίζεται στο `documentId` της καταχώρησης.
- Το `url` είναι ο σύνδεσμος προς τη σελίδα που χρησιμοποιεί το FastComments στις ειδοποιήσεις.
- Το `key` κάνει το React να προσαρτήσει ένα νέο widget όταν ο αναγνώστης μεταβαίνει από μια καταχώρηση σε άλλη.
- Το component `FastComments` δηλώνει το `'use client'` από μόνο του, ώστε να μπορεί να εμφανιστεί από ένα Server Component χωρίς wrapper.

Στο Next.js 14 και προηγούμενες εκδόσεις, το `params` είναι ένα απλό αντικείμενο αντί για Promise, και το `await` σε αυτό επιστρέφει το ίδιο αντικείμενο.

#### Λογαριασμοί ΕΕ

Αν ο λογαριασμός σας στο FastComments βρίσκεται στην περιοχή της ΕΕ, προσθέστε `region="eu"` στο component `FastComments`.