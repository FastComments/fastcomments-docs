Το template χρησιμοποιεί το slug του άρθρου ως το [urlId](/guide-customizations-and-configuration.html#url-id) του νήματος σχολίων του. Το νήμα παραμένει συνδεδεμένο με το άρθρο όταν αλλάζει η ημερομηνία ή η κατηγορία του, ή όταν αλλάζετε τη ρύθμιση `ARTICLE_URL`.

#### Αλλαγή ενός Slug

Από προεπιλογή, το Pelican δημιουργεί το slug από τον τίτλο όταν ένα άρθρο δεν ορίζει ένα. Η αλλαγή του τίτλου αλλάζει τότε το slug, και το άρθρο φορτώνει ένα νέο, κενό νήμα. Ορίστε το πεδίο `Slug` στα μεταδεδομένα του άρθρου για να παραμείνει το slug σταθερό:

[inline-code-attrs-start title = 'Άρθρο με Σταθερό Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Τα σχόλια που δημοσιεύτηκαν υπό ένα προηγούμενο slug διατηρούνται υπό αυτό το slug.

#### Μεταφρασμένα Άρθρα

Το Pelican θεωρεί τα άρθρα με το ίδιο slug και διαφορετικές τιμές `lang` ως μεταφράσεις το ένα του άλλου. Επειδή οι μεταφράσεις μοιράζονται το ίδιο slug, όλες οι γλωσσικές εκδοχές ενός άρθρου εμφανίζουν το ίδιο νήμα σχολίων.

Για να δώσετε σε κάθε γλώσσα το δικό της νήμα, αντικαταστήστε τη γραμμή `urlId` στο `theme_overrides/article.html` με το εξής:

[inline-code-attrs-start title = 'Ένα Νήμα ανά Γλώσσα'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Κάντε αυτή την επιλογή πριν ο ιστότοπος λάβει σχόλια. Η αλλαγή της μορφής του `urlId` αργότερα αποσυνδέει τα άρθρα από τα υπάρχοντα νήματά τους.

Αν ορίσετε το `ARTICLE_TRANSLATION_ID` σε πεδίο άλλο από το `slug`, οι μεταφράσεις μπορούν να έχουν διαφορετικά slugs, και κάθε slug έχει το δικό του νήμα.