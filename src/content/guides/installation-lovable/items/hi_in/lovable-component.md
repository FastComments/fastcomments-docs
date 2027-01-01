प्रोजेक्ट टूलबार में `Code` टैब खोलें और प्रोजेक्ट की फ़ाइलें देखें। `package.json` की `dependencies` में `fastcomments-react` और `lodash` सूचीबद्ध होने चाहिए।

कंपोनेंट फ़ाइल निम्नलिखित कोड के समतुल्य होनी चाहिए:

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

`tenantId` का मान आपकी अपनी टेनेंट आईडी होनी चाहिए। `demo` के साथ, विजेट सार्वजनिक FastComments डेमो खाता लोड करता है।

यदि आपका FastComments खाता EU क्षेत्र में है, तो `CommentWidget` में `region="eu"` जोड़ें।

#### सर्वर रेंडरिंग

13 मई, 2026 या उसके बाद बनाए गए Lovable ऐप TanStack Start का उपयोग करते हैं, जो पेजों को सर्वर पर रेंडर करता है। Enterprise वर्कस्पेस में यह तारीख 22 जून, 2026 है। पुराने ऐप React और Vite का उपयोग करते हैं और पेजों को ब्राउज़र में रेंडर करते हैं। यह देखने के लिए कि प्रोजेक्ट किसका उपयोग करता है, `Code` टैब में `package.json` खोलें। नए ऐप `@tanstack/react-start` सूचीबद्ध करते हैं।

कमेंट विजेट ब्राउज़र में चलता है। कंपोनेंट माउंट होने के बाद ही `fastcomments-react` को इंपोर्ट करता है, इसलिए सर्वर द्वारा पेज रेंडर किए जाने के समय यह पैकेज लोड नहीं होता। वही कंपोनेंट दोनों प्रकार के ऐप में काम करता है।

#### कंपोनेंट को ठीक करना

यदि जनरेट किया गया कंपोनेंट भिन्न है, उदाहरण के लिए क्योंकि वह फ़ाइल के शीर्ष पर `fastcomments-react` को इंपोर्ट करता है, तो ऊपर दिया गया कोड प्रोजेक्ट चैट में पेस्ट करें और Lovable से कहें कि वह इसे `src/components/Comments.tsx` के लिए उपयोग करे।

फ़ाइल को सीधे भी संपादित किया जा सकता है:

- `Code` टैब में, सशुल्क प्लान पर। फ़ाइल में क्लिक करें, बदलाव करें, और `Save` पर क्लिक करें। Free प्लान पर कोड एडिटर केवल-पढ़ने के लिए होता है।
- किसी कनेक्टेड GitHub रिपॉजिटरी में। Lovable सक्रिय ब्रांच पर पुश किए गए बदलावों को प्रोजेक्ट में वापस सिंक करता है। github.com से कनेक्शन सभी Lovable प्लान पर उपलब्ध हैं।