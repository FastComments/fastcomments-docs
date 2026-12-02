Αντιγράψτε τον παρακάτω κώδικα στο αναδυόμενο παράθυρο `Custom Code`:

[inline-code-attrs-start title = 'Απόσπασμα FastComments για το Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Use a different value in each lesson.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // A cross-origin frame cannot read the parent page; keep the frame's values.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Αν το απόσπασμα περιέχει `tenantId: 'demo'`, δεν έχετε συνδεθεί στο FastComments. Συνδεθείτε και αντιγράψτε ξανά το απόσπασμα, ή αντικαταστήστε το `demo` με το tenant ID σας.

### Ορισμός του Lesson ID

Αλλάξτε το `my-course-lesson-1` σε μια τιμή μοναδική για το μάθημα, όπως το όνομα του μαθήματος ακολουθούμενο από τον αριθμό του μαθήματος. Κάθε μάθημα που χρησιμοποιεί την ίδια τιμή εμφανίζει το ίδιο νήμα σχολίων.

Το απόσπασμα ορίζει το `urlId` ρητά αντί να το εξάγει από τη διεύθυνση της σελίδας. Έτσι, το νήμα σχολίων κάθε μαθήματος παραμένει ξεχωριστό, είτε το Teachable εμφανίζει το μπλοκ Custom Code απευθείας στη σελίδα του μαθήματος είτε μέσα σε ένα frame. Οι τιμές `url` και `pageTitle`, οι οποίες χρησιμοποιούνται για τη σύνδεση των σχολίων στα email ειδοποιήσεων και στα εργαλεία διαχείρισης με το μάθημα, διαβάζονται από τη σελίδα του μαθήματος όταν ο browser το επιτρέπει.

Μόλις επικολληθεί ο κώδικας, κάντε κλικ στο `Save`.