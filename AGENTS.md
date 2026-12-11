# AGENTS.md

이 저장소에서 일하는 사람과 AI 에이전트(Claude, Codex, Cursor 등)가 함께 따르는 규칙입니다.

## 팀과 일정
- 4명, 총 2주. 1주 스프린트 2번으로 진행한다.
- 스프린트 시작: `docs/sprints/_template.md`를 복사해 `sprint-NN.md`를 만들고 목표와 할 일을 적는다.
- 스프린트 끝: 같은 파일에 리뷰(무엇을 끝냈나)와 회고(계속할 것·바꿀 것)를 채운다.

## 이슈 흐름
1. 할 일은 먼저 `docs/index.md` 백로그에 한 줄로 올린다. 번호는 표 아래 "다음 번호"를 쓴다.
2. 착수할 때 `docs/issues/_template.md`를 복사해 `docs/issues/NNNN-slug.md`를 만든다.
3. 상태: `todo → doing → review → done`. 바뀔 때마다 `docs/index.md`를 갱신한다.
4. 작업 브랜치 이름: `NNNN-slug`. PR 본문에 이슈 파일을 링크한다.
5. PR은 팀원 1명 이상 승인 후 머지한다. PR 템플릿의 체크리스트를 모두 채운다.

## 결정 기록
- 스택 선택, 폴더 구조, 외부 서비스처럼 되돌리기 어려운 결정은 `docs/adr/NNNN-title.md`로 남긴다.
- 템플릿: `docs/adr/_template.md`.

## 코드
- 앱 코드는 `src/`, 테스트는 `tests/`에 둔다. 스택이 정해지면 이 절에 세부 규칙을 추가한다.

## 참고자료
- `references/`는 원본 자료를 두는 곳이다. 수정하거나 삭제하지 않는다.
- 새 자료를 추가하면 `references/links.md`에 출처를 적는다.

## 변경 내역
- 사용자에게 보이는 변경은 머지할 때 `docs/changelog.md` 맨 위에 한 줄 추가한다.
