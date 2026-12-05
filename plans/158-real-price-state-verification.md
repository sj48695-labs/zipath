# #158 실거래가 운영 상태·재시도 검증

- 플랜식별자: `28F32CE5` (유지)
- 출처: [#158](https://github.com/sj48695-labs/zipath/issues/158), 본문 `현재 상태 (2026-09-18)` 및 [2026-12-06 PM 댓글](https://github.com/sj48695-labs/zipath/issues/158#issuecomment-7442483897).
- **plan 재작성 완료 / 운영 수용 미완료.** 기존 Draft PR #164, 브랜치 `158-p1-pending-timeout-empty`, 현재 worktree만 재사용한다.
- 범위 판정: 최신 본문·PM 댓글은 과거 Scope보다 우선한다. #157 CLOSED는 배포 확인을 대신하지 않는다. P7 조사는 완료됐지만 Production alias가 수정 구현을 포함한다는 증거는 미확보다. 그 증거 확보 전 P8의 동일 pending 검증을 반복하지 않는다.
- 완료된 P1~P4·P6·P7 및 45초 계약 검사는 재구현하지 않는다. P5 미완료 조건을 P8로 이어간다. 실행 기록은 옆 `.log.md`, 상세 증거는 `docs/verification/158-real-price.md`에 보존한다. 기록 본문을 기본 입력으로 읽거나 plans 전체를 cat하지 않는다.

## 사용자·디자인·범위

부동산 입문자가 지역과 계약월로 실거래가를 조회하고 거래 내역 또는 쉬운 상태 안내를 확인한 뒤 필요하면 같은 조건으로 다시 시도한다.

`ui-design` match mode: `apps/web/src/app/globals.css` 토큰, `apps/web/src/components/layout/SiteHeader.tsx` 헤더·법적 고지, 기존 버튼·상태 문구를 유지한다. desktop 1280×900 / mobile 390×844에서 본 흐름과 loading/empty/error/timeout, 키보드·CTA·가로 잘림을 확인한다. 발견은 P0 Broken/P1 Blocking/P2 Improving/Skip으로 기록한다.

범위는 운영 네 상태·45초 종료·버튼 복구·동일 조건 재시도 검증과 재현 결함의 최소 수정이다. telemetry·신규 차트·직전 월 추천·기존 timeout 재구현·새 디자인·의존성·DB 변경은 제외한다. #128 hydration 전반과 #122 청약은 형제 범위다. 새 이슈/child·브랜치/PR을 만들지 않는다.

## 현재 구조와 선례

| 경로·심볼 | 재사용할 동작·주의점 |
| --- | --- |
| `apps/web/src/app/real-price/page.tsx`: `REQUEST_TIMEOUT_MS`, `runSearch`, `handleSearch`, `handleRetry`, `lastSearchUrlRef` | 45,000ms timeout, finally에서 loading 해제, 마지막 URL 재시도. 기존 loading aria-live·alert·empty·테이블 사용. |
| `apps/web/src/lib/api.ts`: `fetchResponse`, `ApiError` | AbortController timeout/network/http 분류. 헤더 수신 후 body 지연은 재현 전 결함으로 단정하지 않는다. 공유 호출자는 `fetchApi`, `fetchApiForm`, page의 `runSearch`/`runTrendSearch`. |
| `apps/web/src/app/real-price/real-price-error.ts`: `getRealPriceErrorViewModel` | timeout `서버 준비 중이에요`, HTTP `실거래가 조회에 실패했어요`. empty와 구분. HTTP 504 모의 응답은 client timeout 증거가 아니다. |
| `apps/web/src/app/api/real-price/route.ts`: `GET` | backend `/real-price/search` 프록시·오류 정규화. 브라우저 응답 모의는 실제 upstream 검증이 아니다. |
| `apps/web-e2e/tests/real-price-status.spec.ts`: `monthSelect`, `openSearch`, viewport 루프 | loading→success/empty, HTTP error→입력 변경 후 원래 URL 재시도. 법적 고지·aria-live·키보드·CTA·화면 잘림 검사. |
| `apps/web-e2e/tests/real-price-timeout.spec.ts`: `retryFirst`, clock·보류 A/B | 10초/44,999ms/45,000ms·abort·B success·A 종료 후 UI 유지. 실제 동의 버튼으로 쿠키 배너 해제. abort를 무시하는 임의 경쟁까지 검증했다고 표현하지 않는다. |
| `apps/web-e2e/tests/real-price-production.spec.ts`: 실제 요청 테스트, `capture`, `events`, `terminal` | mock/clock 없는 두 viewport 실제 요청. MutationObserver·`performance.measure`로 버튼 비활성 구간 실측, `recovery-duration`의 45,000ms assertion. 48초는 관찰 여유이며 기준 완화가 아니다. 1초 활성 검사·5초 캡처 제한·최종 JSON attachment 재사용. |
| `apps/web-e2e/playwright.config.ts`, `apps/web-e2e/package.json` | 기존 Chromium과 `ZIPATH_BASE_URL` 사용. 전역 설정 변경 없음. |
| `.github/workflows/production-web-regression.yml`: `smoke` | 세 spec은 이미 연결됨. 배포 복구를 유발하는 workflow_dispatch 금지. |

단위 테스트 선례는 `apps/web/src/lib/__tests__/api.test.ts`, `apps/web/src/app/real-price/real-price-error.test.ts`. URL 비교 선례는 `apps/web-e2e/tests/request-feedback.spec.ts`, 직접 접근 선례는 `apps/web-e2e/tests/production-smoke.spec.ts`다. 기존 검사를 복제하지 않는다.

## Phase별 계획

### Phase 1 (완료): success/empty/error 검증 코드 [P1]

- 보존: 기존 `4a2910b`, 현재 이력 `10122e3`.
- 파일·심볼: `apps/web-e2e/tests/real-price-status.spec.ts`의 `openSearch`·viewport 루프.
- loading·success·empty·HTTP error·동일 조건 재시도·버튼 복구·키보드·390px 검사 작성 완료. 운영 통과를 뜻하지 않는다.

### Phase 2 (완료): timeout·늦은 응답 검증 코드 [P2]

- 보존: 기존 `dd3c571`, 현재 이력 `8546c3b`의 [P2]/[P4].
- 파일: `apps/web-e2e/tests/real-price-timeout.spec.ts`. 선례: P1 보류 응답·URL 수집.
- client timer 경계·A abort·B 재시도·A의 늦은 종료 후 UI 유지 코드 완료.

### Phase 3 (완료): 운영 spec·workflow 연결·증거 보존 [P3]

- 보존: 기존 `c87d8b0`·`e0f1d20`·`84a25af`, 현재 이력 `5d56c46`의 [P3]/[P5].
- 파일: `apps/web-e2e/tests/real-price-production.spec.ts`, `.github/workflows/production-web-regression.yml`, `docs/verification/158-real-price.md`.
- 실제 조회 spec·목록 연결 완료. 선례: `production-smoke.spec.ts`·workflow `smoke`. 운영 수용은 미완료다.

### Phase 4 (완료): 로컬 mock 네 상태·45초 계약 검증 [P4]

- 파일: status/timeout spec, `docs/verification/158-real-price.md`, 옆 log. 선례: P1/P2.
- 두 viewport 10건 GREEN·상태 screenshot·키보드·모바일 검증 완료. timeout spec의 실제 쿠키 동의 처리도 보존한다.
- 기존 환경 실패와 통과 증거는 보고서에 유지한다. 로컬 mock 결과를 운영 성공으로 바꾸지 않는다.

### Phase 5: 실제 운영 조회 수용 검증 [P5, 미완료 → P8에서 계속]

- 보존: `5d56c46`, 실패 증거 복원 `283c4cb`. 파일: production spec·검증 보고서·옆 log.
- 실제 운영 pending·법적 고지 부재의 실패 증거를 유지한다. 운영 success/empty/timeout/error·45초 종료·버튼 복구·재시도 수용은 미완료다.
- 별도 P5 재실행은 하지 않는다. 아래 P8이 미완료 조건과 검증을 전부 이어받는다.

### Phase 6 (완료): 운영 증거 수집 대기 수정 [P6]

- 보존: `94f9c3a` (PR #163 병합 `8bf8c68`).
- 파일·심볼: production spec의 `capture`, 증거용 `isEnabled`, 재시도 준비·쿠키 동의. 선례: timeout spec의 동의 처리.
- 활성 검사 1초·캡처 5초 제한과 실패 이벤트·JSON 수집을 보존한다. 과거 실행 결과는 보고서/log에 둔다.

### Phase 7 (완료): 운영 배포 식별·진입 조건 기록 [P7]

- 보존: `01942a8`. 파일: `docs/verification/158-real-price.md`, plan·옆 log.
- GitHub deployment/status와 접근 가능한 메타데이터 조사·확인 불가 사유 기록 완료. 이는 alias SHA 확인 성공을 뜻하지 않는다. P7 문서를 다시 작성하지 않는다.
- 선례: 보고서 `/code P7 운영 배포 식별` 절. 실패 원인이 필요할 때만 그 절을 읽는다. Preview 성공·HTTP 200·동일 ETag는 Production SHA 증거가 아니다.

### 기존 리뷰 수정 (완료): 운영 45초 계약 오탐 제거

- 보존: `fa34f2743f6a7638eb92e3861256691d3bf73ddc`.
- 파일·심볼: production spec의 MutationObserver, `real-price-recovery`, `recovery-duration` 및 45,000ms assertion.
- 47초 모의 응답 실패, 100ms 정상·HTTP 오류 후 동일 URL empty 재시도 통과 증거를 보존한다. 이 검사를 재구현하거나 측정값 부재/45초 assertion을 완화하지 않는다.

### Phase 8 (미완료): 확인한 운영 배포의 조회 종료·재시도 검증 [P8, 미완료]

- 의존성: P7 조사 완료 및 **현재 Production alias의 SHA가 기존 제품 수정(45초 timeout·오류 안내·재시도)을 포함한다는 근거 확보**. 단순 새 배포 확인만으로 진입하지 않는다. 검증 코드 커밋 `fa34f27`의 Preview 성공도 제품 운영 배포 증거가 아니다.
- 관심사 하나·약 45 turn·변경 최대 4개: `docs/verification/158-real-price.md`, 이 plan, 옆 log, `apps/web-e2e/tests/real-price-production.spec.ts` (새 측정 결함 재현 시만).
- 선례·심볼: 기존 production spec의 실제 조회·`capture`·`terminal`·`actual-production-observations`, 위 45초 실측 검사. 네 상태 선례는 status의 `openSearch`·viewport 루프와 timeout의 `retryFirst`·clock/abort다.
- **진입 확인:** 읽기 전용 GitHub deployment/status 또는 접근 가능한 Vercel 메타데이터·배포 소유자 증거로 alias 연결 배포 URL·SHA·시각을 확인하고, 해당 SHA의 제품 변경 포함 여부를 소스/이력과 대조한다. 명령 예: `gh api 'repos/sj48695-labs/zipath/deployments?environment=Production&per_page=5'` 및 해당 deployment statuses. 오래된 inactive 레코드·Preview·ETag만 있으면 증명 실패다. 동일한 실패 조회/인증 로그인을 반복하지 않고 소유자에게 필요한 alias/SHA 증거를 기록한 뒤 P8 미완료로 종료한다. 배포/승격은 수행하지 않는다.
- **환경 준비:** 현재 설치된 Playwright 버전의 Chromium/headless shell launch를 먼저 확인한다. 캐시 EPERM·revision 누락이면 쓰기 가능한 임시 경로와 현재 버전의 브라우저를 사용한다. 존재하지 않는 경로·실패한 sandbox launch를 반복하지 않는다. 준비 실패는 환경 실패로 남긴다.
- **실제 조회:** `ZIPATH_BASE_URL=https://zipath-web.vercel.app npm test -w @zipath/web-e2e -- real-price-production.spec.ts --workers=1` (필요하면 확인한 `PLAYWRIGHT_BROWSERS_PATH` 지정). mock·clock 없이 desktop/390px의 지역·월·요청 URL·응답/실패·종료·버튼 enabled·동일 URL 재시도를 수집한다. 법적 고지 실패도 유지하면서 실제 요청/terminal JSON을 우선 확보하고 부가 screenshot은 기존 제한 안에서 수집한다.
- **네 상태 계약:** 같은 배포의 UI를 대상으로 기존 `real-price-status.spec.ts real-price-timeout.spec.ts --workers=1`도 위 운영 base URL에서 실행한다. 이 10건은 운영 페이지의 응답 mock/clock 계약 검사라고 명시한다. 기존 로컬 GREEN과 이번 배포의 UI 계약을 구분하고 실제 upstream 네 상태 성공으로 표현하지 않는다. 추가 로컬 10건 반복은 새 코드 변경/실패가 있을 때만 한다.
- **시간·복구:** 기존 실측값 `recoveryMs <= 45_000`과 값 존재 assertion을 유지한다. 48초 poll 여유로 45초 위반을 통과시키지 않는다. error/timeout은 CTA를 키보드로 실행해 동일 조건 재시도 종료를 확인한다. success/empty면 실제 관찰 상태만 표시한다. 운영에 발생하지 않은 오류/재시도는 모의 검증과 구분한다.
- **UI:** loading aria-live·empty/timeout/error 메시지 구분·법적 고지·390px CTA와 가로 잘림·키보드 접근을 screenshot으로 직접 확인한다. P0/P1/P2/Skip으로 기록한다. 형제 범위 실패는 별도 표시한다.
- **검증/커밋:** spec 변경 시 `npx tsc --noEmit -p apps/web-e2e/tsconfig.json`과 관련 회귀 검사만 추가한다. 문서만 변경하면 `git diff --check`. 전역 config·새 spec/helper·전체 API 테스트를 추가하지 않는다. 커밋: `test(web): #158 [P8] 확인한 운영 배포의 조회 상태 검증`.
- **완료:** 아래 수용 표에 실제 운영/운영 페이지 응답 mock/기존 로컬 mock/미관찰을 구분해 증거를 채운다. 배포 미확인·환경 실패·운영 pending·계약 위반이 남으면 P5/P8 미완료를 유지한다. mock GREEN만으로 운영 수용을 닫지 않는다.

### 리뷰 보완 [P9, 완료]: 결과 안내까지 45초 측정

- 재현 결함: 버튼을 100ms에 복구하고 empty를 47초에 표시하는 모의 페이지가 production spec에서 두 viewport 모두 통과한다. 버튼 복구만으로 측정을 종료해 결과 안내 지연을 누락한다.
- 범위·호출 경로: `real-price-production.spec.ts`의 MutationObserver·`recovery-duration`, 이를 import하는 기존 `output/playwright/158-review-contract-check.ts`, 이 plan 및 검증 보고서만 수정한다. 제품·공유 API·기존 네 상태 검사는 변경하지 않는다.
- 최소 수정: 기존 측정 종료 조건에 alert/empty/거래 행 존재를 추가한다. 45,000ms assertion과 48초 관찰 한도는 유지한다.
- 회귀 검사: 기존 재현 소스의 `REVIEW_EARLY_RECOVERY_MS=100`으로 47초 지연을 실패 처리하는지 확인하고, 100ms 정상 및 HTTP 오류 후 동일 URL 재시도의 두 viewport 통과를 확인한다. 상세 실행·결과는 검증 보고서의 이번 리뷰 절에 남긴다.
- 결과: 수정 전 지연 2건 통과 → 최종 수정 후 45초 assertion에서 2건 기대 실패. 정상 2건·HTTP 오류 후 재시도 2건 통과, E2E 타입 검사·diff 검사 통과.
- 이 검증은 모의 페이지의 검사 코드 회귀 검증이다. P5/P8 운영 수용과 배포 진입 조건은 미완료로 유지한다.

## 수용 조건과 미완료 조건

| 조건 | 필요한 증거 |
| --- | --- |
| 검증 대상 일치 | Production alias→배포 URL/SHA/시각 및 제품 수정 포함 근거 |
| 정상 테이블 또는 명시적 empty | 두 viewport 실제 조회 종료와 관찰 상태, 모의 네 상태 결과 별도 |
| 45초 종료·버튼 복구·재시도 CTA | 기존 timer 경계 검사 + 실제 recovery-duration/버튼 상태, 재시도 동일 URL |
| empty와 timeout/error 구분 | 네 상태 상호 배타 assertion·screenshot, 실제 미관찰은 명시 |
| aria-live·법적 고지·390px CTA·키보드 | 배포 확인 후 두 viewport 직접 확인 |
| 늦은 A가 B/timeout을 덮어쓰지 않음 | 기존 abort/A/B 계약 유지, 응답 모의 증거로 표시 |
| 결과 재현성 | 실행일 KST·URL·소스/운영 SHA 근거·명령/exit·JSON/screenshot 경로·P0/P1/P2/Skip |

재현된 현재 소스 결함만 다음 작은 `[P9]` phase로 확장한다. 먼저 원인·정확한 파일/심볼·호출자·회귀 테스트를 plan에 적고 회귀 검사→최소 수정→동일 흐름 검증을 수행한다. 후보는 page의 `runSearch`/`handleRetry`, error view-model, route `GET`다. 공유 `fetchResponse` 원인이면 위 모든 호출자와 `lib/__tests__/api.test.ts`를 확인한 별도 phase로 한다. 구버전 배포·환경 실패를 추측성 제품 수정으로 해결하지 않는다.

## 보존·실행 경계

- 기록은 옆 log·검증 보고서에 추가하고 기존 실패 캡처·P7 문서·계약 테스트를 보존한다. 기록에서 생긴 새 필수 조건은 plan에도 반영한다. 완료 표시 갱신 시 plan과 옆 log를 `git add -f`로 함께 보존한다.
- 이번 `/plan`은 조사·plan/log 갱신·plan 커밋까지만 수행한다. 제품 변경·운영 브라우저 재검증·push·Ready·merge·auto-merge·배포·workflow_dispatch를 실행하지 않는다. PR #164는 Draft를 유지한다.
- worktree 전환/정리·브랜치 삭제·마무리 스킬은 실행하지 않는다. 이후 실행·리뷰·병합 판단·cleanup은 후속 파이프라인 소관이다.
