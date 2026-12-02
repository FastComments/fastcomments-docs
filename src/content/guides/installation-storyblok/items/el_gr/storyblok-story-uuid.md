Το Content Delivery API επιστρέφει δύο αναγνωριστικά για κάθε story:

- `uuid`: το μοναδικό αναγνωριστικό του story στον χώρο, για παράδειγμα `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: το παλαιού τύπου αριθμητικό ID του story. Το Storyblok το διατηρεί στις απαντήσεις του API για υπάρχουσες ενσωματώσεις και συνιστά το `uuid` για νέα projects.

Χρησιμοποιήστε το `uuid` του story ως FastComments `urlId`. Το `full_slug` ενός story περιλαμβάνει τη διαδρομή του γονικού φακέλου του, οπότε αλλάζει όταν ένας συντάκτης επεξεργάζεται το slug ή μετακινεί το story σε άλλον φάκελο. Το `uuid` δεν εξαρτάται από το slug ή τον φάκελο, οπότε το νήμα σχολίων παραμένει συνδεδεμένο με το story όταν αλλάζει το URL του.

Η τρέχουσα ρύθμιση Next.js του Storyblok χρησιμοποιεί το πακέτο `@storyblok/api-client` για το Content Delivery API και το `@storyblok/react` για την απόδοση των blocks:

[inline-code-attrs-start title = 'Εγκατάσταση των πακέτων Storyblok'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

Ο API client δημιουργείται στο `src/lib/storyblok.js`, όπως στον οδηγό Next.js του Storyblok:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Η περιοχή του Storyblok space σας: eu, us, ap, ca ή cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

Το `apiClient.stories.get` δέχεται το full slug ενός story, το αριθμητικό ID ή το UUID του, και επιστρέφει ένα αντικείμενο με τις ιδιότητες `data` και `error`. Το story βρίσκεται στο `data.story`, και το UUID του είναι το `data.story.uuid`:

[inline-code-attrs-start title = 'Ανάγνωση του UUID του story'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

Το `version: 'published'` επιστρέφει τη δημοσιευμένη έκδοση του story. Το αίτημα με `version: 'draft'` απαιτεί preview access token.

Τα projects που χρησιμοποιούν το παλαιότερο πακέτο `storyblok-js-client` λαμβάνουν το ίδιο αντικείμενο story από το `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, στο `data.story`.