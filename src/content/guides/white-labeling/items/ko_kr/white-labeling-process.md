화이트 라벨링(White Labeling) 설정 절차는 다음과 같습니다:

1. 청구가 어떻게 처리될지 선택합니다.
   1. FastComments Plus 또는 Pro를 사용하는 경우, 일정 수의 화이트 라벨 테넌트까지 고정 금액을 지불합니다.
   2. FastComments Flex를 사용하는 경우, 각 테넌트와 해당 테넌트의 사용량에 대해 지불합니다.
   3. 두 경우 모두 각 테넌트의 한도를 직접 설정합니다.
      1. 한도는 테넌트별로 개별적으로 사용자 지정할 수 있습니다. 또한 판매하는 패키지를 업데이트하더라도 기존 고객에게 이미 제공한 가격을 유지할 수 있습니다.
2. FastComments.com 용어를 숙지합니다:
   1. `Tenant`는 "고객"입니다.
   2. `TenantUser`는 `Tenant` 내에서 일련의 권한을 가진 관리자입니다.
   3. `TenantPackage`는 `Tenant`에 제공되는 한도 및 가격이 설정된 패키지입니다.
3. [API](/guide-api.html)와 연동하거나 [스크립트](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling)를 사용하여 테넌트를 온보딩합니다.