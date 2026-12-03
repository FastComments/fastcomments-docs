Ставить у чергу пакетне завдання, яке переміщує коментарі, сторінки та пов'язані записи з одного urlId або домену на інший.
Міграції "urlId" збігаються лише з точним urlId. Міграції "domain" виконують пошук/заміну значення в кожному urlId та url.
Опитуйте GET /api/v1/batch-jobs/{batchJobId}: коли завдання завершено, воно містить результати кожної міграції та undoId.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| migrateAPIPagesData | MigrateAPIPagesData | Ні |  |

## Відповідь

Повертає: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Приклад

[inline-code-attrs-start title = 'Приклад migratePages'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (migrationResponse, httpResponse) = client.migratePages(
  tenantId = "my-tenant-123",
  migrateAPIPagesData = MigrateAPIPagesData(
    pages: @["news/article-title", "blog/my-post"],
    overwritePages: true
  )
)

if httpResponse.status == "200 OK":
  if migrationResponse.isSome:
    let jobResponse = migrationResponse.get()
    echo "Завдання міграції поставлено в чергу: ", jobResponse.status
else:
  echo "Запит на міграцію не вдався: ", httpResponse.status
[inline-code-end]