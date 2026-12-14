브라우저, 서버 또는 API SDK를 사용하는지 여부와 원하는 것에 따라 카운트를 가져올 수 있는 몇 가지 엔드포인트가 있습니다.

## 공개 댓글 카운트

위의 위젯을 사용하거나 위젯이 사용하는 API를 통해 공개 댓글 카운트를 가져올 수 있습니다. 이 API는 2019년 이후 변경되지 않았으며 앞으로도 절대 변경되지 않습니다.

[inline-code-attrs-start title = '단일 카운트 엔드포인트'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

다음과 같은 구조가 반환됩니다:

[inline-code-attrs-start title = '단일 카운트 엔드포인트 응답'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

`postfix` 속성은 항상 포함됩니다.

[inline-code-attrs-start title = '대량 카운트 엔드포인트'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

다음과 같은 구조가 반환됩니다:

[inline-code-attrs-start title = '대량 카운트 엔드포인트 응답'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

`counts` 객체는 카운트가 있는 페이지에 대해서만 채워지므로, `counts`에 없는 `urlId`는 댓글 수가 0인 것으로 취급하세요. `counts`의 각 키는 보내신 그대로의 `urlId`입니다. `translations` 맵은 위젯에서 사용되므로 항상 존재합니다.

호출당 최대 2,000개의 `urlIds`를 요청할 수 있습니다. 그보다 많은 요청은 `422`와 함께 `too-many-ids` 코드를 반환합니다. 더 많은 페이지의 카운트를 가져오려면 여러 번의 호출로 나누세요.

대량 엔드포인트는 아티클 인덱스나 카테고리 페이지처럼 페이지 목록의 카운트를 표시하는 가장 좋은 방법입니다. 한 번의 호출로 브라우저에서든 서버에서든 전체 목록을 처리할 수 있습니다. API 키가 필요하지 않습니다.

### 크레딧

공개 카운트 엔드포인트에 대한 각 호출은 Small Widget 크레딧 하나를 사용하며, API 크레딧은 사용하지 않습니다. 대량 호출은 포함된 `urlIds` 수와 관계없이 크레딧 하나를 사용하므로, 50개 아티클 목록의 카운트를 한 번의 대량 호출로 가져오면 50이 아닌 1 크레딧이 소요됩니다.

### 공개 엔드포인트 동작 / 캐싱

공개 엔드포인트는 트래픽 급증을 처리하기 위해 60초 캐싱 메커니즘을 갖추고 있습니다. 내부적으로는 서버의 스레드별 인메모리 LRU 캐시이므로, 많은 댓글이 작성되는 동안 카운트가 약간 변동(일시적으로 올라갔다가 다시 내려감)하는 것을 볼 수 있습니다.

공개 엔드포인트는 항상 루트 댓글 수가 아닌 *전체* 댓글 수를 반환합니다.

### 서버 측 API / SDK

서버에서 댓글을 가져오는 방법은 [Pages API](/guide-api.html#page-structure)를 호출하여 전체 댓글 수와 루트 댓글 수가 포함된 페이지 객체를 가져오는 것입니다. API 요청을 수동으로 구성하지 않고도 이 API를 호출할 수 있고 타입이 지정된 반환 값을 제공하는 SDK를 제공합니다.

`GET /api/v1/pages/by-url-id`는 단일 페이지를 반환합니다. `GET /api/v1/pages`는 계정의 모든 페이지를 페이지네이션 없이 한 번의 응답으로 반환하므로, 페이지가 많은 사이트에서는 카운트 렌더링용이 아니라 가끔씩 전체 동기화를 위한 용도입니다. 여러 페이지의 카운트를 한 번에 표시하려면 위의 대량 카운트 엔드포인트를 사용하세요.