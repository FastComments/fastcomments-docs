## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| createHashTagBody | CreateHashTagBody | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateHashTagResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'addHashTag उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// एक टेनेंट के लिए हैशटैग बनाएं
const tenantId: string = '5a9d3d2c7b6f4e001234abcd';

const createHashTagBody: CreateHashTagBody = {
  hashTag: {
    tag: 'product-updates',
    url: 'https://www.fastcomments.com/blog/product-updates'
  }
};

const response: CreateHashTagResponse = await addHashTag(tenantId, createHashTagBody);

// परिणामी स्थिति की जांच करें
const createdTag: APIHashTag | undefined = response.hashTag;
if (createdTag) {
  console.log(`Created hashtag: ${createdTag.tag}`);
}

// वैकल्पिक: डिफ़ॉल्ट का उपयोग करने के लिए create body के बिना कॉल करें
const defaultResponse: CreateHashTagResponse = await addHashTag(tenantId);
[inline-code-end]