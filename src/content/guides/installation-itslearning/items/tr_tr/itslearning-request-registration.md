itslearning Uygulama kitaplığında bulunmayan bir LTI 1.3 aracının itslearning tarafından kaydedilmesi gerekir. itslearning'in geliştirici dokümantasyonu iki yol tanımlar:

- Uygulama kitaplığı kaydı. Ortak bir müşteri talep ettiğinde itslearning, bir aracı global Uygulama kitaplığına ekler. Talep, yerel itslearning ofisiniz üzerinden iletilir.
- Yalnızca site kaydı. Yalnızca kendi siteniz için kendi uygulamanızı kaydetme yeteneği, yerel itslearning desteğiniz tarafından etkinleştirilebilir.

itslearning destek kişinizle iletişime geçin, FastComments için bu yollardan birini talep edin ve aşağıdaki değerleri iletin.

#### FastComments Araç Yapılandırması

itslearning, araç sağlayıcısından şu değerleri ister:

| itslearning alanı | FastComments değeri |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Gizlilik Seviyesi

itslearning'de bir araç için gizlilik seviyesi varsayılan olarak Anonymous'tur. Kullanıcının adını ve e-postasını ileten bir gizlilik seviyesi talep edin. FastComments, adı yorumcunun görünen adı olarak ve e-postayı bildirimler için kullanır. Ad iletilmediğinde yorumcular "LMS User" olarak gösterilir.

#### Deployment ID

itslearning, her müşteri sitesi için bir Deployment ID oluşturabilir veya araç için tek bir global Deployment ID kullanabilir. Siteniz için bir Deployment ID talep edin.

#### itslearning'in Döndürdüğü Değerler

Kayıttan sonra itslearning şunları sağlar:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Bunları bir sonraki adım için saklayın.