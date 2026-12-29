Οι επιλογές στυλ και του widget περιγράφονται στην [Τεκμηρίωση Προσαρμογής](/guide-customizations-and-configuration.html).

Οι επιλογές που ορίζονται σε κώδικα τοποθετούνται στο αντικείμενο μέσα στο `window.fcConfigs` στο Smart Snippet, δίπλα στο `tenantId`. Οι επιλογές που δεν απαιτούν κώδικα μπορούν να οριστούν στο [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget), χωρίς επεξεργασία του snippet.

## Σκούρα Φόντα

Το widget ανιχνεύει ένα σκούρο φόντο σελίδας και μεταβαίνει σε ανοιχτό κείμενο. Εάν η ανίχνευση δεν ταιριάζει με τον σχεδιασμό του blog, ορίστε το `hasDarkBackground` στον κώδικα. Δείτε [Υποστήριξη Σκούρων Φόντων](/guide-customizations-and-configuration.html#has-dark-background).

## Προσαρμοσμένο CSS

Το widget αποδίδεται μέσα σε ένα iframe, επομένως οι ρυθμίσεις σχεδίασης του blog στο DropInBlog και το CSS του ιστότοπού σας δεν εφαρμόζονται σε αυτό. Προσθέστε στυλ για το widget κάτω από `Custom CSS` στο Widget Customization UI, ή περάστε τα με την επιλογή `customCSS`. Δείτε [Προσαρμοσμένο Στυλ](/guide-customizations-and-configuration.html#custom-css).