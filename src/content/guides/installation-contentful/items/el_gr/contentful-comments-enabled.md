Για να επιτρέψετε στους συντάκτες να ενεργοποιούν ή να απενεργοποιούν τα σχόλια για μεμονωμένες καταχωρήσεις, προσθέστε ένα Boolean πεδίο στον τύπο περιεχομένου και ελέγξτε το στο frontend πριν από την εμφάνιση του widget.

#### Προσθήκη του Πεδίου στο Μοντέλο Περιεχομένου

1. Στην εφαρμογή web του Contentful, μεταβείτε στην καρτέλα Content model και ανοίξτε τον τύπο περιεχομένου, για παράδειγμα Blog Post.
2. Κάντε κλικ στο Add field και επιλέξτε Boolean.
3. Εισάγετε `Comments Enabled` ως όνομα και ελέγξτε ότι το ID του πεδίου είναι `commentsEnabled`.
4. Κάντε κλικ στο Add and configure. Προαιρετικά, ορίστε μια προεπιλεγμένη τιμή στην καρτέλα Default value. Το Contentful εφαρμόζει τις προεπιλεγμένες τιμές στις καταχωρήσεις κατά τη δημιουργία τους.
5. Κάντε κλικ στο Confirm και μετά στο Save για να αποθηκεύσετε τον τύπο περιεχομένου.

#### Έλεγχος του Πεδίου στο Frontend

Η ακόλουθη έκδοση της σελίδας Next.js εμφανίζει το widget εκτός αν το πεδίο `commentsEnabled` της καταχώρησης είναι `false`. Καταχωρήσεις που δημιουργήθηκαν πριν από την ύπαρξη του πεδίου και δεν έχουν τιμή για αυτό, εμφανίζουν σχόλια.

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

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω απόσπασμα περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Για να εμφανίζονται σχόλια μόνο σε καταχωρήσεις όπου ένας συντάκτης έχει ορίσει το πεδίο σε `true`, χρησιμοποιήστε το `post.fields.commentsEnabled === true` αντί αυτού.

Η απόκρυψη του widget δεν διαγράφει τα σχόλια της καταχώρησης. Όταν το πεδίο επανέλθει, το υπάρχον νήμα εμφανίζεται ξανά επειδή εξακολουθεί να είναι αποθηκευμένο κάτω από το ID της καταχώρησης.

Για να επιτρέψετε την ανάγνωση υπαρχόντων σχολίων αποτρέποντας παράλληλα νέα, διατηρήστε το widget και περάστε το `readonly={true}` στο component αντί να το αποκρύψετε. Δείτε [Αποτροπή Νέων Απαντήσεων & Απενεργοποίηση Ψήφων](/guide-customizations-and-configuration.html#readonly).