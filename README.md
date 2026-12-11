# project

4명이 2주 동안 진행하는 애자일 프로젝트 저장소입니다.
기술 스택은 아직 정하지 않았습니다. 정해지면 `src/`, `tests/`에 코드를 넣고 이 문서의 "시작하기"를 채웁니다.

- 작업 규칙: [AGENTS.md](./AGENTS.md)
- 백로그와 이슈 현황: [docs/index.md](./docs/index.md)
- 스프린트 기록: [docs/sprints/](./docs/sprints/)
- 설계 결정 기록(ADR): [docs/adr/](./docs/adr/)
- 변경 내역: [docs/changelog.md](./docs/changelog.md)

## 폴더 구조
```
src/                  앱 코드 (스택 결정 후 채움)
tests/                테스트 코드
docs/
  index.md            백로그·이슈 목록 (상태판)
  issues/             이슈 문서 (이슈 1개 = 파일 1개)
  sprints/            스프린트 계획·리뷰·회고 (스프린트 1개 = 파일 1개)
  adr/                되돌리기 어려운 설계 결정 기록
  changelog.md        날짜별 변경 내역
references/           참고자료와 출처 (읽기 전용)
.github/              PR 템플릿
AGENTS.md             사람과 AI 에이전트가 함께 따르는 작업 규칙
CLAUDE.md             Claude용 진입점 (AGENTS.md로 연결)
```

## 일하는 방식 (요약)
- 기간 2주 = **1주 스프린트 2번**. 스프린트 시작에 계획, 끝에 리뷰·회고를 `docs/sprints/`에 남깁니다.
- 할 일은 `docs/index.md` 백로그에 한 줄로 올리고, 착수할 때 `docs/issues/NNNN-slug.md` 한 장을 씁니다.
- 작업은 브랜치 → PR → 리뷰 1명 승인 → 머지. 완료 확인은 PR 템플릿 체크리스트로 합니다.

## 시작하기
스택이 정해지면 설치·실행 명령을 여기에 적습니다.

---

## 원본 템플릿에서 뺀 것과 이유

이 구조는 [alfpooh/projecttemplate](https://github.com/alfpooh/projecttemplate)를 바탕으로, 4명·2주 규모에 맞게 덜어낸 것입니다.
원본은 한 제품(스피로그래프 카드 웹앱)을 오래 키우는 데 맞춰져 있어서, 짧은 스프린트에서는 문서를 쓰는 시간이 개발 시간을 잡아먹습니다.

### 그대로 가져온 것
| 항목 | 이유 |
|---|---|
| `README.md`, `AGENTS.md`, `CLAUDE.md` | 규칙을 한곳에 두면 4명과 AI 도구가 같은 방식으로 일할 수 있습니다. |
| `docs/index.md` (이슈 목록) | 누가 무엇을 하는지 한눈에 보는 상태판이 꼭 필요합니다. 상태 단계만 줄였습니다. |
| `docs/adr/` | "왜 이 스택/구조를 골랐나"는 2주짜리 프로젝트에서도 나중에 반드시 묻습니다. 템플릿 파일을 추가했습니다. |
| `references/links.md` | 참고자료 출처를 남기는 가벼운 장치라 유지했습니다. |

### 합치거나 줄인 것
| 원본 | 바뀐 것 | 이유 |
|---|---|---|
| 이슈마다 문서 5개 (`intent → design → plan → spec → verification`) | 이슈 문서 1장 (`docs/issues/_template.md`) | 단계마다 승인을 받는 흐름은 폭포수에 가깝습니다. 1주 스프린트에서는 "왜·무엇·완료 조건·작업 메모"만 있으면 충분합니다. |
| 이슈 상태 7단계 | `todo → doing → review → done` 4단계 | 칸반 보드와 같은 단계라 매일 갱신하기 쉽습니다. |
| `verification.md` + `docs/verification/` | `.github/pull_request_template.md` 체크리스트 | 검증은 PR에서 리뷰와 함께 하는 게 가장 자연스럽고, 문서를 따로 관리할 필요가 없습니다. |
| `docs/changelog/` 폴더 (날짜별 파일) | `docs/changelog.md` 파일 하나 | 2주 동안 변경 내역은 파일 하나로 충분합니다. |

### 뺀 것
| 원본 | 이유 |
|---|---|
| Next.js·React·shadcn/ui·Tailwind 앱 코드, `package.json` 등 설정 파일 | 아직 스택을 정하지 않았습니다. 특정 스택을 미리 넣으면 선택을 강요하게 되니, 정해지면 `src/`에 추가하고 ADR로 기록합니다. |
| `.storybook/`, `stories/`, `tests/visual/` | 컴포넌트 카탈로그와 시각 회귀 테스트는 UI가 커진 뒤에 의미가 있습니다. 2주에는 설정 비용이 더 큽니다. |
| `DESIGN.md`, `docs/design/` | 원본 앱 전용 디자인 시스템입니다. UI 작업을 시작할 때 필요하면 이슈 문서에 화면 메모를 적고, 규칙이 쌓이면 그때 만듭니다. |
| `tests/unit`, `tests/e2e` 하위 구분 | 스택에 따라 테스트 도구와 위치가 달라서 `tests/` 하나만 두었습니다. |
| `app/`, `components/`, `hooks/`, `lib/`, `styles/`, `public/` | Next.js 전용 폴더 구조라 스택이 정해진 뒤 만드는 게 맞습니다. |
| `references/papers/`, `references/images/` | 빈 폴더입니다. 자료가 생기면 그때 만듭니다. |
| `scripts/`, `.github/workflows/` | 빈 폴더입니다. 자동화(CI)가 필요해지면 추가합니다. |

### 새로 추가한 것
| 항목 | 이유 |
|---|---|
| `docs/sprints/` (계획·리뷰·회고 템플릿) | 원본에는 없지만 애자일의 핵심인 스프린트 계획과 회고를 기록할 곳이 필요합니다. |
| `.github/pull_request_template.md` | 빠진 verification 문서를 대신해 완료 조건 확인을 PR에서 합니다. |
| `src/`, `tests/` | 스택과 상관없이 코드가 들어갈 자리를 미리 정했습니다. |

필요해지면 언제든 원본에서 다시 가져오면 됩니다. 그때는 `docs/adr/`에 이유를 한 줄 남겨 주세요.
