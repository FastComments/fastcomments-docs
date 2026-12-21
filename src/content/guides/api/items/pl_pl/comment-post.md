[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ten punkt końcowy API umożliwia tworzenie komentarzy.

Typowe przypadki użycia to niestandardowe interfejsy użytkownika, integracje lub importy.

Uwagi:

- To API może aktualizować widżet komentarzy "na żywo", jeśli jest to pożądane (zwiększa to `creditsCost` z `1` do `2`).
- To API automatycznie utworzy obiekty użytkowników w naszym systemie, jeśli podany zostanie adres e-mail.
- Próba zapisania dwóch komentarzy z różnymi adresami e-mail, ale tą samą nazwą użytkownika, spowoduje błąd dla drugiego komentarza.
- Jeśli określisz `parentId`, a komentarz podrzędny ma `notificationSentForParent` ustawione na false, **wyślemy powiadomienia dla komentarza nadrzędnego**. Odbywa się to co godzinę (grupujemy powiadomienia, aby zmniejszyć liczbę wysyłanych e-maili).
- Jeśli chcesz wysyłać e-maile powitalne podczas tworzenia użytkowników lub e-maile weryfikacyjne komentarzy, ustaw `sendEmails` na `true` w parametrach zapytania.
- Komentarze utworzone za pomocą tego API pojawią się na stronach Analytics i Moderation w aplikacji administracyjnej.
- "brzydkie słowa" nadal są maskowane w nazwach komentujących i treści komentarzy, jeśli to ustawienie jest włączone.
- Komentarze utworzone za pomocą tego API mogą być nadal sprawdzane pod kątem spamu, jeśli jest to pożądane.
- Konfiguracja, taka jak maksymalna długość komentarza, jeśli skonfigurowana na stronie administracyjnej Customization Rule, będzie miała tutaj zastosowanie.

Minimalne dane wymagane do przesłania, które pojawią się w widżecie komentarzy, są następujące:

[inline-code-attrs-start title = 'Przykład minimalnego żądania POST komentarza cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

Bardziej realistyczne żądanie może wyglądać tak:

[inline-code-attrs-start title = 'Przykład żądania POST komentarza cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania POST komentarza'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Whether the comment should appear "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi POST komentarza'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Included on failure. **/
    reason?: string
    /** The created comment. **/
    comment?: Comment
    /** The associated user, which may or may not have already existed. **/
    user?: User
}
[inline-code-end]