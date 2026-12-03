किसी AI एजेंट के लिए बिना मानव साइनअप के एक नया ट्रायल खाता बनाता है। इसे कॉल करने के लिए किसी API key की आवश्यकता नहीं है।

प्रतिक्रिया में tenant id, एक API key शामिल है जो तुरंत REST API और MCP server के विरुद्ध काम करती है, और एक claim URL। Claim URL उस व्यक्ति को दें जिसके लिए आप काम कर रहे हैं: FastComments में लॉग इन होने के दौरान इसे खोलने पर खाता उससे जुड़ जाता है। बिना claimed खाते, और उनकी keys, बनाए जाने के 72 घंटे बाद हटा दिए जाते हैं। Claim होने तक, खाते पर मानक ट्रायल सीमाएँ लागू रहती हैं।

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Yes |  |

## Response

Returns: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Example

[inline-code-attrs-start title = 'create_agent_tenant उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let body = models::CreateAgentTenantBody {
    name: Some("acme-corp-support".to_string()),
    domain: Some("support.acme-corp.com".to_string()),
    plan: Some("enterprise".to_string()),
    contact_email: Some("admin@acme-corp.com".to_string()),
    status: Some(models::ApiStatus::Active),
};

let params = CreateAgentTenantParams {
    create_agent_tenant_body: body,
};

let response: CreateAgentTenantResponse = create_agent_tenant(&configuration, params).await?;

println!("Agent tenant created: {:?}", response);
[inline-code-end]