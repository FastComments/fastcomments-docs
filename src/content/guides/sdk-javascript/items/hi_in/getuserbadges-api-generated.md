## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| userId | string | नहीं |  |
| badgeId | string | नहीं |  |
| type | number | नहीं |  |
| displayedOnComments | boolean | नहीं |  |
| limit | number | नहीं |  |
| skip | number | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`APIGetUserBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgesResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'getUserBadges उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a  1a9a8a7a6a5a4a3a2a1a0a9a8a7a6a';

// एक उपयोगकर्ता के लिए सभी बैज प्राप्त करें
const response: APIGetUserBadgesResponse = await getUserBadges(tenantId, '65f2a8b7c9d1e4a3b2c1d0e9');

const status: APIStatus = response.status;
const badges: APIUserBadge[] = response.badges ?? [];
console.log(status.success, badges.length);

// फ़िल्टरिंग और पेजिनेशन के साथ एक विशिष्ट बैज प्राप्त करें
const filtered: APIGetUserBadgesResponse = await getUserBadges(
  tenantId,
  '65f2a8b7c9d1e4a3b2c1d0e9',
  'top-commenter',
  1,
  true,
  10,
  0
);
[inline-code-end]