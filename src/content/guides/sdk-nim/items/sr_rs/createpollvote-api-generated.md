Гласајте на анкети или преместите постојећи глас на другу опцију. Гласач има највише један глас по
анкети, тако да поновни позив за истог гласача премешта његов глас уместо да додаје нови.

Ово поштује подешавања анкете сајта: ако је гласање ограничено само на пријављене кориснике, глас са само
anonUserId се одбија, а анонимни гласови су ограничени по IP адреси по анкети.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createPollVoteBody | CreatePollVoteBody | Не |  |

## Одговор

Враћа: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Пример

[inline-code-attrs-start title = 'createPollVote Пример'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Гласање није успело: ", httpResponse.status
[inline-code-end]