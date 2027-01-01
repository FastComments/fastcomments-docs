Αν οι επισκέπτες συνδέονται στην εφαρμογή σας στο Lovable, το Secure SSO τους επιτρέπει να σχολιάζουν με τον λογαριασμό της εφαρμογής τους. Το στοιχείο `CommentWidget` λαμβάνει τότε επίσης μια ιδιότητα `sso` που περιέχει υπογεγραμμένα δεδομένα για τον χρήστη. Η μορφή περιγράφεται στην [τεκμηρίωση Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

Η υπογραφή είναι ένα hash HMAC-SHA256 που δημιουργείται με το [API secret του FastComments](https://fastcomments.com/auth/my-account/api-secret). Πρέπει να δημιουργείται σε κώδικα διακομιστή:

- Νεότερες εφαρμογές Lovable, που χρησιμοποιούν TanStack Start, εκτελούν κώδικα διακομιστή ως server functions στην εφαρμογή.
- Παλαιότερες εφαρμογές React και Vite εκτελούν κώδικα διακομιστή ως edge functions.

Μην βάλετε το API secret σε ένα component, σε οποιονδήποτε άλλο κώδικα που εκτελείται στον browser, ή σε μήνυμα στη συνομιλία του project. Προσθέστε το στο Lovable στο `More` → `Secrets`. Μην το αποθηκεύσετε σε μεταβλητή που ξεκινά με `VITE_`, επειδή το Lovable συμπεριλαμβάνει αυτές τις τιμές στον κώδικα του browser.

Αφού προσθέσετε το secret με το όνομα `FASTCOMMENTS_API_SECRET`, περιγράψτε τη λειτουργία στη συνομιλία του project:

[inline-code-attrs-start title = 'Prompt για Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Ελέγξτε τον παραγόμενο κώδικα πριν τη δημοσίευση. Το API secret πρέπει να διαβάζεται μόνο σε κώδικα διακομιστή, και ο χρήστης πρέπει να προέρχεται από τη server-side συνεδρία. Μια συνάρτηση που υπογράφει στοιχεία χρήστη που στέλνονται από τον browser θα επέτρεπε σε έναν επισκέπτη να σχολιάζει ως άλλος χρήστης.