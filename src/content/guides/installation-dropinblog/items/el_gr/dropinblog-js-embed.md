Το Smart Snippet λειτουργεί σε ιστότοπους που προσθέτουν το DropInBlog με το JS embed του, δηλαδή τα `Blog Script` και `Blog Container` από το `Code & Layout` στο DropInBlog. Αυτή είναι η προτεινόμενη μέθοδος, επειδή το DropInBlog τοποθετεί την ενότητα σχολίων αμέσως μετά το περιεχόμενο της ανάρτησης.

Ένας ιστότοπος που χρησιμοποιεί το JS embed μπορεί αντί αυτού να προσθέσει τον κώδικα FastComments στη δική του σελίδα, δίπλα στον κώδικα DropInBlog. Χρησιμοποιήστε το όταν η ενότητα σχολίων πρέπει να τοποθετηθεί εκτός του container του blog, για παράδειγμα σε ένα τμήμα της διάταξης της σελίδας που το DropInBlog δεν αποδίδει. Μη χρησιμοποιείτε και τις δύο μεθόδους, διαφορετικά η ενότητα σχολίων προστίθεται δύο φορές.

Το DropInBlog εμφανίζει τη λίστα αναρτήσεων και κάθε ανάρτηση στην ίδια σελίδα, και ανοίγει μια ανάρτηση προσθέτοντας `?p=` και το slug της ανάρτησης στη διεύθυνση. Ο παρακάτω κώδικας φορτώνει την ενότητα σχολίων μόνο όταν η διεύθυνση περιέχει `?p=`, οπότε η λίστα αναρτήσεων και οι σελίδες κατηγοριών δεν εμφανίζουν μία. Αν το blog χρησιμοποιεί το SEO Supercharger του DropInBlog για καθαρές διευθύνσεις URL αναρτήσεων, οι διευθύνσεις δεν περιέχουν `?p=`, οπότε χρησιμοποιήστε αντ' αυτού το Smart Snippet.

Επικολλήστε τον κώδικα στο HTML της σελίδας του blog, αμέσως μετά το `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS Embed With FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Η πρώτη γραμμή είναι το `Blog Container` που υπάρχει ήδη στη σελίδα. Κρατήστε το `Blog Script` από το DropInBlog εκεί που βρίσκεται.

Με αυτή τη μέθοδο η ενότητα σχολίων εμφανίζεται κάτω από όλα όσα αποδίδει το DropInBlog για την ανάρτηση, συμπεριλαμβανομένου του συνδέσμου `Back to Blog` και των σχετικών αναρτήσεων. Για να εμφανίζεται αμέσως μετά το περιεχόμενο της ανάρτησης, χρησιμοποιήστε το Smart Snippet.