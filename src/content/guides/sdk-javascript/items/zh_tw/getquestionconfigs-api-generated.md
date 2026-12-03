## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| skip | number | 否 |  |

## 回應

回傳:[`GetQuestionConfigsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionConfigsResponse.ts)

## 範例

[inline-code-attrs-start title = 'getQuestionConfigs 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '52d9dcd1e4b0a1f2c3d4e5f6';
const skip: number = 10;

const response: GetQuestionConfigsResponse = await getQuestionConfigs(tenantId, skip);

const status: APIStatus = response.status;
const configs: APIQuestionConfig[] = response.configs ?? [];

const firstConfig: APIQuestionConfig | undefined = configs[0];
if (firstConfig) {
  const questionText: string = firstConfig.questionText;
  const isActive: boolean = firstConfig.isActive;
  const options: APIQuestionConfigOption[] = firstConfig.options;
  const conditions: QuestionCondition[] = firstConfig.conditions ?? [];
  const subConditions: SubQuestionCondition[] = firstConfig.subQuestionConditions ?? [];
  console.log(questionText, isActive, options.length, conditions.length, subConditions.length);
}

const defaultResponse: GetQuestionConfigsResponse = await getQuestionConfigs(tenantId);
console.log(defaultResponse.status);
[inline-code-end]