एजेंट की लागत **token-आधारित** होती है। हर LLM कॉल एक token संख्या लौटाती है, प्लेटफ़ॉर्म उसे मॉडल की per-token दर के आधार पर USD सेंट में बदलता है, और वे सेंट एजेंट तथा tenant के बजटों के विरुद्ध बिल किए जाते हैं।

### क्या बिल होता है

- **सभी LLM कॉल**, जिनमें वह कॉल भी शामिल है जो शून्य tool actions उत्पन्न करती है ("एजेंट ने कुछ न करने का निर्णय लिया")। जब कोई action परिणाम न हो, तब भी inference का भुगतान करना पड़ता है।
- **Dry-run कॉल**। Dry-run का अर्थ है "action न लें, लेकिन LLM को कॉल करें" - LLM कॉल की लागत समान रहती है। देखें [Dry-Run Mode](#dry-run-mode)।
- **Replay कॉल**। Replays ऐतिहासिक कमेंट्स के विरुद्ध dry-run होते हैं। इनकी लागत tokens में होती है। देखें [Test Runs (Replays)](#test-runs-replays)।

### क्या बिल नहीं होता

- **वे ट्रिगर जो कभी LLM कॉल उत्पन्न नहीं करते।** LLM से पहले छोड़े गए मामले (बजट से अधिक, rate limited, scope mismatch, billing invalid, loop prevention) की token लागत शून्य होती है। देखें [Drop Reasons](#drop-reasons)।
- **Tool dispatch।** `pin_comment` या किसी अन्य tool को कॉल करने से स्वयं में tokens की लागत नहीं होती - केवल LLM round-trip की होती है।
- **`search_memory`।** यह read-only है और अपना कोई LLM round-trip उत्पन्न नहीं करता।

### प्रति run लागत

एक एकल एजेंट run में LLM को कई बार कॉल किया जा सकता है - प्रत्येक tool call का परिणाम मॉडल को वापस भेजा जाता है ताकि वह या तो कोई और tool कॉल करे या समाप्त करे। इसलिए किसी run पर `tokensUsed` उस run के सभी LLM round-trips का योग होता है।

प्रति-run token लागत के सबसे बड़े योगदानकर्ता:

- **लंबे [initial prompts](#personality-prompt) और [community guidelines](#community-guidelines)** - ये हर run में शामिल होते हैं।
- **[Context options](#context-options)** - thread context, user history, page metadata। प्रत्येक tokens जोड़ता है।
- **कमेंट का स्वयं का टेक्स्ट** - लंबे कमेंट्स की लागत अधिक होती है।
- **एक run में कई tool कॉल** - प्रत्येक tool का result message मॉडल को वापस भेजा जाता है।
- **Memory reads** - `search_memory` अधिकतम 25 records लौटाता है (कुल content 8000 chars पर सीमित)। उनमें से अधिकांश bytes अगले prompt में चले जाते हैं।

**Max Tokens Per Trigger** (डिफ़ॉल्ट 20,000) प्रत्येक LLM कॉल की **response** size को सीमित करता है। यह input size को सीमित नहीं करता।

### Token-से-सेंट रूपांतरण

प्लेटफ़ॉर्म एक एकल per-tenant-package दर लागू करता है (`flexLLMUnit` tokens प्रति `flexLLMCostCents`)। Cost-per-token package-स्तर पर होती है, इसलिए जब एजेंट [नए मॉडल](#choosing-a-model) पर जाते हैं तो यह नहीं बदलती। [Run Detail View](#run-detail-view) run पूरा होने पर आपकी मुद्रा में प्रति-run लागत दिखाता है।

### लागत कहाँ रिकॉर्ड होती है

प्रत्येक run अपनी raw token संख्या और प्रति-run लागत रिकॉर्ड करता है। दैनिक और मासिक कुल [Analytics page](#analytics-page) में रोल-अप होते हैं।

### लागत कैसे पढ़ें

- **प्रति-run लागत**: [Run Detail View](#run-detail-view) -> `Cost` फ़ील्ड।
- **दैनिक / मासिक समग्र**: [Analytics page](#analytics-page) -> Budget usage और Daily cost चार्ट।
- **प्रति-action लागत**: Run Detail View पर ही, तब उपयोगी जब किसी एजेंट का tool-loop असामान्य रूप से लंबा हो और ट्यूनिंग की आवश्यकता हो।

### यह भी देखें

- [Choosing a Model](#choosing-a-model) - एजेंट किस मॉडल पर चलते हैं।
- [Context Options](#context-options) - अतिरिक्त लागत कहाँ से आती है।
- [Budgets Overview](#budgets-overview) - बेलगाम लागत को रोकने वाली hard caps।