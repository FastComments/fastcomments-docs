Ένα boolean πεδίο στον τύπο εγγράφου επιτρέπει στους συντάκτες να απενεργοποιούν τα σχόλια για μεμονωμένα έγγραφα. Το frontend διαβάζει το πεδίο και εμφανίζει το widget μόνο όταν τα σχόλια είναι ενεργοποιημένα.

#### Προσθήκη του Πεδίου στο Schema

Προσθέστε ένα πεδίο `commentsEnabled` στο schema του τύπου εγγράφου στο Studio project σας:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // υπάρχοντα πεδία όπως title και slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

Το `initialValue` ορίζει το πεδίο σε `true` για έγγραφα που δημιουργούνται στο Studio μετά την προσθήκη του πεδίου. Τα υπάρχοντα έγγραφα δεν περιέχουν το κλειδί `commentsEnabled` μέχρι ένας συντάκτης να ορίσει το πεδίο, και το GROQ επιστρέφει `null` για το ελλιπές κλειδί.

#### Έλεγχος του Πεδίου στο Frontend

Προσθέστε το πεδίο στην προβολή GROQ:

[inline-code-attrs-start title = 'Ερώτημα GROQ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Στη σελίδα Next.js από το Βήμα 2, εμφανίστε το component `FastComments` μόνο όταν το πεδίο δεν είναι `false`:

[inline-code-attrs-start title = 'Υπό Συνθήκη Εμφάνιση'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω απόσπασμα περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Ο έλεγχος χρησιμοποιεί `!== false` ώστε έγγραφα χωρίς τιμή για το πεδίο να εξακολουθούν να εμφανίζουν σχόλια. Για να αποκρύψετε τα σχόλια σε έγγραφα χωρίς τιμή αντί αυτού, χρησιμοποιήστε `post.commentsEnabled === true`.

Η απόκρυψη του widget δεν διαγράφει τα υπάρχοντα σχόλια του εγγράφου. Εμφανίζονται ξανά όταν το πεδίο οριστεί ξανά σε `true`.