किसी कमेंट पर एक पोल जोड़ें, या उसके पास पहले से मौजूद पोल की पूरी स्थिति सेट करें।

विकल्प id द्वारा मैच किए जाते हैं: किसी मौजूदा विकल्प की id के साथ भेजा गया विकल्प अपने वोट बरकरार रखता है (और नया लेबल तथा स्थान ले लेता है), बिना id भेजा गया विकल्प जोड़ दिया जाता है, और सूची से बाहर छोड़े गए मौजूदा विकल्प उन पर डाले गए वोटों सहित हटा दिए जाते हैं।

वोट वाले पोल पर कोई भी मौजूदा विकल्प id न रखने पर उन सभी को हटा दिया जाता है, इसलिए इसके लिए replaceVotes=true की आवश्यकता होती है।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| commentId | string | हाँ |  |
| commentPollPutInput | CommentPollPutInput | नहीं |  |
| replaceVotes | bool | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'putPoll उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]