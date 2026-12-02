An LTI 1.3 tool that is not already in the itslearning App library has to be registered by itslearning. itslearning's developer documentation describes two paths:

- App library registration. itslearning adds a tool to its global App library when a mutual customer requests it. The request goes through your local itslearning office.
- Site-only registration. The ability to register your own app for your own site only can be enabled by your local itslearning support.

Contact your itslearning support contact, request one of these paths for FastComments, and provide the values below.

#### FastComments Tool Configuration

itslearning asks the tool provider for these values:

| itslearning field | FastComments value |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Privacy Level

itslearning's privacy level for a tool defaults to Anonymous. Request a privacy level that sends the user's name and email. FastComments uses the name as the commenter's display name and the email for notifications. When no name is sent, commenters are shown as "LMS User".

#### Deployment ID

itslearning can generate a Deployment ID for each customer site or use one global Deployment ID for the tool. Request a Deployment ID for your site.

#### Values itslearning Returns

After registration, itslearning provides:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Keep these for the next step.
