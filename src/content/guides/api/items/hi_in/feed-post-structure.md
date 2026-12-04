एक `FeedPost` ऑब्जेक्ट FastComments फ़ीड में एक पोस्ट को दर्शाता है। फ़ीड पोस्टों की एक स्ट्रीम होती है जिनकी अपनी कमेंट थ्रेड्स होती हैं, और इन्हें Feed विजेट द्वारा रेंडर किया जाता है। हर पोस्ट का एक लेखक, वैकल्पिक रिच कंटेंट, मीडिया और लिंक होते हैं, और इसे टैग किया जा सकता है ताकि फ़ीड को फ़िल्टर किया जा सके।

`FeedPost` ऑब्जेक्ट की संरचना इस प्रकार है:

[inline-code-attrs-start title = 'FeedPost संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. पोस्ट लिस्ट करने पर यह id के रूप में लौटाया जाता है। **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** पोस्ट के लेखक FastComments या SSO यूज़र की id। **/
    fromUserId?: string
    /** सेट न होने पर यूज़र से भरा जाता है। **/
    fromUserDisplayName?: string | null
    /** READONLY. यूज़र से भरा जाता है। **/
    fromUserAvatar?: string | null
    /** फ़ीड फ़िल्टर करने के लिए उपयोग किया जाता है। **/
    tags?: string[]
    /** आपके अपने उपयोग के लिए संग्रहीत। फ़ीड हमेशा नवीनतम पहले क्रम में होते हैं। **/
    weight?: number
    /** आपके अपने उपयोग के लिए मुक्त-रूप के key/value जोड़े। **/
    meta?: Record<string, string>
    /** सैनिटाइज़ किया गया HTML। **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. रिएक्शन प्रकार से गिनती। **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** क्लिक करने पर मीडिया आइटम कहाँ लिंक होता है। **/
    linkUrl?: string
    /** प्रत्येक रेंडिशन के लिए एक प्रविष्टि। विजेट सबसे उपयुक्त चुनता है। **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** लिंक का टेक्स्ट, जैसे "Sign up now"। **/
    text?: string
    /** लिंक के साथ दिखाई जाने वाली एक शीर्षक। **/
    title?: string
    /** लिंक के साथ दिखाई जाने वाला विवरण। **/
    description?: string
    url?: string
}
[inline-code-end]

नोट्स:

- इनमें से कुछ फ़ील्ड `READONLY` चिह्नित हैं - ये API द्वारा लौटाए जाते हैं लेकिन सेट नहीं किए जा सकते।
- किसी पोस्ट पर कमेंट्स सामान्य कमेंट्स होते हैं जिनका `urlId` `post:` होता है जिसके बाद पोस्ट id होती है। किसी पोस्ट पर कमेंट्स पढ़ने या बनाने के लिए Comment API के साथ उस मान का उपयोग करें।