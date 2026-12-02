Κάθε έγγραφο του Sanity έχει ένα `_id`, και το ID δεν μπορεί να τροποποιηθεί μετά τη δημιουργία του εγγράφου. Η χρήση του `_id` ως thread ID του FastComments διατηρεί τα σχόλια συνδεδεμένα με το έγγραφο όταν αλλάζουν το slug, ο τίτλος ή το URL του.

Το frontend συνήθως φορτώνει ένα έγγραφο μέσω του slug του. Τα παραδείγματα σε αυτόν τον οδηγό χρησιμοποιούν έναν τύπο εγγράφου με όνομα `post` με ένα πεδίο `slug`. Αντικαταστήστε τα με τα ονόματα του δικού σας τύπου εγγράφου και πεδίου.

Δημιουργήστε έναν client με το `@sanity/client`, για παράδειγμα στο `sanity/client.ts`. Αντικαταστήστε το project ID και το dataset με τις τιμές του Sanity project σας:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Υποβάλετε ερώτημα για το έγγραφο μέσω του slug και επιλέξτε το `_id` του με GROQ:

[inline-code-attrs-start title = 'Ανάκτηση ανάρτησης μέσω slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Πρόχειρα και το δημοσιευμένο `_id`

Το Sanity αποθηκεύει ένα μη δημοσιευμένο πρόχειρο ως ξεχωριστό έγγραφο του οποίου το ID είναι το δημοσιευμένο ID με το πρόθεμα `drafts.`, για παράδειγμα `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. Το `_id` του δημοσιευμένου εγγράφου δεν έχει πρόθεμα. Το frontend πρέπει να χρησιμοποιεί το δημοσιευμένο `_id` ώστε το πρόχειρο και η δημοσιευμένη σελίδα να εμφανίζουν το ίδιο thread.

- Με έκδοση API `2025-02-19` και νεότερη, τα ερωτήματα χρησιμοποιούν την προοπτική `published` από προεπιλογή και επιστρέφουν μόνο δημοσιευμένα έγγραφα, οπότε το `_id` δεν έχει πρόθεμα.
- Με την προοπτική `drafts`, που χρησιμοποιείται για προεπισκοπήσεις, το `_id` είναι το δημοσιευμένο ID και το ID του προχείρου βρίσκεται στο `_originalId`.
- Με την προοπτική `raw`, που είναι η προεπιλογή για εκδόσεις API πριν από το `2025-02-19`, ένα πιστοποιημένο ερώτημα μπορεί να επιστρέψει πρόχειρα έγγραφα μαζί με τα δημοσιευμένα. Ορίστε `perspective: 'published'` στο `createClient`, ή αφαιρέστε το πρόθεμα `drafts.` από το `_id` πριν το περάσετε στο FastComments.