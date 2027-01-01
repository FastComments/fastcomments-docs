프로젝트 툴바에서 `Code` 탭을 열어 프로젝트의 파일을 확인합니다. `package.json`의 `dependencies`에 `fastcomments-react`와 `lodash`가 포함되어 있어야 합니다.

컴포넌트 파일은 다음 코드와 동일해야 합니다:

[inline-code-attrs-start title = 'src/components/Comments.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { lazy, Suspense, useEffect, useState } from 'react';

const CommentWidget = lazy(() =>
    import('fastcomments-react').then((module) => ({ default: module.FastCommentsCommentWidget }))
);

interface CommentsProps {
    urlId: string;
    url: string;
    pageTitle?: string;
}

export function Comments({ urlId, url, pageTitle }: CommentsProps) {
    const [isMounted, setIsMounted] = useState(false);

    useEffect(() => {
        setIsMounted(true);
    }, []);

    if (!isMounted) {
        return null;
    }

    return (
        <Suspense fallback={null}>
            <CommentWidget tenantId="demo" urlId={urlId} url={url} pageTitle={pageTitle} />
        </Suspense>
    );
}
[inline-code-end]

`tenantId` 값은 반드시 본인의 테넌트 ID여야 합니다. `demo`를 사용하면 위젯이 공개 FastComments 데모 계정을 로드합니다.

FastComments 계정이 EU 리전에 있는 경우, `CommentWidget`에 `region="eu"`를 추가하세요.

#### 서버 렌더링

2026년 5월 13일 이후에 생성된 Lovable 앱은 TanStack Start를 사용하며, 서버에서 페이지를 렌더링합니다. Enterprise 워크스페이스의 경우 기준 날짜는 2026년 6월 22일입니다. 그 이전 앱은 React와 Vite를 사용하며 브라우저에서 페이지를 렌더링합니다. 프로젝트가 어느 쪽을 사용하는지 확인하려면 `Code` 탭에서 `package.json`을 여세요. 최신 앱에는 `@tanstack/react-start`가 포함되어 있습니다.

댓글 위젯은 브라우저에서 실행됩니다. 컴포넌트는 마운트된 후에 `fastcomments-react`를 가져오므로, 서버가 페이지를 렌더링하는 동안에는 해당 패키지가 로드되지 않습니다. 동일한 컴포넌트가 두 종류의 앱 모두에서 작동합니다.

#### 컴포넌트 수정하기

생성된 컴포넌트가 다른 경우, 예를 들어 파일 상단에서 `fastcomments-react`를 가져오는 경우에는, 위의 코드를 프로젝트 채팅에 붙여넣고 Lovable에게 `src/components/Comments.tsx`에 이 코드를 사용하도록 요청하세요.

파일을 직접 편집할 수도 있습니다:

- 유료 플랜에서는 `Code` 탭에서 가능합니다. 파일을 클릭하고 변경한 후 `Save`를 클릭하세요. Free 플랜에서는 코드 편집기가 읽기 전용입니다.
- 연결된 GitHub 저장소에서 가능합니다. Lovable은 활성 브랜치에 푸시된 변경 사항을 프로젝트로 다시 동기화합니다. github.com 연결은 모든 Lovable 플랜에서 사용할 수 있습니다.