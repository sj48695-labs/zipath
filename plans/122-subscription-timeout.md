# #122 청약 자격 확인 운영 대기·오류·재시도 검증

- 플랜식별자: `12878C82` (유지)
- 출처: [이슈 본문·댓글](https://github.com/sj48695-labs/zipath/issues/122), [12월 6일 PM 지침](https://github.com/sj48695-labs/zipath/issues/122#issuecomment-7442484934), 2026-12-06 회의록과 이번 사용자 지침.
- plan 재작성: 완료. **Phase 1 완료 / Phase 2 미완료**. 운영 수용 조건은 완료하지 않는다.
- 판정 근거: #157 CLOSED, PR #162·#165 MERGED. 12월 6일 댓글은 기존 기능 재구현 없이 배포 SHA 확인 뒤 운영 검증을 요구한다. #165 병합은 기존 증거 보존이며 운영 수용 완료 근거가 아니다. 무라벨도 정상 대상이고 Hold #155는 제외한다.
- 사용자·할 일·전환: 청약 입문자가 대기 안내를 이해하고, 실패해도 입력을 유지한 채 재시도하여 자격 결과를 확인한다.
- 실행·재개·검증 기록: 옆 `122-subscription-timeout.log.md`. 기본 입력으로 읽지 않으며 특정 증적이 필요할 때만 해당 부분을 읽는다.

## 최신 요구사항과 보존 범위

11월 19~21일과 12월 1일·6일 댓글은 기존 10초 안내·45초 timeout·입력 보존·재시도에 대한 **운영 재검증** 범위를 재확인했다. 정상/지연/실패와 버튼 복구를 desktop/390px에서 확인한다. subscription 제출 증거가 없는 audit로 완료 판정하지 않는다.

- 기존 Phase 1 완료 구현·테스트와 모든 `[PN]` 체크포인트를 보존한다. 완료 근거는 `612eeeb`의 테스트 및 `40c1846`의 로컬 8/8·targeted 26 tests 기록이다. PR #162로 develop에 포함됐다. 이 결과를 이번 실행 결과로 재기록하지 않는다.
- Phase 2의 기존 문서·artifact와 커밋 `4197dfc`를 보존한다. 운영 SHA 관계와 실제 성공 증거가 없으므로 `[P2]` 커밋이 있어도 미완료다.
- Hold Draft PR #155는 관측만 하며 수정·재사용·cherry-pick하지 않는다. #128 hydration·#158 실거래가·#157 배포 복구는 별도 범위다.
- 제품 코드·API·DB·공유 fixture·exports·의존성·CI는 변경하지 않는다. 결함이 확인되면 증거와 필요한 수정 범위를 먼저 plan에 반영한다. 공통 추출을 위한 P0는 필요 없다.

## 현재 구조와 develop 대조

현재 원격 `develop=182d7c847e9e8be64588c473fff3d70d98e49d17`은 로컬 조사 HEAD `673a8fa`의 후손(8커밋 앞섬)이다. GitHub compare의 변경 경로에는 plan/log와 #128 이미지뿐이며 아래 청약 제품 코드·복구 spec은 동일하다. PR #165는 `a9850154ff165bbef654d7a889113bc961412d61`로 병합됐다. 원격 `122-subscription-timeout` ref 조회는 HTTP 422이며 이 head의 열린 PR도 없다. 후속 단계에서 다시 조회한다.

| 파일·심볼 | 기존 동작 / 선례 |
| --- | --- |
| `apps/web/src/app/subscription/page.tsx`: `SubscriptionPage`, `COLD_START_HINT_SECONDS`, `REQUEST_TIMEOUT_MS`, `runSimulation`, `handleSubmit`, `handleRetry`, `lastPayloadRef` | 즉시 status, 10초 안내, 45초 timeout 옵션, finally 버튼 복구, 같은 제출 payload 재시도. form 초기화 없음. |
| `apps/web/src/app/subscription/subscription-error.ts`: `getSubscriptionErrorViewModel` | timeout/network/http/unknown 안내 분리. page 한 곳에서 호출. |
| `apps/web/src/lib/api.ts`: `fetchApi`, `fetchResponse`, `ApiError` | AbortController timeout/network/http 정규화, backend envelope 해제. 공유 정책 수정 없음. |
| `apps/web-e2e/tests/subscription-recovery.spec.ts`: `capture`, `expectInputsPreserved`, `expectSuccess`, viewport 반복 | 1280×900·390×844 각각 지연 성공/network/HTTP 503/실제 45초 timeout, 총 8개. 입력 보존·같은 payload·버튼 복구·이전 오류 제거·가로 넘침 검증. |
| `apps/web-e2e/tests/request-feedback.spec.ts`, `apps/web-e2e/tests/announcements.spec.ts` | 지연 실패·응답 보류 선례. 수정하지 않는다. |
| `apps/web-e2e/playwright.config.ts`, `apps/web-e2e/package.json` | ZIPATH_BASE_URL과 chromium project 재사용. timeout 사례는 spec 안의 75초 예산 유지. |
| `docs/verification/122-subscription-timeout.md` | 운영 SHA 불명·preflight 실패·기존 로컬 GREEN과 운영 BLOCKED를 구분하는 보고서 선례. 기존 기록 보존. |
| `.github/workflows/production-web-regression.yml` | Expected/Deployed SHA·URL 기록 선례만 사용. 배포를 유발할 수 있어 검증 목적으로 dispatch하지 않는다. |

디자인은 ui-design match mode다. `apps/web/src/app/globals.css`, `apps/web/tailwind.config.ts`, `apps/web/src/components/layout/SiteHeader.tsx`의 토큰·헤더·쉬운 안내·법적 고지를 유지한다. 초기 미입력 상태를 empty로 확인하며 새 UI는 만들지 않는다.

## Phase별 계획

### Phase 1 (완료): 입력 보존·실패 복구 계약 검증

- 파일: `apps/web-e2e/tests/subscription-recovery.spec.ts` 1개. 커밋 `612eeeb`, 검증 기록 `40c1846`, PR #162를 보존한다.
- 숫자 31/4500/24/2/36·체크박스, 즉시/10초 status, 중복 제출 방지, network/503/실제 45초 취소, 동일 URL/method/body 재시도 성공, 결과·버튼 복구를 두 viewport에서 확인한 기존 8개 테스트다.
- 선례·심볼: 위 표의 현재 spec과 page/error/api. 새 테스트·제품 구현은 추가하지 않는다.
- 완료 근거: 기존 기록의 8/8 GREEN, targeted 26 tests 및 E2E typecheck. 운영 성공의 대체 증거가 아니다. develop과 동일하여 재구현·일괄 재검증하지 않는다.

### Phase 2 (미완료): 운영 배포 식별 후 정상·지연·실패·복구 증거 기록

- 2026-12-06 승인된 /code에서 새 preflight를 수행했다. 현재 alias source SHA/deployment ID는 미확인이고 운영 asset의 simulate 호출에 timeout 옵션·청약통장 필드가 없으며 HTML 필수 고지도 확인되지 않아 **BLOCKED: 운영 배포 SHA 확인/복구 필요**를 유지한다. 상세 증거와 실행 결과는 검증 문서와 옆 log에 보존한다. 배포 신원·구현 반영을 확인한 뒤 아래 남은 운영 검증을 재개한다.

- 의존: Phase 1. 파일: `docs/verification/122-subscription-timeout.md` 1개 + plan 완료 표기·옆 log. 한 관심사이며 약 45 turn 안에 검증→기록→커밋한다. 필요한 배포 증거가 없으면 그 이유를 기록하고 미완료로 유지한다.
- 선례: 현재 검증 문서, 위 복구 spec의 `capture`/`expectSuccess`, workflow의 SHA 기록 형식. 제품 코드는 읽기 참고만 한다.

1. **배포 preflight**: 읽기 전용으로 현재 production alias의 deployment ID/URL/source SHA·조회 시각(KST), 검증 소스 SHA·develop SHA를 확인한다. source 일치 또는 필요한 page/error/api 구현 포함을 대조한다. inactive GitHub deployment, x-vercel-id, 캐시 나이, asset SHA-256만으로 현재 alias source SHA를 확정하지 않는다. HTML 참조 asset의 실제 simulate 옵션은 보조 증거로 사용한다.
2. 청약통장·필수 고지·복구 구현 반영이 없거나 현재 alias SHA를 확인할 수 없으면 `BLOCKED: 운영 배포 SHA 확인/복구 필요`로 남긴다. #157 후속 운영 담당에게 필요한 증거·배포 조건을 보고서에 적는다. 동일 실패 token/workflow 조회, 구버전 화면 대상 8개 assertion, 장시간 실제 요청을 반복하지 않는다. secret·배포·workflow 변경은 수행하지 않는다.
3. preflight 통과 후 브라우저 스킬을 읽고 대응 Chromium executable과 서버 HTTP 상태를 확인한다. 운영 spec의 network 한 사례로 readiness 확인 후 전체 8개를 실행한다. 환경 오류를 제품 실패 또는 PASS로 바꾸지 않는다. 회의에서 발생한 캐시 쓰기 EPERM을 같은 기본 경로로 반복하지 않는다. 필요 시 쓰기 가능한 `/private/tmp` 아래 임시 cache/config/browser 경로와 사용 가능한 Chromium을 확인하여 실행하며 저장소 설정·의존성은 바꾸지 않는다. 브라우저 준비 실패는 환경 차단으로 기록한다.
4. `ZIPATH_BASE_URL=https://zipath-web.vercel.app npm test -w @zipath/web-e2e -- subscription-recovery.spec.ts --project=chromium --workers=1 --retries=0`. mock은 배포된 프론트 상태 처리의 증거로 구분한다. 실제 45초 취소를 HTTP 408 주입·제품 timeout 단축으로 대체하지 않는다. 기존 spec의 main-scoped alert와 입력·payload assertion을 약화하지 않는다.
5. mock 없이 실제 자격 확인을 각 viewport에서 수행한다. 초기/정상 성공, URL/method/status·소요 시간, 입력 유지·결과·버튼 복구를 남긴다. 실제 실패하면 오류·재시도를 제한적으로 관찰하고 실패로 기록한다. 자연 콜드 스타트와 mock 지연 검증을 구분한다. 실제 성공 증거가 없으면 미완료다.
6. desktop 1280×900 / mobile 390×844의 initial/loading/10초/error/retry success 화면, console/network, artifact 실제 경로, 명령·종료 코드·개수·SHA를 기록한다. 고지·가로 넘침·재시도 접근성을 확인한다. P0 주 흐름 실패, P1 대기/복구 차단, P2 읽기/접근성 불편, Skip 시각 취향으로 분류한다. 같은 원인 증상은 #122에 묶고 새 이슈·외부 댓글을 만들지 않는다.
7. 기존 문서·artifact를 삭제하지 않고 새 검증을 날짜로 구분한다. stale한 과거 미완료 기록은 당시 결과로 유지한다. 제품 변경 없는 검증 작업에 전체 API/lint/build를 반복하지 않는다. 실제 결과와 완료 표기를 대조하고 plan/log를 명시적으로 보존한다.

완료 조건: 현재 배포와 검증 소스 관계, 운영 8개 계약 GREEN, 두 viewport 실제 API 성공·입력 보존을 각각 증거로 확인. 하나라도 없으면 미완료다. 커밋: `docs(web): #122 [P2] 청약 운영 재검증 증거 기록`.

## 원격 착지 실패를 반복하지 않는 후속 조건

이 절은 후속 commit-mr 단계의 조건이며 이번 /plan의 실행 명령이 아니다.

- 과거 plan 삭제/수정 충돌을 낸 rebase와 백업 ref replay를 반복하지 않는다. 후속 동기화 단계에서 fetch 후 ancestry·diff를 재확인한다. 현재 확인한 develop은 로컬 HEAD의 후손이므로 가능한 경우 fast-forward로 정렬하고, 새 plan 커밋 때문에 분기됐다면 develop을 현재 브랜치에 merge하는 경로를 사용한다. 이번 /plan에서는 실행하지 않는다.
- 현재 미완료 plan(`12878C82`)과 log를 보존한다. 다른 완료 plan은 복원하지 않는다. 의미 충돌은 정확한 경로·원인을 보고하고 reset·강제 push·worktree 생성·전환·삭제·브랜치 삭제는 하지 않는다.
- 원격 진행이 발견되면 diff를 대조하고 원격 작업을 보존한다. 일반 push 후 원격 SHA를 재조회한다. 실패를 이전 결론으로 연결하지 말고 실제 오류를 보고한다.
- 현재 이 브랜치의 열린 PR은 없다. 후속 단계에서 head가 `122-subscription-timeout`, base가 `develop`인 **Draft PR**을 재조회하고, 없으면 생성한다. 원격 ref가 없어도 현재 로컬 브랜치 작업을 보존하고 일반 push 경로를 사용한다. Hold #155와 CLOSED #160, MERGED #162·#165는 재사용하지 않는다.
- 후속 종료 조건은 **local HEAD = origin 브랜치 SHA = Draft PR headRefOid**, base=develop, isDraft=true, clean worktree다. PR 번호/URL·세 SHA·Draft 상태를 결과에 남긴다. 원격 브랜치만 일치하고 Draft가 없으면 remote-not-synced 해결로 판정하지 않는다.
- 원격 착지 성공과 운영 수용 조건은 독립이다. 동기화가 끝나도 Phase 2 BLOCKED를 완료로 바꾸지 않는다. Ready·merge·auto-merge는 후속 파이프라인 경계에서도 이번 호출의 권한이 아니다.

## 운영 수용 조건

- [ ] 현재 production deployment URL/source SHA와 검증 소스 관계 확인.
- [ ] desktop/390px 정상 성공·제출 직후 안내·10초 안내·중복 제출 방지.
- [ ] 실제 45초 요청 취소·timeout 전용 안내·버튼 복구.
- [ ] network/HTTP 실패 구분·동일 payload 재시도 성공.
- [ ] 성공·지연·실패·재시도 전반의 숫자·체크박스 입력 보존.
- [ ] 재시도 결과 표시·기존 alert/status 제거·모바일 접근성 확인.
- [ ] mock 계약과 실제 운영 API 성공 증거 구분·artifact 보존.
- [ ] Phase 2 완료 표기와 실제 결과 일치, 실행 기록은 옆 log 보존.

## 단계 경계와 자체 검토

이번 /plan은 조사·계획/기록 작성·plan 커밋까지만 수행한다. 사용자 지정 비대화형 파이프라인의 plan 커밋 권한을 따른다. rebase·merge·push·PR 생성/Ready·auto-merge·작업트리 전환/정리·브랜치 삭제·제품 수정·브라우저 운영 검증을 실행하지 않는다. Hold #155를 유지한다.

plan 갱신 완료. 자체 검토 2회: 최신 본문·12월 6일 댓글, P1 완료/P2 미완료 보존, 원격 develop과 청약 구현 동일성, phase 크기·경로·심볼·선례, 운영 SHA 선행 조건, mock/실제 성공 분리, EPERM 우회 경로, 사라진 원격 ref와 후속 Draft 조건을 확인했다. 이번 변경은 문서뿐이므로 제품 테스트는 실행하지 않는다. 조사·실행 기록은 옆 log에 분리한다.

Skills used: plan, ponytail(full), ui-design(match). 후속 브라우저 검증 시 해당 스킬을 읽는다.
