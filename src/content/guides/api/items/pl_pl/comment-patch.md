[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ten punkt końcowy API umożliwia aktualizację pojedynczego komentarza.

Uwagi:

- To API może aktualizować widżet komentarzy "na żywo", jeśli jest to pożądane (zwiększa to bazowy `creditsCost` z `1` do `2`).
  - Może to umożliwić migrację komentarzy między stronami "na żywo" (zmiana `urlId`).
  - Migracje kosztują dodatkowe `2` kredyty, ponieważ strony są prekalkulowane, co jest intensywne obliczeniowo dla CPU.
- W przeciwieństwie do API tworzenia, to API NIE automatycznie tworzy obiektów użytkowników w naszym systemie, jeśli podano adres e-mail.
- Komentarze zaktualizowane za pomocą tego API mogą nadal być sprawdzane pod kątem spamu, jeśli jest to pożądane.
- Konfiguracja, taka jak maksymalna długość komentarza, jeśli skonfigurowana na stronie administracyjnej Customization Rule, będzie tutaj obowiązywać.
- Aby umożliwić użytkownikom aktualizację tekstu komentarza, wystarczy określić `comment` w treści żądania. Wygenerujemy wynikowy `commentHTML`.
  - Jeśli zdefiniujesz zarówno `comment`, jak i `commentHTML`, nie wygenerujemy automatycznie HTML.
  - Jeśli użytkownik doda wzmianki lub hashtagi w nowym tekście, nadal będą przetwarzane jak w API `POST`.
- Podczas aktualizacji `commenterEmail` w komentarzu najlepiej jest również określić `userId`. W przeciwnym razie musisz upewnić się, że użytkownik z tym adresem e-mail należy do Twojego tenanta, w przeciwnym razie żądanie zakończy się niepowodzeniem.  
- Jeśli docelowy komentarz jest zablokowany (`isLocked: true`), żądanie zostanie odrzucone z kodem `code: 'locked'`. Najpierw odblokuj komentarz, zaktualizuj go, a następnie ponownie zablokuj, jeśli jest to pożądane.


[inline-code-attrs-start title = 'Minimalny przykład cURL PATCH komentarza'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania PATCH komentarza'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** Użytkownik wykonujący aktualizację. W razie potrzeby może być użyty do sprawdzenia, czy może edytować komentarz.  **/
    contextUserId?: string
	/** Czy powinniśmy sprawdzić, czy nowy komentarz wygląda jak spam?  **/
    doSpamCheck?: 'true' | 'false'
	/** Czy komentarz powinien pojawiać się "na żywo" u użytkowników przeglądających instancje widżetu komentarzy z tym samym urlId. UWAGA: Podwaja koszt kredytów z 1 do 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi PATCH komentarza'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** Dołączone w przypadku niepowodzenia. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** Dołączone w przypadku niepowodzenia. **/
    reason?: string
}
[inline-code-end]