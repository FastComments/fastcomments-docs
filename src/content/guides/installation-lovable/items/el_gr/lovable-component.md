Ανοίξτε την καρτέλα `Code` στη γραμμή εργαλείων του project για να δείτε τα αρχεία του project. Οι `dependencies` στο `package.json` πρέπει να περιλαμβάνουν τα `fastcomments-react` και `lodash`.

Το αρχείο του component πρέπει να αντιστοιχεί στον παρακάτω κώδικα:

[inline-code-attrs-start title = 'src/components/Comments.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { lazy, Suspense, useEffect, useState } from 'react';

const CommentWidget = lazy(() =>
    import('fastcomments-react').then((module) => ({ default: module.FastCommentsCommentWidget }))
);

interface CommentsProps {
    urlId: string;
    url: string;
    pageTitle?: string;
}

export function Comments({ urlId, url, pageTitle }: CommentsProps) {
    const [isMounted, setIsMounted] = useState(false);

    useEffect(() => {
        setIsMounted(true);
    }, []);

    if (!isMounted) {
        return null;
    }

    return (
        <Suspense fallback={null}>
            <CommentWidget tenantId="demo" urlId={urlId} url={url} pageTitle={pageTitle} />
        </Suspense>
    );
}
[inline-code-end]

Η τιμή `tenantId` πρέπει να είναι το δικό σας tenant ID. Με το `demo`, το widget φορτώνει τον δημόσιο δοκιμαστικό λογαριασμό demo του FastComments.

Αν ο λογαριασμός σας στο FastComments βρίσκεται στην περιοχή της ΕΕ, προσθέστε `region="eu"` στο `CommentWidget`.

#### Απόδοση στον διακομιστή

Οι εφαρμογές Lovable που δημιουργήθηκαν στις 13 Μαΐου 2026 ή αργότερα χρησιμοποιούν το TanStack Start, το οποίο αποδίδει τις σελίδες στον διακομιστή. Στους χώρους εργασίας Enterprise, η ημερομηνία είναι η 22η Ιουνίου 2026. Οι παλαιότερες εφαρμογές χρησιμοποιούν React και Vite και αποδίδουν τις σελίδες στον browser. Για να δείτε ποια περίπτωση ισχύει για ένα project, ανοίξτε το `package.json` στην καρτέλα `Code`. Οι νεότερες εφαρμογές περιλαμβάνουν το `@tanstack/react-start`.

Το widget σχολίων εκτελείται στον browser. Το component εισάγει το `fastcomments-react` αφού έχει γίνει mount, ώστε το πακέτο να μην φορτώνεται κατά την απόδοση της σελίδας στον διακομιστή. Το ίδιο component λειτουργεί και στα δύο είδη εφαρμογών.

#### Διόρθωση του component

Αν το παραγόμενο component είναι διαφορετικό, για παράδειγμα επειδή εισάγει το `fastcomments-react` στην κορυφή του αρχείου, επικολλήστε τον παραπάνω κώδικα στη συνομιλία του project και ζητήστε από το Lovable να τον χρησιμοποιήσει για το `src/components/Comments.tsx`.

Το αρχείο μπορεί επίσης να επεξεργαστεί απευθείας:

- Στην καρτέλα `Code`, σε επί πληρωμή πλάνο. Κάντε κλικ στο αρχείο, πραγματοποιήστε την αλλαγή και κάντε κλικ στο `Save`. Στο δωρεάν πλάνο, ο επεξεργαστής κώδικα είναι μόνο για ανάγνωση.
- Σε ένα συνδεδεμένο αποθετήριο GitHub. Το Lovable συγχρονίζει τις αλλαγές που προωθούνται στο ενεργό branch πίσω στο project. Οι συνδέσεις με το github.com είναι διαθέσιμες σε όλα τα πλάνα του Lovable.