स्मार्ट स्निपेट उन साइटों पर काम करता है जो DropInBlog को उसके JS एम्बेड के साथ जोड़ती हैं, यानी DropInBlog में `Code & Layout` से `Blog Script` और `Blog Container`। यह अनुशंसित विधि है, क्योंकि DropInBlog कमेंट सेक्शन को सीधे पोस्ट कंटेंट के बाद रखता है।

JS एम्बेड का उपयोग करने वाली साइट इसके बजाय FastComments कोड को अपने पेज पर, DropInBlog कोड के बगल में जोड़ सकती है। इसका उपयोग तब करें जब कमेंट सेक्शन को ब्लॉग कंटेनर के बाहर रखना हो, उदाहरण के लिए पेज लेआउट के उस हिस्से में जिसे DropInBlog रेंडर नहीं करता। दोनों विधियाँ एक साथ उपयोग न करें, अन्यथा कमेंट सेक्शन दो बार जुड़ जाएगा।

DropInBlog पोस्ट सूची और हर पोस्ट को उसी पेज पर दिखाता है, और पोस्ट को एड्रेस में `?p=` और पोस्ट का स्लैग जोड़कर खोलता है। निम्नलिखित कोड केवल तब कमेंट सेक्शन लोड करता है जब एड्रेस में `?p=` हो, इसलिए पोस्ट सूची और कैटेगरी पेजों पर कमेंट सेक्शन नहीं दिखता। यदि ब्लॉग साफ़ पोस्ट URLs के लिए DropInBlog का SEO Supercharger उपयोग करता है, तो एड्रेस में `?p=` नहीं होता, इसलिए उस स्थिति में स्मार्ट स्निपेट का उपयोग करें।

कोड को ब्लॉग पेज के HTML में, सीधे `Blog Container` के बाद पेस्ट करें:

[inline-code-attrs-start title = 'FastComments के साथ DropInBlog JS एम्बेड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

पहली पंक्ति `Blog Container` है जो पहले से पेज पर मौजूद है। DropInBlog का `Blog Script` जहाँ है वहीं रहने दें।

इस विधि में कमेंट सेक्शन DropInBlog द्वारा पोस्ट के लिए रेंडर की गई सभी चीज़ों के नीचे दिखाई देता है, जिसमें `Back to Blog` लिंक और संबंधित पोस्ट शामिल हैं। इसे सीधे पोस्ट कंटेंट के बाद दिखाने के लिए, स्मार्ट स्निपेट का उपयोग करें।