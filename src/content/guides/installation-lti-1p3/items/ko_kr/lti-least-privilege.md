FastComments LTI 1.3 통합은 최소 권한 원칙을 따릅니다. 사용자를 식별하고, 댓글을 올바른 강좌와 리소스에 연결하며, 역할 기반 권한을 적용하는 데 필요한 launch 클레임만 사용합니다.

이 페이지의 나머지 부분에서는 통합이 사용하는 모든 클레임, 요청하지 않는 모든 LTI Advantage 서비스, 수집하지 않는 모든 데이터 범주를 정리합니다. 보안 및 조달 검토자는 아래 표에서 답변을 바로 참조할 수 있습니다.

## LMS로부터 수신하는 데이터 요소

모든 LTI 1.3 launch에는 LMS가 서명한 JWT가 포함됩니다. FastComments는 해당 JWT에서 다음 클레임을 추출하며 그 외의 것은 사용하지 않습니다:

| 필드 | LTI 클레임 | 용도 | 필수 여부 | 저장 여부 |
|-------|-----------|---------|----------|--------|
| 사용자 식별자 | `sub` | 여러 launch에 걸쳐 사용자를 일관되게 식별하여 동일한 사람이 동일한 FastComments SSO 사용자로 매핑되도록 함 | 예 | 예, 안정적인 내부 SSO ID의 일부로 저장 |
| 표시 이름 | `name` | 사용자의 댓글 옆에 표시되는 attribution | 예 (없을 경우 "LMS User"로 대체) | 예 |
| 이메일 | `email` | 계정 매칭, 알림, 모더레이션, 지원 대응 | 선택 (없어도 통합이 동작함) | 제공되는 경우 예 |
| 아바타 URL | `picture` | 사용자의 댓글에 표시됨 | 선택 | URL만 저장; FastComments는 이미지를 다운로드하거나 재호스팅하지 않음 |
| 역할 | `https://purl.imsglobal.org/spec/lti/claim/roles` | 사용자가 관리자, 강사(모더레이터), 학습자인지 판단 | 예 | SSO 세션에 파생된 `isAdmin` / `isModerator` 플래그 |
| 강좌 컨텍스트 | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | 댓글 스레드를 올바른 LMS 강좌와 연결 | 예 | 예, 해석된 페이지 식별자의 일부로 저장 |
| 리소스 링크 | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | 댓글을 강좌 내 올바른 활동 또는 도구 배치와 연결 | 존재하는 경우 예 | 예, 해석된 페이지 식별자의 일부로 저장 |
| Deployment ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | launch를 올바른 FastComments 테넌트 구성으로 라우팅 | 예 | 예, FastComments LTI 구성 레코드에 저장 |

## 등록 시 선언되는 클레임 및 스코프

LTI 1.3 Dynamic Registration 과정에서 FastComments는 `scope: ""` (추가 OAuth 스코프 없음)로 자신을 등록하고 다음 OpenID Connect 클레임만 선언합니다:

`iss`, `sub`, `name`, `email`, `picture`

두 가지 메시지 유형을 등록합니다:

- `LtiResourceLinkRequest` - FastComments로 진행하는 표준 강좌 launch.
- `LtiDeepLinkingRequest` - 강사가 강좌 내에 FastComments 도구를 배치할 수 있도록 함.

LMS로부터 추가 액세스 토큰은 요청하지 않습니다.

## 요청하지 않는 LTI Advantage 서비스

| 서비스 / 스코프 | 요청 여부 | 이유 |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | 아니요 | 통합에 강좌 명단이 필요하지 않음; 사용자 신원은 각 launch와 함께 전달됨 |
| Assignment and Grade Services (AGS) - lineitem, score, result 스코프 | 아니요 | 통합은 성적표를 인식하지 않음 |
| 표준 배치 반환 외의 Deep Linking | 추가 데이터 없음 | Deep linking은 강사의 도구 배치에만 사용됨; 강좌 콘텐츠를 열거하지 않음. Collab Chat 스타일의 경우 FastComments는 강사가 자체 피커에 붙여넣은 제목과 텍스트만 저장하며, LMS에서 읽은 데이터는 저장하지 않음 |

## 수집하지 않는 데이터

LTI 자체 외에, FastComments는 LMS 또는 사용자로부터 다음을 요청하거나 수신하지 않습니다:

| 범주 | 수집 여부 |
|----------|------------|
| 학생 성적 | 아니요 |
| 과제 제출물 | 아니요 |
| 출석 기록 | 아니요 |
| 전체 강좌 명단 | 아니요 |
| 정부 식별자 | 아니요 |
| 생년월일 | 아니요 |
| 우편 주소 또는 전화번호 | 아니요 |
| 금융 정보 | 아니요 |
| LMS 관리자 자격 증명 | 아니요 |

## 접근 경계

- FastComments는 LMS의 등록된 키로 서명된 승인된 LTI 1.3 launch 내부의 데이터만 수신합니다. 통합은 추가 정보를 위해 LMS에 다시 호출하지 않습니다.
- Launch 토큰은 일회성이며 수명이 짧습니다. 재사용되거나 만료된 토큰은 거부됩니다.
- LMS 관리자는 자신의 플랫폼 내에서 도구가 배포되는 위치를 제어합니다. 예를 들어 D2L Brightspace는 배포별 org-unit 스코핑과 배포별 보안 설정을 지원하여, 관리자가 도구를 전역적으로 제공하는 대신 특정 강좌나 org unit으로 제한할 수 있습니다. Moodle, Blackboard, Sakai, Schoology도 LTI 1.3 구현에서 동등한 배포별 제어 기능을 제공합니다.

## 저장 및 보존

FastComments는 활성 댓글 서비스 기간 동안 그리고 고객이 구성한 보존 설정에 따라 LTI 파생 데이터를 보존합니다. 댓글 데이터는 저장 시 암호화되는 프로덕션 스토리지에 저장됩니다. 계정 종료 시 또는 서면 삭제 요청 시, FastComments는 해당 계약에 따라 고객 데이터를 삭제하거나 익명화합니다.

전체 저장 및 데이터 처리 세부 사항은 <a href="https://fastcomments.com/privacy-policy" target="_blank">FastComments 개인정보 처리방침</a>을 참조하십시오.

## 검토 주기

추가 클레임, 스코프 또는 LTI Advantage 서비스가 필요한 새로운 LTI 기능은 출시 전에 검토되어, 요청된 접근이 출시되는 기능에 필요하고 비례하는지 확인합니다.

## 보안 설문지용 요약 문구

> FastComments는 LTI 1.3 통합에 최소 권한과 데이터 최소화를 적용합니다. 이 통합은 사용자 인증(`sub`, `name`, `email`, `picture`), 역할 판단, 그리고 댓글이 속한 강좌 및 리소스 식별에 필요한 LTI launch 클레임만 사용합니다. FastComments는 Names and Role Provisioning Services, Assignment and Grade Services, 성적표 데이터, 출석, 전체 명단 또는 LMS 관리 접근을 요청하지 않습니다. LMS 관리자는 도구가 제공되는 org unit, 강좌 및 배포에 대한 제어권을 유지합니다.