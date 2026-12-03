## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| page | number | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'getHashTags उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// वैकल्पिक page पैरामीटर के बिना कॉल करें
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// वैकल्पिक page पैरामीटर के साथ कॉल करें
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// उचित टाइप्स के साथ प्रतिक्रिया डेटा तक पहुँचें
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]