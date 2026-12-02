Κάθε εγγραφή του Contentful έχει ένα μοναδικό ID στην ιδιότητα `sys.id`. Οι ιδιότητες `sys` του Contentful δεν μπορούν να επεξεργαστούν, οπότε το ID παραμένει το ίδιο όταν ένας συντάκτης αλλάζει το slug, τον τίτλο ή οποιοδήποτε άλλο πεδίο της εγγραφής. Η διαβίβαση του `sys.id` στο FastComments ως `urlId` διατηρεί το νήμα σχολίων της εγγραφής συνδεδεμένο με την εγγραφή όταν αλλάζει το slug ή η δομή URL του ιστότοπου.

Τα παραδείγματα σε αυτόν τον οδηγό χρησιμοποιούν τη βιβλιοθήκη JavaScript του Contentful, `contentful`, η οποία εκτελείται σε Node.js και στον browser:

[inline-code-attrs-start title = 'Εγκατάσταση της βιβλιοθήκης Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Η παρακάτω ενότητα δημιουργεί έναν πελάτη για το Content Delivery API και αναζητά μια εγγραφή άρθρου blog βάσει του slug της. Υποθέτει έναν τύπο περιεχομένου με ID `blogPost` που έχει πεδίο `slug`. Το space ID και το access token του Content Delivery API διαβάζονται από μεταβλητές περιβάλλοντος.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

Η `getEntries` επιστρέφει μια συλλογή της οποίας ο πίνακας `items` περιέχει τις αντίστοιχες εγγραφές. Κάθε εγγραφή έχει ένα αντικείμενο `sys`, που περιέχει το ID, και ένα αντικείμενο `fields` με τις τιμές των πεδίων του τύπου περιεχομένου. Για την εγγραφή που επιστράφηκε παραπάνω, το ID του νήματος σχολίων είναι το `entry.sys.id`, για παράδειγμα `5PeGS2SoZGSa4GuiQsigQu`.

Απαιτήσεις του Content Delivery API που ισχύουν για αυτό το ερώτημα:

- Το `content_type` είναι υποχρεωτικό whenever το ερώτημα φιλτράρει βάσει `fields`.
- Το φίλτρο ισότητας `'fields.slug': slug` δεν λειτουργεί σε πεδία μεγάλου κειμένου (τύπος API `Text`). Το πεδίο slug πρέπει να είναι πεδίο σύντομου κειμένου (τύπος API `Symbol`).