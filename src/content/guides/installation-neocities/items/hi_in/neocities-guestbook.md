गेस्टबुक एक ऐसा पेज होता है जिसमें एक ही कमेंट थ्रेड होता है जिस पर विज़िटर साइन करते हैं। Neocities पर यह एक अलग HTML फ़ाइल होती है जिसमें FastComments विजेट होता है।

1. Neocities [Dashboard](https://neocities.org/dashboard) पर, `New File` पर क्लिक करें।
2. `guestbook.html` दर्ज करें और `Create` पर क्लिक करें।
3. `guestbook.html` पर होवर करें और `Edit` पर क्लिक करें।
4. फ़ाइल की सामग्री को निम्नलिखित पेज से बदल दें।
5. `Save` पर क्लिक करें।

[inline-code-attrs-start title = 'Neocities गेस्टबुक पेज'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

यह पेज साइट पर `/guestbook` पर प्रकाशित होता है। अन्य पेजों से इसका लिंक दें, उदाहरण के लिए `<a href="/guestbook">Guestbook</a>` के साथ।

कोड तीन विकल्प सेट करता है:

- `urlId: 'guestbook'` थ्रेड को एक स्थिर पहचानकर्ता देता है। फ़ाइल का नाम बदलने या उसे हटाने पर भी एंट्रीज़ गेस्टबुक से जुड़ी रहती हैं।
- `defaultSortDirection: 'NF'` सबसे नई एंट्रीज़ पहले दिखाता है।
- `showLiveRightAway: true` विज़िटर के साइन करते ही नई एंट्रीज़ को पेज पर जोड़ देता है। इसके बिना, नई एंट्रीज़ "Show 2 New Comments" जैसे बटन के पीछे रोक दी जाती हैं। देखें [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away)।

किसी मौजूदा पेज में गेस्टबुक जोड़ने के लिए, केवल `<div>` और दो `<script>` टैग उस पेज में पेस्ट करें।

एंट्रीज़ को FastComments डैशबोर्ड के [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) पेज से प्रबंधित किया जाता है। नई एंट्रीज़ को अनुमोदन तक रोकने के लिए, देखें [How Approvals Work](/guide-moderation.html#moderation-approvals)।

[Modern Guestbook](https://fastcomments.com/modern-guestbook) पेज बताता है कि FastComments गेस्टबुक क्या प्रदान करता है और अन्य वेबसाइट प्लेटफ़ॉर्म के लिए वही कोड दिखाता है।