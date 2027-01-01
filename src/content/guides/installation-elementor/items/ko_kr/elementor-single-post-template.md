Elementor의 Theme Builder에서 생성한 Single Post 템플릿은 해당 템플릿이 적용되는 글에 대해 테마의 템플릿을 대체합니다. 테마의 댓글 섹션은 Elementor 템플릿의 일부가 아니므로, 템플릿에는 Elementor의 Post Comments 위젯이 필요합니다. Theme Builder와 Post Comments 위젯은 Elementor Pro가 필요합니다.

#### Post Comments 위젯 추가하기

1. WordPress 관리자 화면에서 `Elementor > Theme Builder`로 이동합니다.
2. Single Post 템플릿을 선택하고 `Edit`을 클릭합니다. 새 템플릿을 만들려면 `Single Post` 옆의 플러스 기호를 클릭합니다.
3. 위젯 패널에서 `Post Comments` 위젯을 댓글이 표시될 위치(예: `Post Content` 위젯 아래)로 드래그합니다.
4. 위젯의 `Content` 탭에서 `Skin`은 `Theme Comments`로, `Source`는 `Current Post`로 설정된 상태로 둡니다.
5. `Publish`를 클릭합니다. 새 템플릿의 경우, 적용될 글을 선택하는 표시 조건을 추가하고 `Save & Close`를 클릭합니다.

`Theme Comments`는 이 위젯이 가진 유일한 스킨입니다. 이 스킨은 WordPress 댓글 템플릿을 출력하며, FastComments 플러그인이 이를 FastComments 위젯으로 대체합니다. `Source`가 `Current Post`로 설정되면 각 글은 자체 댓글 스레드를 표시합니다. `Source`가 `Custom`으로 설정되면 해당 템플릿을 사용하는 모든 글이 선택한 한 글의 스레드를 표시합니다.

결과를 확인하려면 게시된 글을 엽니다. 플러그인은 페이지당 하나의 댓글 위젯만 표시하므로, 템플릿에 Post Comments 위젯을 하나만 추가하세요.

#### 템플릿이 적용되지 않는 경우

Single Post 템플릿은 페이지 설정에서 `Default Template`을 사용하는 글에만 적용됩니다. Canvas, Full Width 또는 다른 템플릿으로 설정된 글은 표시 조건과 일치하더라도 이 템플릿을 사용하지 않습니다([Create a Single Post template](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).