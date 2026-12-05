# #122 plan 실행·재개 기록

이 파일은 실행 증적이다. `/plan`·`/code`의 기본 설계 입력은 옆 `122-subscription-timeout.md`이며, 실패 원인을 조사할 때 필요한 항목만 읽는다.

## 2026-11-13 기존 plan에서 분리한 기록

아래는 기존 plan의 운영 조사 및 재개 기록 원문이다. 당시 관찰이며 현재 상태로 단정하지 않는다. 설계·phase·미완료 조건은 plan에 유지했다.

### 운영 증거의 한계

- #122는 2026-06-28 재오픈되었고, 2026-09-18 본문·댓글은 배포 후 재검증으로 범위를 축소했다. 초기 댓글의 실거래가 일반화는 최신 지침에 따라 #158 소관이다. #128도 별도 범위다.
- 최근 Production web regression [run 35434014334](https://github.com/sj48695-labs/zipath/actions/runs/35434014334)는 `VERCEL_TOKEN repo secret is required to promote production.`으로 실패했다. 과거 실패 로그이며 현재 secret 유무를 단정하지 않는다.
- GitHub Production deployment 마지막 기록은 `e42afda31ec08f5969f9796315232ec92f1b9cd9` (2026-05-05). 이 기록만으로 **현재 Vercel alias가 제공하는 SHA를 확정할 수 없다**.
- `/tmp/pm-meeting-s8iAtT`는 존재하지 않는다. 사용자 PM 지침과 이슈의 최신 회의 댓글을 사용했다.
- plan 단계의 Playwright CLI 운영 접속 시도는 기본 npm 캐시 EPERM 후 `/tmp` npm 캐시로 우회했으나, 브라우저 daemon의 `~/Library/Caches/ms-playwright/daemon` 생성도 EPERM으로 종료했다. 브라우저 시각/흐름 검증은 아직 하지 못했다. 후속 실행에서는 허용된 daemon/cache 경로를 구성하거나 사용 가능한 브라우저 도구를 사용한다. 전역 캐시 소유권 변경은 하지 않는다.
- 기존 plan 파일은 없으며, 이전 구현 커밋 `49fe40e`, `bf210ff`, `498a8df`는 현재 HEAD 이력에 있다. PR #125/#144는 MERGED, #160은 CLOSED, #155는 OPEN Draft Hold이다. 이전 phase 번호를 재개하거나 닫힌 PR을 복구하지 않는다.


- 재개 체크포인트(2026-11-11): 기존 잔여 증거는 `3c10504`로 보존. 오류 모델/API targeted 26 tests 및 E2E tsc, 전체 lint/build 통과. 로컬 SSR에서 필수 고지 확인. Chromium 기본 버전 불일치는 설치된 브라우저를 지정하는 `/tmp/122-pw.config.ts`로 우회했으나 로컬 HTTP 500과 실행 지연으로 복구 계약 GREEN은 여전히 미확인. 구현을 재작성하지 않으며 phase 완료로 표시하지 않는다.

- /code 체크포인트: 6개 복구 계약 테스트 작성 및 E2E TypeScript 검사 통과. 운영은 법적 고지 검사에서 실패, 로컬은 첫 페이지 준비 지연으로 실패하여 GREEN 미확인. `[P1]` 체크포인트는 검증 완료를 뜻하지 않으며 후속 실행에서 GREEN 확인이 필요하다.

- /code 체크포인트: `docs/verification/122-subscription-timeout.md`에 운영 실패와 배포 SHA 조회 차단 근거 기록. 수용 조건은 미완료로 유지한다.

## 2026-11-13 plan 재검토

- 시작 HEAD: `6c2fd5fb777c8476f5dca94fab6dbf1d79a2951d`, 시작 작업 트리 clean.
- 최신 본문·전체 댓글을 `gh issue view 122 --json ...`로 확인. 11월 13일 댓글 `6845472986`은 성공·지연·timeout·실패에서 입력 보존/재시도를 명시하며, subscription이 없는 audit로 해결 판정하지 말라고 지시한다.
- `gh issue view 157`: CLOSED. `gh pr view 159`: MERGED (`78e2077f7bf2bdc2d23401ddb942b7f698bb81bd`). `gh pr view 155`: OPEN Draft. 변경하지 않았다.
- 원격 브랜치 SHA는 사용자 입력과 같은 `8228375b67e204817360e18a58aca59aa5f4c7f9`. 로컬 HEAD와 다르므로 reset/rebase/push하지 않았다. GitHub compare는 로컬 전용 SHA로 HTTP 404였으며, 로컬 git 객체와 원격 commit API를 읽는 방식으로 전환했다.
- 원격 SHA는 `0884b07`을 부모로 하는 `wip: 자동 저장 (DevLoop 종료)` 커밋. 완료된 검증의 증거로 사용하지 않는다.
- `gh run list`: 최신 Production web regression run `35434014334`는 failure. 마지막 GitHub Production deployment는 ID `4588149208`, SHA `e42afda31ec08f5969f9796315232ec92f1b9cd9` (2026-05-05). 현재 alias source SHA는 이번에도 확인하지 않았다.
- `/tmp/pm-meeting-ww5VhN`은 존재하지 않았다. 사용자 PM 지침과 최신 이슈 댓글을 근거로 사용했다.
- 이번 단계에서는 브라우저·제품 테스트를 재실행하지 않았다. 기존 검증 문서의 서버 경합/브라우저 경로 실패를 근거로 후속 실행에 단일 서버 readiness와 브라우저 사전 확인을 요구한다.
- 기존 `[P1]`/`[P2]` 커밋은 보존. 기존 plan과 검증 문서 모두 GREEN 미확인이라고 명시하므로 완료 마커를 만들지 않는다.
- 자체 검토 2회: 범위/댓글 반영, 기존 커밋 보존, phase 크기, 실행 환경 선행 조건, 운영 SHA와 PASS 구분, 기록 분리를 확인. plan 작성 단계 완료, 구현·운영 수용 조건 미완료.


## 2026-11-13 /code #122 — Phase 1 완료

- 현 worker가 순차 TDD 수행. 새 기능을 재구현하지 않고 복구 계약 테스트를 먼저 보강했다.
- RED: 준비된 빌드 서버의 network 사례에서 `getByRole("alert")`가 제품 오류와 Next `__next-route-announcer__` 두 개를 찾아 실패했다. GREEN: `main`으로 오류 선택자를 한정한 뒤 8/8 통과(exit 0, 151.2초). 기대값은 완화하지 않았다.
- 숫자 31/4500/24/2/36 및 체크박스의 대기/성공/실패 입력 보존, 503→동일 payload 성공 복구 보강. 45초 하한 기준은 클릭 직전으로 이동했다.
- 준비 실패: sandbox Chromium SIGABRT, dev watcher EMFILE/404. sandbox 밖 Chromium 및 watcher 없는 빌드 서버 3126으로 전환 후 HTTP 200·필드·고지를 확인했다. 초기 실패는 기능 실패로 판정하지 않았다. dev 종료 뒤 build/start 방식으로 확정했다.
- targeted web 2 suites/26 tests, E2E tsc exit 0. 전체 web 11 suites/51 tests, API 20 suites/217 tests, web/API tsc, turbo lint(5 cached), build(3 cached) exit 0. diff --check 통과.
- E2E: `ZIPATH_BASE_URL=http://127.0.0.1:3126 npx playwright test --config=/tmp/122-playwright.config.ts subscription-recovery.spec.ts --workers=1 --retries=0 --output=output/playwright/122/current-local`.
- 임시 config는 설치된 Chromium 1228 executablePath만 지정하고 제품/의존성/config를 변경하지 않았다. 재현 config·원본 JSON·표준 검증 로그는 `output/playwright/122/current-verification/`에 보존한다. 상태별 화면은 `output/playwright/122/current-local/` attachment 경로에 남아 있다.
- 제품 코드 변경 없음. 기존 SiteHeader의 필수 `참고용이며 법적 효력 없음` 고지를 초기 화면에서 검증했다.


## 2026-11-13 /code #122 — Phase 2 운영 관찰, 미완료

- Phase 1 8/8 GREEN 뒤 운영 preflight에서 고지/청약통장 필드 누락을 확인하여 운영 mock spec 반복은 생략했다.
- mock 없는 실제 요청 1회: 50,004ms에도 확인 중. 운영의 10초 안내/45초 취소/복구/실제 API 성공은 확인되지 않았다. 관찰 종료 후 navigation 취소는 제품 timeout으로 간주하지 않는다.
- GitHub 최신 Production deployment inactive, 현재 alias SHA 불명. Vercel token 실패 경로 재시도/배포 복구/secret/workflow 변경은 수행하지 않았다.
- 운영 조건은 계속 미완료. 상세 보고서 `docs/verification/122-subscription-timeout.md`, 보존 증거 `output/playwright/122/current-live/evidence.json` 및 직접 확인한 desktop-after50/mobile-initial PNG.
- API 217/web 51/targeted 26/E2E 8, E2E/web/API typecheck, lint/build 모두 exit 0. 구현 이후 표준 검증 완료. 후속 review/simplify는 파이프라인에 남긴다.


## 2026-11-14 /code 122 — Phase 2 preflight 체크포인트

- 재개 HEAD `40c1846`, Phase 1 완료 유지. 제품 코드/TDD 재구현 없이 남은 운영 조건을 확인했다.
- 과거 실패 경로를 반복하지 않고 현재 alias의 HTML이 실제 참조하는 page asset을 조회했다. 로컬 simulate timeout 옵션과 청약통장/지연 안내가 운영 asset에 없는 차이를 보존했다. 상세 증거는 `docs/verification/122-subscription-timeout.md`의 2026-11-14 절과 `output/playwright/122/20261114-preflight/asset-evidence.json`.
- 운영 SHA 미확인과 preflight 실패 때문에 Phase 2 `(완료)` 및 운영 수용 체크박스를 변경하지 않는다. `[P2]` 커밋은 차단 증거의 체크포인트다.
- Playwright CLI wrapper 실행 비트가 없어 bash로 읽어 실행했으나 npm 사용자 캐시 EPERM으로 시작하지 못했다. 전역 캐시 권한이나 의존성을 변경하지 않았다. 이번에는 HTTP/asset 대조로 전환했으며 브라우저 성공으로 기록하지 않는다.
- 새 제품 로직이 없어 새 RED/GREEN 테스트는 만들지 않았다. 기존 Phase 1의 TDD 테스트/8개 GREEN 및 실패 기록을 보존한다. simplify/최종 품질 검토는 후속 파이프라인에 맡긴다.


이번 호출 최종 검증: API 20 suites/217 tests, web 11 suites/51 tests, E2E/web/API `tsc --noEmit` 모두 exit 0. `npx turbo lint` 5 tasks, `npx turbo build` 3 tasks 모두 exit 0 (Turbo cache). `git diff --check` 통과. 실행 원본 로그와 명령/종료 코드는 `output/playwright/122/20261114-preflight/{api,web,lint,build}.log` 및 `checks.json`에 보존한다. 운영 브라우저 계약/실제 API는 이번 호출에서 미실행이며 이 로컬 검증으로 대체하지 않는다.

- 체크포인트는 `docs(web): #122 [P2] 운영 배포 자산 대조와 전체 검증 기록`으로 보존한다. push/PR 변경·worktree/브랜치 정리는 수행하지 않는다.

## 2026-11-21 rebase 충돌 해결

- develop의 과거 완료 플랜 정리와 이번 별도 운영 재검증 기록을 구분했다. 현재 플랜과 이 실행 증적은 운영 수용 조건이 미완료이므로 보존한다. 과거 완료 플랜의 범위나 완료 상태를 현재 플랜에 합치지 않는다.
- 2026-11-14 asset 대조 및 로컬 검증 기록을 그대로 보존한다. Phase 1 완료·Phase 2 BLOCKED와 배포/secret/workflow 변경 금지를 유지하며, 이번 문서 병합으로 운영 검증을 통과 처리하지 않는다.

## 2026-12-01 /plan 재검토 완료

- 최신 #122 본문·댓글(12월 1일 포함), 회의록의 #122 지침, #157 CLOSED·#162 MERGED·Hold #155 OPEN Draft를 읽기 전용으로 확인했다. 현재 브랜치에 열린 PR은 없다.
- 기존 plan의 실행성 문장을 이 기록으로 분리한다: 이전 /code는 6개 테스트를 8개로 보강하고 GREEN을 확보했다. 기존 Phase 2 기록 커밋 8f45968/0884b07/3c10504/6c2fd5f 및 실패 증적은 보존한다. 기존 문서에서 과거 완료 플랜 E2A91C4F와 현재 운영 플랜 12878C82를 구별한 결정을 유지한다.
- 사용자 remote-not-synced 피드백의 특정 원인을 확인하기 위해 376d743의 stat과 기존 log의 rebase 항목, 검증 문서의 Phase 1 완료·Phase 2 BLOCKED 부분만 조회했다. 전체 log를 기본 입력으로 읽지 않았다.
- 최초 fetch는 FETCH_HEAD 쓰기 권한 때문에 실패했다. 승인된 git fetch 재실행은 성공했다. 조회 결과 HEAD=origin/122-subscription-timeout=4197dfc6805b5216d882e367a59ae06fe256dc3b, origin/develop=406af1bf220ccbc5e5e1aea71b1344b3330f53ea. develop 조상 검사 exit 0, develop..HEAD는 4197dfc 하나. page/error/api/복구 spec diff는 없다.
- 따라서 과거 376d743 replay/rebase를 반복하지 않는다. 현재는 재정렬 불필요하며 향후 base가 전진하면 merge 경로로 원격 작업·미완료 plan/log를 보존하도록 후속 조건을 plan에 반영했다. 이번 호출에서 merge/rebase/push/PR 변경은 하지 않는다.
- Phase 1 완료·Phase 2 미완료 보존. 운영 배포 확인 후에만 실흐름 검증한다. local/origin 일치는 확인했으나 열린 Draft가 없어 원격 착지 전체 후조건은 미충족이다. 후속 commit-mr가 Draft 생성/갱신 뒤 세 SHA와 Draft 상태를 확인해야 한다.
- plan 전체를 중복 없이 재작성하고 자체 검토 2회 완료. 제품 테스트·운영 브라우저 검증은 이번 문서 단계에서 실행하지 않았다. 이번 plan과 옆 log만 명시적으로 git add -f하여 plan 커밋으로 보존한다.


## 2026-12-01 02:19 KST 운영 preflight 재확인

**Phase 1 완료 유지 / Phase 2 BLOCKED: 운영 배포 SHA 확인/복구 필요.** 이번 승인된 `/code 122`에서는 미완료 Phase 2의 배포 preflight를 수행했다. 제품 코드와 복구 spec은 원격 develop과 동일하므로 기존 TDD 구현을 재작성하지 않았다.

- 검증 소스: `595932f6b5a80bd9ac4bf70e89ddc747b96f5aec`. `git ls-remote`로 원격 develop=`406af1bf220ccbc5e5e1aea71b1344b3330f53ea`, 이슈 브랜치=`4197dfc6805b5216d882e367a59ae06fe256dc3b`를 확인했다. fetch는 sandbox의 FETCH_HEAD 쓰기 제한으로 실패하여 원격 ref를 읽기 전용 조회했다. rebase나 브랜치 전환은 하지 않았다.
- 조회 시각: `2026-11-30T17:19:18.778231+00:00` (12월 1일 02:19:18 KST). 운영 `/subscription` HTTP 200. HTML에는 정확한 필수 고지와 청약통장 입력이 없다.
- HTML 참조 asset: `/_next/static/chunks/app/subscription/page-5fce9b6a350a046a.js`, SHA-256=`cd6792b1327a496e5ab1948a44d3551c80128d61ed9c2279f197f4f3b6d3fe47`. 이전 관측과 동일하지만 이번 요청으로 새로 수집했다. 실제 simulate 호출 옵션은 method/body뿐이며 `timeoutMs`, `savingsMonths`, 10초 안내가 확인되지 않는다. 이 asset 해시는 Git source SHA가 아니다.
- GitHub 최신 Production deployment=`4588149208`, source=`e42afda31ec08f5969f9796315232ec92f1b9cd9`, 상태=`inactive`, URL=`https://zipath-fp76nizas-sj48695s-projects.vercel.app`. 현재 production alias의 source SHA·deployment ID는 확인되지 않았다. 실패했던 Vercel token 조회나 workflow 실행을 반복하지 않았다.
- 로컬 UI에는 `SiteHeader.tsx`의 **참고용이며 법적 효력 없음** 고지가 이미 있고, page의 10초 안내·45초 timeout·finally 버튼 복구·동일 payload 재시도가 유지된다. 운영 배포 문제를 코드 중복 추가로 처리하지 않았다.
- **P1:** 현재 alias에 복구 구현과 법적 고지 반영 확인 필요. **P0/P2:** 이번 브라우저 실흐름 미실행으로 새 판정 없음. **Skip:** 새 디자인·API/DB/CI·의존성·형제 이슈 변경. Hold PR #155는 수정하지 않았다.

preflight 실패로 계획의 중단 조건을 적용했다. 운영 8개 계약·mock 없는 실제 API·desktop/390px screenshot·버튼 복구 성공은 이번에 검증하지 않았으며, 과거 로컬 GREEN으로 운영 성공을 대체하지 않는다. 운영 담당이 현재 alias의 deployment URL/source SHA와 복구 구현 반영을 확인한 뒤 계획의 8개 계약 및 두 viewport 실제 성공을 검증해야 한다. 배포·secret·workflow 변경은 수행하지 않았다.

이번 실행 증거: `output/playwright/122/20261201-preflight/asset-evidence.json`, `source-evidence.json`, `subscription.html`, `subscription-page.js`, `checks.json`, `typechecks.json`, 각 검사 로그. 원본 응답·명령·실패 기록을 보존한다.

검증: targeted 2 suites/26 tests, web 전체 11 suites/51 tests PASS. web/API/E2E `tsc --noEmit --incremental false` 모두 exit 0. `npx turbo lint` 5/5, `npx turbo build` 3/3 성공(모두 Turbo cache). API 결과는 아래 최종 기록을 따른다. 문서·증거만 변경했으므로 새 RED/GREEN 구현 사이클은 필요하지 않으며 기존 Phase 1 완료 근거를 유지한다.

최종 결과: `npm test -w @zipath/api -- --watchman=false` PASS: 20 suites / 217 tests, exit 0. 초기 실행 중단을 PASS로 바꾸지 않고 별도 로그에 보존했다. `git diff --check`와 preflight JSON·원격 소스 대조의 일관성 assert도 통과했다. Phase 2는 운영 SHA·복구 배포·실제 성공 증거 부족으로 계속 미완료다. 체크포인트는 `#122 [P2]` 문서/증거 커밋이며 제품 변경·push·PR 변경·worktree/브랜치 정리는 수행하지 않았다.


## 2026-12-06 /plan 갱신 완료

- 시작 상태: plan 삭제가 staged 상태. 미완료 설계 보존 규칙에 따라 HEAD의 plan을 복원하고 최신 요구사항으로 갱신했다. 기존 log는 기본 입력으로 읽지 않았다.
- 이슈 #122 OPEN/무라벨. #157 CLOSED. 최신 12월 6일 댓글과 지정 회의록을 읽었다. Hold #155 OPEN/Draft는 읽기 조회만 했으며 변경하지 않았다.
- PR #165 MERGED, merge SHA a9850154ff165bbef654d7a889113bc961412d61. 로컬 조사 HEAD 673a8fa, 원격 develop 182d7c847e9e8be64588c473fff3d70d98e49d17. GitHub compare ahead_by=8, behind_by=0이며 청약 제품/spec diff 없음.
- 원격 branch commit 조회는 HTTP 422(No commit found). 같은 조회를 반복하지 않고 PR head 목록으로 병합/열린 PR 상태를 확인했다. 현재 이 head의 열린 PR 없음.
- page의 10초/45초/runSimulation/handleRetry, error view model, 공유 API, recovery spec 8개와 config·디자인 토큰을 직접 확인. 서브에이전트·제품 수정·브라우저·배포·rebase·push·PR 생성/Ready·merge·정리는 실행하지 않았다.
- P1 완료, P2 미완료 유지. 운영 상태는 이번 실행에서 검증하지 않았고 과거 BLOCKED를 현재 실패로 확정하지 않았다. 자체 검토 2회 후 plan 갱신 완료.

### plan에서 분리한 이전 판정·실행 기록

- 판정 근거: #157 CLOSED와 PR #162 MERGED는 확인했다. 최신 댓글은 기존 기능 재구현 없이 Production 배포 식별 후 운영 검증을 요구한다. #157 종료는 현재 운영 반영의 증거가 아니다.

2026-12-01 fetch 기준 `origin/develop=406af1b`, 로컬 HEAD와 `origin/122-subscription-timeout=4197dfc6805b5216d882e367a59ae06fe256dc3b`. develop은 HEAD의 조상이며 이슈 전용 커밋은 `4197dfc` 하나다. 아래 제품 코드·복구 spec은 develop과 diff가 없다. 향후 실행 시 SHA를 다시 조회한다.

- 2026-12-01 재확인: 운영 HTML·페이지 asset이 기존 복구 구현과 다르고 현재 alias source SHA도 미확인이다. **BLOCKED 유지**. 새 증거는 `output/playwright/122/20261201-preflight/`, 실행 결과는 옆 log와 검증 문서에 보존한다. 운영 담당의 배포 식별·구현 반영 확인 전에는 운영 계약을 반복하거나 완료 처리하지 않는다.

- 과거 실패는 `376d743` replay 중 develop이 삭제한 plan 2개를 수정하는 충돌이었다. 현재는 develop 위 `4197dfc` 한 커밋이므로 과거 커밋열·백업 ref를 재생하거나 같은 rebase를 반복하지 않는다. 후속 fetch 때도 develop이 HEAD의 조상이면 rebase를 생략한다.
- 이후 develop이 전진해 정렬이 필요하면 현재 develop을 이 브랜치에 merge하는 경로로 전환한다. 삭제된 **과거 완료 plan**은 되살리지 않고, 현재 미완료 plan(`12878C82`)과 log는 보존한다. 기타 의미 충돌은 임의 해결하지 말고 정확한 경로·원인을 보고한다. reset·강제 push·브랜치/worktree 생성·전환·삭제는 하지 않는다.


자체 검토 2회 완료: 최신 본문·12월 1일 댓글, 완료 phase 보존, develop과 제품/spec 동일성, 파일 수·심볼·선례, 배포 preflight 선행, mock/실제 성공 구분, 실패한 rebase와 다른 후속 경로, local/origin/Draft 종료 조건을 확인했다. 이번 변경은 문서뿐이므로 제품 테스트는 실행하지 않는다.


## 2026-12-06 /code 122 재개

- 시작 HEAD `d747fde`, staged/unstaged 잔여 없음. P1 완료 구현·증거를 보존하고 미완료 P2 preflight부터 수행했다. 제품 코드 변경 없는 검증 범위로 새로운 RED/GREEN 구현 사이클을 만들지 않았다.
- code·ponytail(full)·ui-design(match) 스킬을 읽었다. 하위 에이전트·simplify·브랜치 마무리 절차는 호출하지 않았다.
- 새 HTTP/asset/GitHub 증거를 `output/playwright/122/20261206-preflight/`에 저장했다. 운영 SHA 미확인·구버전 제출 호출·고지 미확인으로 preflight 중단 조건에 해당한다. P2 미완료 유지, 운영 브라우저/실제 API 장시간 요청 반복 없음.
- 운영 담당 후속 조건 및 현재 미완료 판정을 plan에 반영했다. 이전 실행 기록·artifact는 삭제하지 않았다.
- API 20 suites/217 tests, web 11 suites/51 tests, web/API/E2E typecheck, lint 5 tasks/build 3 tasks(캐시) 모두 exit 0. 원본 로그와 checks.json을 증거 경로에 보존한다.
- 대상 테스트 최초 호출은 존재하지 않는 `src/lib/api.test.ts` 경로로 실패(exit 1). 실제 `src/lib/__tests__/api.test.ts` 경로로 수정한 대상 2 suites/26 tests는 PASS(exit 0). 실패 로그를 별도 보존했다. `git diff --check` 통과.
