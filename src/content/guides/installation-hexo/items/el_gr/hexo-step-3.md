Τα scripts φορτώνονται όταν ξεκινά το Hexo. Αν το `hexo server` εκτελείται ήδη, σταματήστε το και ξεκινήστε το ξανά ώστε να φορτώσει το `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Εκκίνηση του Τοπικού Server'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Ανοίξτε μια ανάρτηση στο `http://localhost:4000/` για να ελέγξετε ότι το widget σχολίων εμφανίζεται κάτω από το περιεχόμενο της ανάρτησης.

Όταν το widget εμφανίζεται όπως αναμένεται, δημιουργήστε και αναπτύξτε τον ιστότοπο με τη συνήθη ροή εργασίας σας, για παράδειγμα:

[inline-code-attrs-start title = 'Δημιουργία και Ανάπτυξη'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

Το `hexo clean` αφαιρεί το αρχείο cache και τα προηγουμένως δημιουργημένα αρχεία, ώστε όλες οι αναρτήσεις να ξαναδημιουργηθούν με το νέο script.