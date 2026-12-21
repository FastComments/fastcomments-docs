[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ten punkt końcowy API umożliwia usunięcie komentarza.

Uwagi:

- To API może aktualizować widżet komentarzy "na żywo", jeśli jest to pożądane (zwiększa to `creditsCost` z `1` do `2`).
- To API usunie wszystkie komentarze podrzędne.
- Jeśli komentarz docelowy jest zablokowany (`isLocked: true`), żądanie zostanie odrzucone z `code: 'locked'`. Najpierw odblokuj komentarz, a następnie go usuń.

[inline-code-attrs-start title = 'Przykład cURL usuwania komentarza'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Struktura żądania DELETE komentarza'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** Użytkownik wykonujący aktualizację. W razie potrzeby można go użyć do sprawdzenia, czy może usunąć komentarz.  **/
    contextUserId?: string
	/** Czy komentarz ma zostać usunięty "na żywo" dla użytkowników przeglądających instancje widżetu komentarzy z tym samym urlId. UWAGA: Podwaja koszt punktów z 1 do 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi DELETE komentarza'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku niepowodzenia. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** Dołączane w przypadku niepowodzenia. **/
    reason?: string
}
[inline-code-end]