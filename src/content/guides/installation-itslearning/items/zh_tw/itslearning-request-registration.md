尚未加入 itslearning 應用程式庫的 LTI 1.3 工具必須由 itslearning 註冊。itslearning 的開發者文件描述了兩種途徑：

- 應用程式庫註冊。當有共同客戶提出請求時，itslearning 會將工具加入其全域應用程式庫。該請求需透過您當地的 itslearning 辦公室提出。
- 僅限站台的註冊。僅為您自己的站台註冊自己的應用程式的功能，可由您當地的 itslearning 支援團隊啟用。

請聯絡您的 itslearning 支援聯絡人，為 FastComments 請求上述其中一種途徑，並提供下列數值。

#### FastComments 工具設定

itslearning 會向工具提供者要求以下數值：

| itslearning 欄位 | FastComments 數值 |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### 隱私等級

itslearning 中工具的隱私等級預設為 Anonymous。請請求一個會傳送使用者姓名與電子郵件的隱私等級。FastComments 會使用該姓名作為留言者的顯示名稱，並使用該電子郵件進行通知。若未傳送姓名，留言者將顯示為「LMS User」。

#### Deployment ID

itslearning 可以為每個客戶站台產生一個 Deployment ID,或為該工具使用一個全域的 Deployment ID。請為您的站台請求一個 Deployment ID。

#### itslearning 回傳的數值

註冊完成後，itslearning 會提供：

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

請保留這些數值以供下一步使用。