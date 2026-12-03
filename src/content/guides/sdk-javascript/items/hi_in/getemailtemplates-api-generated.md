## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| skip | number | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'getEmailTemplates उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// किसी टेनेंट के लिए ईमेल टेम्पलेट प्राप्त करें
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// पेजिनेशन के लिए वैकल्पिक skip पैरामीटर के साथ कॉल करें
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// वैकल्पिक skip पैरामीटर के बिना कॉल करें
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`First page fetched with status: ${firstPageStatus}`);
[inline-code-end]