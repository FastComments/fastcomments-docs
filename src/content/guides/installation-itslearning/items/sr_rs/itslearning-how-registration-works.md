itslearning је сертификован од стране 1EdTech као LTI Advantage Complete платформа. Сертификација покрива LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0, и Assignment and Grade Services 2.0. Погледајте [1EdTech листу сертификација за itslearning](https://site.imsglobal.org/certifications?query=itslearning).

itslearning не документује LTI Dynamic Registration, тако да регистрациона URL адреса генерисана на FastComments <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">страници за LTI 1.3 конфигурацију</a> се не користи за itslearning. Веза се подешава ручно разменом конфигурационих вредности:

1. Захтевате регистрацију од itslearning подршке и предајте им FastComments крајње тачке (endpoints).
2. itslearning враћа Client ID, Deployment ID, и своје платформене крајње тачке.
3. FastComments подршка региструје те вредности на вашем FastComments налогу.
4. Системски администратор додаје FastComments апликацију под **Administration** > **Manage apps**.
5. Наставници додају FastComments у планове курсева.

Свака FastComments ставка у курсу добија сопствену нит коментара, кључану на LTI resource link ID.