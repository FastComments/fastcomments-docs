Ідентифікує використовувані облікові дані: орендаря, якому вони належать, і, для OAuth-токенів, користувача, який їх авторизував.
Інтеграції використовують це для перевірки з'єднання та його підпису.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |

## Відповідь

Повертає: [`GetMeResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_me_response.go)

## Приклад

[inline-code-attrs-start title = 'Приклад GetMe'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetMe(context.Background()).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetMe``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMe`: GetMeResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetMe`: %v\n", resp)
}
[inline-code-end]