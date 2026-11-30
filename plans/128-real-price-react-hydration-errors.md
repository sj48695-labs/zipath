# #128 운영 실거래가 hydration 잔여 검증

- 플랜식별자: `0D5059C6` (유지)
- 출처: [이슈 본문·댓글](https://github.com/sj48695-labs/zipath/issues/128), [12/1 PM 지침](https://github.com/sj48695-labs/zipath/issues/128#issuecomment-7284910724), 이번 사용자 지침.
- 판정: #157은 CLOSED이고 PR #147·#150은 MERGED다. 잔여 범위는 Production 배포 식별 후 직접 접근·새로고침·월 초기값 경계 검증이다. 과거 7건 재현과 제공된 12/1 audit의 favicon 404만 관측된 결과를 혼용하지 않는다.
- PR 상태 정정: #154도 2026-11-13 MERGED(`406af1bf220ccbc5e5e1aea71b1344b3330f53ea`)다. 기존 plan의 OPEN/Draft 전제를 제거한다. 현재 worktree·브랜치는 재사용하며 새 PR 생성이나 기존 PR 변경을 하지 않는다. 후속 파이프라인이 PR을 마련하면 Draft를 유지한다.
- 상태: **이번 /code 검증 실행 종료. Phase 1 배포 인증 제약, Phase 2 자연 시각 8회·Phase 3 경계 32회 불합격으로 모두 미완료.** `[P1]`·`[P2]` 기록 커밋은 시도 보존이며 수용 조건 통과가 아니다.
- 실행 기록: [128-real-price-react-hydration-errors.log.md](./128-real-price-react-hydration-errors.log.md). 기본 입력에서 제외하며 필요한 증적의 절만 읽는다.

## 사용자와 기대 동작

부동산 입문자가 실거래가 화면에 바로 들어와 현재 계약월을 확인하고 지역을 골라 조회할 수 있어야 한다.
`ui-design` match mode로 `apps/web/src/app/globals.css` 토큰, `apps/web/src/components/layout/SiteHeader.tsx` 헤더·법적 고지와 기존 쉬운 안내를 유지한다. 새 디자인이나 제품 변경은 계획하지 않는다.

## 현재 구조와 보존할 작업

- hydration 수정 PR #147(`0538ac971c5e716c6b7fe6c1dd72bcfbf780e305`), 계약 테스트 PR #150(`5b9178f15167d61fa32adbf91e7b15493126b464`) 및 역사적 `[P1]` 테스트 커밋 `62d3c02`는 보존하며 재구현하지 않는다.
- `apps/web/src/app/real-price/page.tsx`의 `RealPricePage`, `apps/web/src/app/real-price/compare/page.tsx`의 `RegionComparePage`: `dealYmd=""`, `monthOptions=[]`로 시작하고 마운트 `useEffect`에서만 월을 채운다. 서버 계약월 select는 disabled·빈 값·`불러오는 중...`이다.
- 두 화면이 호출하는 `apps/web/src/app/real-price/_lib/monthOptions.ts`의 `buildRecentMonthOptions`는 브라우저 현지 월부터 12개월 내림차순 목록을 만든다. 같은 디렉터리 `monthOptions.test.ts`는 목록 순서·0 채움·연도 경계를 검사한다.
- `apps/web-e2e/tests/real-price-hydration.spec.ts`: `routes`, `collectHydrationIssues`, `expectPendingMonthSelect`, `contractMonthSelect`가 두 경로의 서버 pending·마운트 후 YYYYMM·hydration 오류를 검사한다. 새로고침·390px·현재 월 일치·월 경계는 보완 검증이 필요하다.
- `apps/web-e2e/tests/real-price-status.spec.ts`의 `openSearch`, loading/empty/error·재시도 테스트와 `apps/web-e2e/tests/real-price-timeout.spec.ts`의 `page.clock.install`이 기존 선례다. timeout 전체 회귀는 #158의 범위다.
- `apps/web-e2e/playwright.config.ts`는 운영 URL 기본값과 chromium 프로젝트를 제공한다. 기존 테스트·설정·설치 의존성을 재사용한다.
- 기록 커밋 `a20c910`(과거 증적 보존), `93c9f4e`([P1] 배포 신원 확인 제약), `f8b6d56`([P2] 운영 불합격·환경 제약)은 수정·삭제하지 않는다. 기존 완료 구현과 미완료 운영 수용을 구분한다.

## 범위와 실행 경계

- 이번 /plan은 이 문서와 옆 `.log.md`만 작성·검증·커밋한다. 제품 코드·테스트·설정·fixture·export·배포 변경 없음. 공통 추출 P0 불필요.
- 후속 phase도 기존 수정·테스트를 재작성하지 않고 검증 결과를 옆 로그에 기록한다. 새 필수 조건은 plan에 반영한다. `docs/verification/` 등 별도 문서 체계를 만들지 않는다.
- #158은 실거래가 timeout 전체 검증, #122는 청약 검증이다. favicon은 별도 공통 결함 후보로 분리하고 hydration 오류 건수에 합치지 않는다. 이번 단계에서 새 이슈를 생성하지 않는다.
- 배포 SHA는 PR HEAD·로컬 HEAD·build ID·과거 deployment·preview 성공으로 추정하지 않는다. Production alias 연결 증거가 필요하다.
- 배포 workflow는 SHA 불일치 시 배포를 생성하므로 실행·재실행하지 않는다. secret 생성·배포·승격·복구도 수행하지 않는다.
- Ready·merge·auto-merge·push·rebase·worktree 전환/삭제·브랜치 삭제·정리 절차 호출 금지. 현재 worktree에서만 작업하고 이슈 종료·외부 댓글 게시도 하지 않는다.

## 변경 파일과 phase 단위

- 이번 /plan: `plans/128-real-price-react-hydration-errors.md`, `plans/128-real-price-react-hydration-errors.log.md`.
- 각 후속 phase: 위 두 파일과 필요 시 `output/playwright/128/`의 대표 스크린샷 최대 2개. 관심사 1개·파일 4개 이하의 커밋 단위로 제한한다.
- 기존 증적은 유지한다. 상세 행렬·콘솔·HTML·임시 수집 명령은 로그에 남기고 영구 테스트나 새 의존성을 추가하지 않는다.

## Phase별 실행 계획

### Phase 1: Production alias의 배포 신원 확인 (미완료)

- 파일: 위 plan·로그 2개. 관심사: alias→deployment→SHA 근거 확보.
- 선례: `.github/workflows/production-web-regression.yml`의 `verify-production-deployment`에 있는 `meta.githubCommitSha`, READY, target 필드만 참고한다. workflow는 호출하지 않는다.
- #157 상태와 PR #147·#150·#154, 로컬 HEAD를 읽기 전용으로 재확인한다. #154의 병합 사실은 운영 배포 확인을 대체하지 않는다.
- 인증된 읽기 전용 Vercel 도구/API 또는 alias 연결이 명시된 배포 상세에서 `https://zipath-web.vercel.app`의 deployment ID·URL·production target·READY·commit SHA를 확보한다. #147·#150 포함 여부는 commit ancestry 또는 동일 수정 포함 소스로 확인한다. 문서 전용 PR HEAD와 SHA가 같을 필요는 없다.
- 이전 인증 없는 `vercel inspect` 로그인 대기를 반복하지 않는다. 사용 가능한 인증 경로가 없으면 정확한 제약과 필요한 외부 증거를 남기고 미완료로 종료한다. 인증값은 출력하지 않는다.
- 검증: UTC/KST 시각·출처와 alias 연결·수정 포함 여부를 추적할 수 있어야 합격. 최신 deployment 목록만으로는 불충분하다.
- `[P1]` 결과 커밋을 남겨도 근거가 없으면 완료 표시하지 않는다. Phase 2·3의 독립적 브라우저 관찰은 가능하되 최종 완료는 보류한다.

### Phase 2: 운영 직접 접근·새로고침 검증 (미완료)

- 파일: plan·로그 및 필요 시 대표 desktop/390px 스크린샷 2개. 관심사: 실제 운영 초기화와 기본 흐름.
- 선례·심볼: `real-price-hydration.spec.ts`의 `collectHydrationIssues`, `expectPendingMonthSelect`, `contractMonthSelect`; `real-price-status.spec.ts`의 `openSearch`와 상태 테스트. 실행 전에 해당 브라우저/Playwright 스킬을 읽는다.
- 기존 계약 실행: `ZIPATH_BASE_URL=https://zipath-web.vercel.app npm test -w @zipath/web-e2e -- real-price-hydration.spec.ts --project=chromium --workers=1`.
- 이전 `/nonexistent/devloop-codex-sandbox-no-browser` 실행 경로를 반복하지 않는다. 설치된 브라우저를 확인하고 필요하면 저장소 밖 임시 config로 Chrome channel을 선택한다. 설정·테스트 소스·의존성은 바꾸지 않는다. 실행 불가는 제품 실패와 구분한다.
- 아래 8회 모두 검증한다. 경로×viewport마다 새 context에서 직접 접근 후 같은 URL을 새로고침한다. 매 navigation 전에 console warning/error·pageerror 수집을 시작하고 배열을 초기화한다.

| 경로 | viewport | 진입 |
| --- | --- | --- |
| `/real-price` | 1440×900 | 직접 접근, 새로고침 |
| `/real-price` | 390×844 | 직접 접근, 새로고침 |
| `/real-price/compare` | 1440×900 | 직접 접근, 새로고침 |
| `/real-price/compare` | 390×844 | 직접 접근, 새로고침 |

- 매 시도 HTTP 상태·서버 HTML의 disabled/빈 값/pending 옵션·마운트 후 현재 계약월 값과 라벨·12개월 내림차순·활성화 상태를 기록한다. 브라우저 timezone과 현재 시각을 함께 남긴다.
- React #425/#418/#423, 일반 hydration 오류/경고·관련 pageerror 각각 0건이 합격 조건이다. favicon·기타 오류는 별도 기록한다. DOM 정상만으로 pageerror 누락을 통과시키지 않는다.
- desktop/390px에서 헤더·법적 고지·월 선택·조회/비교 버튼 잘림·가로 넘침·키보드 접근을 확인한다. 기존 route mock 선례로 loading→empty, error→재시도→성공/empty를 확인하고 mock 결과와 실제 운영 탐색을 구분한다. 법적 고지·복구 동작의 기존 미확인 조건도 해소해야 한다.
- 로그에 시각·URL·viewport·행동·기대/실제·오류 원문·명령/종료 코드·캡처 경로를 남기고 발견을 P0/P1/P2/Skip으로 분류한다. 최신 audit와 과거 실패를 새 실행 결과로 복사하지 않는다.
- `[P2]` 기록 커밋과 합격 판정을 구분한다. SHA 미확인/오래된 배포라면 기존 hydration 코드 수정으로 우회하지 않는다.

### Phase 3: 월말·연말 초기값 경계 검증 (신규·미완료)

- 파일: plan·로그 2개. 관심사: SSR과 브라우저 날짜가 달라도 계약월 초기화가 일치하는지 확인.
- 선례·심볼: `apps/web-e2e/tests/real-price-timeout.spec.ts`의 `page.clock.install`, `real-price-hydration.spec.ts`의 오류 수집·월 select, `apps/web/src/app/real-price/_lib/monthOptions.test.ts`의 연도 경계 기대값. 기존 timeout 테스트는 탐색 뒤 clock을 설치하지만 이번 검증은 **navigation 이전에** 설치해야 초기화를 검사할 수 있다.
- Phase 2와 같은 두 경로·두 viewport에서 Asia/Seoul timezone으로 경계 시각마다 새 context를 만든다. 2026-11-30 23:59:59+09:00 → 2026-12-01 00:00:00+09:00, 2026-12-31 23:59:59+09:00 → 2027-01-01 00:00:00+09:00 네 시각을 각각 고정해 직접 접근·새로고침한다(총 32회). 새 영구 테스트 대신 임시 수집 실행과 원문을 로그에 보존한다.
- 기대 첫 값은 순서대로 `202611`, `202612`, `202612`, `202701`이다. 서버 pending 상태는 동일하고 마운트 후 12개 옵션·내림차순·연도 전환·활성화가 맞아야 한다. React/hydration 오류·경고·관련 pageerror는 모두 0건이어야 한다.
- 실제 운영 서버 시간은 바꾸지 않는다. 이 결과는 운영 배포를 대상으로 한 **브라우저 시계 통제 검증**이라고 표시하고 자연 시각 검증과 구분한다. 열린 화면의 자정 자동 갱신은 요구하지 않으며 경계 양쪽의 새 navigation 초기값을 검증한다.
- 기존 helper 단위 테스트는 `npm test -w @zipath/web -- --runInBand --runTestsByPath src/app/real-price/_lib/monthOptions.test.ts`로 재사용한다. 경계 브라우저 검증을 이 단위 테스트로 대체하지 않는다.
- `[P3]` 커밋으로 결과를 보존한다. 통제 환경 제약이나 한 행이라도 미검증이면 해당 조건은 미완료다.

## 완료 조건과 실패 분기

- [ ] Phase 1: Production alias→deployment→SHA와 수정 포함 여부, 출처·시각을 확보했다.
- [ ] Phase 2: 자연 시각의 8회 모두 서버 pending·현재 계약월·12개월 옵션이 일치하고 React/hydration 오류·경고·관련 pageerror 0건이다.
- [ ] desktop/390px 기본 흐름·법적 고지·loading/empty/error·재시도 결과를 남기고 mock/실운영을 구분했다.
- [ ] Phase 3: 월말·연말 양쪽의 통제 시각 32회가 통과하고 기존 월 helper 테스트 결과를 기록했다.
- [x] 기존 구현·커밋·증적을 보존하고 재작성 기록을 옆 로그로 분리했다.
- [x] 승인된 /code 검증 및 phase별 결과 커밋. 배포·push·정리 금지는 유지한다.

배포 신원 미확인은 배포 코드 수정으로 해결하지 않는다. 최신 수정 포함 배포에서도 회귀가 확인되면 해당 증적을 근거로 작은 별도 수정 phase를 계획에 추가한 뒤 진행한다. 이전 실패를 현재 결론으로 재사용하지 않는다. 이번 /code에서는 사용자 지정 전체 test/typecheck/lint/build를 실행하고 실제 결과를 기록한다. 의존성 재설치나 제품 변경으로 검증 제약을 우회하지 않는다.

후속 phase는 합격한 경우에만 완료 마커를 바꾸고 plan·로그를 `git add -f`로 함께 보존한다. 최종 수용을 확인해도 Ready·merge·auto-merge·이슈 종료·cleanup은 실행하지 않고 후속 파이프라인에 상태를 전달한다.

## 후속 수용에 필요한 조건

- 현재 Vercel alias의 deployment ID·URL·production target·READY·SHA를 읽기 전용으로 확인할 수 있어야 한다. 저장 인증은 403 invalidToken이다.
- 수정 포함 배포에서 자연 시각 8회와 경계 32회를 다시 통과해야 한다. 이번 배포는 SSR 계약월 202605, React 오류 조회 7건/비교 8건, 필수 고지 미노출로 실패했다. 완료 커밋 태그와 결과 기록 태그를 혼동하지 않는다.
- 운영 필수 법적 고지와 복구 UX가 로컬 소스에 이미 있으므로 중복 구현하지 않는다. 현재 배포와 소스의 차이는 SHA 증거 없이 특정 커밋의 미배포로 단정하지 않는다.

## 이번 계획 검증

`git diff --check`, 정확한 경로·심볼·선례, phase 번호·완료 마커, 기록 분리, 파일 수와 실행 경계를 자체 검토한다. 빌드·단위 테스트·운영 브라우저 검증은 후속 실행에 남긴다.
