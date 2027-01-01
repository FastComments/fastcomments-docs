Document360 में एक वैकल्पिक Content Security Policy (CSP) सेटिंग है जो यह सीमित करती है कि नॉलेज बेस साइट कौन से बाहरी संसाधन लोड कर सकती है। यदि यह सक्षम है, तो नीति में FastComments डोमेन जोड़ें। यदि यह सक्षम नहीं है, तो कोई बदलाव आवश्यक नहीं है।

1. नॉलेज बेस पोर्टल में, `Settings` > `Knowledge base site` > `Security` पर जाएं।
2. `Script source` फ़ील्ड में `https://cdn.fastcomments.com` जोड़ें।
3. `Frame source` फ़ील्ड में `https://fastcomments.com` जोड़ें।
4. `Save` पर क्लिक करें।

किसी फ़ील्ड में एकाधिक डोमेन को कॉमा से अलग करें।

EU क्षेत्र में FastComments खातों के लिए, `https://cdn-eu.fastcomments.com` और `https://eu.fastcomments.com` का उपयोग करें।

यदि विजेट दिखाई नहीं देता है, तो किसी आर्टिकल पेज पर ब्राउज़र डेवलपर कंसोल खोलें और `Content-Security-Policy` का उल्लेख करने वाले संदेशों की जांच करें।