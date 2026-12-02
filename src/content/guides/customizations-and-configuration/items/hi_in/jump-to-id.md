[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

*jumpToId* को किसी कमेंट के id पर सेट करें ताकि विजेट लोड होने पर उस कमेंट तक स्क्रॉल किया जा सके। विजेट उस पेज को लोड करता है जिस पर कमेंट है, और यदि ऊपर के रिप्लाई कोलैप्स हैं तो उन्हें विस्तारित (expand) करता है।

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'किसी कमेंट पर स्क्रॉल करना'; code-example-end]

उस कमेंट का रिप्लाई बॉक्स भी खोलने और कर्सर को उसमें रखने के लिए, *openReply* को true पर सेट करें:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'किसी कमेंट का रिप्लाई बॉक्स खोलना'; code-example-end]

*jumpToId* के बिना *openReply* का कोई प्रभाव नहीं होता। रिप्लाई बॉक्स नहीं खुलता यदि कमेंट का जवाब दिया नहीं जा सकता, उदाहरण के लिए जब कमेंट लॉक हो, थ्रेड बंद हो, या विजेट रीड-ओनली हो।