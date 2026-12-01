# GV 국가조직·회의·규범·문서·일반절차

**완료수준: 수동 절차 정의·장부 연결. 실제 국가 운영검증은 7·8번 자료로 별도 수행한다.**

[공통 판정서](../../procedures/DECISION-SHEET.md) · [저장·복구](../../procedures/TRANSACTIONS.md) · [전체 원문 경로](../../implementation/coverage/README.md)

## 적용 원문과 연결 대장

원문: [S01-N001](../../implementation/norms/S01-N001.md) · [S01-N002](../../implementation/norms/S01-N002.md) · [S01-N003](../../implementation/norms/S01-N003.md) · [S01-N004](../../implementation/norms/S01-N004.md) · [S01-N005](../../implementation/norms/S01-N005.md) · [S01-N006](../../implementation/norms/S01-N006.md) · [S01-N007](../../implementation/norms/S01-N007.md) · [S01-N008](../../implementation/norms/S01-N008.md) · [S01-N009](../../implementation/norms/S01-N009.md) · [S01-N012](../../implementation/norms/S01-N012.md) · [S01-N013](../../implementation/norms/S01-N013.md) · [S01-N014](../../implementation/norms/S01-N014.md) · [S01-N015](../../implementation/norms/S01-N015.md) · [S01-N016](../../implementation/norms/S01-N016.md) · [S01-N017](../../implementation/norms/S01-N017.md) · [S01-N019](../../implementation/norms/S01-N019.md) · [S01-N040](../../implementation/norms/S01-N040.md) · [S01-N055](../../implementation/norms/S01-N055.md) · [S01-N069](../../implementation/norms/S01-N069.md) · [S02-N016](../../implementation/norms/S02-N016.md) · [S02-N019](../../implementation/norms/S02-N019.md) · [S02-N020](../../implementation/norms/S02-N020.md) · [S02-N036](../../implementation/norms/S02-N036.md) · [S02-N041](../../implementation/norms/S02-N041.md) · [S02-N042](../../implementation/norms/S02-N042.md) · [S02-N043](../../implementation/norms/S02-N043.md) · [S02-N044](../../implementation/norms/S02-N044.md) · [S02-N045](../../implementation/norms/S02-N045.md) · [S02-N046](../../implementation/norms/S02-N046.md) · [S02-N047](../../implementation/norms/S02-N047.md) · [S02-N050](../../implementation/norms/S02-N050.md) · [S02-N051](../../implementation/norms/S02-N051.md) · [S02-N052](../../implementation/norms/S02-N052.md) · [S02-X001](../../implementation/norms/S02-X001.md)

대장: [cases](../../state-templates/cases.csv) · [documents](../../state-templates/documents.csv) · [delegations](../../state-templates/delegations.csv) · [deadlines](../../state-templates/deadlines.csv) · [meetings](../../state-templates/meetings.csv) · [transactions](../../state-templates/transactions.csv)

## 처리 경로

### GV-01 기존 P-01~23 호출

조건·예외·관할: CATALOG.csv의 사건유형을 선택하고 본문·별표·서식·유보사항을 함께 조회한다. 조문 범위만 읽고 전결권을 추정하지 않는다.

진행: 원문확인→권한→접수/심사→회의/결재→정본→공포/통지→효력/집행→점검/구제.

기록·실패 통제: 특별절차가 있으면 분야 모듈을 우선 조회하고 일반 행정절차로 강제 대체하지 않는다.

근거: procedures/CATALOG.csv; S01-N008·040·055.

### GV-02 전결·대결·후열·회의 검증

조건·예외·관할: 사무 구분·기관별 전결표·유보·상향·대결/후열·의결정족수·서명을 대조한다.

진행: 안건/문서→사무분류→유보/전결표→실제 재직/대결근거→결재/회의→후열/등록.

기록·실패 통제: 권한 문서 미확인은 권한 없음 판정과 구분해 자료확인 대기로 둔다.

근거: S02-N050~052; S01-N003·005·013·016·019.

### GV-03 규범 서식·변경·공포

조건·예외·관할: forms/INDEX.md의 종류별 제정·개정·폐지 서식을 고르고 대비표·개정문·서명·시행문구를 원문에 맞춰 작성한다.

진행: 서식선택→필드기입→내용/권한심사→의결/발령→정본→관보/시행→판본대응.

기록·실패 통제: 서식의 예시 조문을 현행법으로 적용하지 않는다. 날짜·호수·서명자를 임의 확정하지 않는다.

근거: S02-N041~047; S01-N040·055·069.

## 접수부터 종결까지의 공통 처리

각 경로는 관련 원문 **본문·항·호·단서·별표·부칙**을 함께 열어 판정서에 옮긴 뒤 수행한다. 접수된 사실만으로 승인·효력을 만들지 않는다. 법정 권한, 현재 재직/대리, 적용시점, 증빙, 기한, 재량 사유, 결과문서, 개별 통지, 집행, 이의/사후통제의 해당 여부를 모두 적는다. 없는 항목은 이유를 붙여 해당없음, 미확인 사항은 자료확인대기다.

정상 경로·명시적 예외·권한 부재·증빙 누락·기한 경과를 확인하고 각 분기에서 전후 대장·후속 사건·정보를 알게 되는 주체를 적는다. 분야별 법정 기한을 찾지 못했다면 임의 법정 기한을 생성하지 않는다.

## 경계와 미정값

모든 조문의 개별 법적 해석 완료를 주장하지 않는다. 전수 경로표는 원문을 찾아 실행판정을 남기기 위한 장치다.

이 모듈은 법령을 개정하지 않는다. 현행성·충돌·하위규범 공백은 [공백대장](../../implementation/OPEN-DEPENDENCIES.csv)에서 확인하고, 판정에 결정적인 공백은 별도 보완/해석 사건으로 분리한다.

## 조문별 추가 처리규칙

[S01-N008](../../implementation/semantic/rules/S01-N008.csv) · [S01-N039](../../implementation/semantic/rules/S01-N039.csv) · [S01-N040](../../implementation/semantic/rules/S01-N040.csv) · [S01-N055](../../implementation/semantic/rules/S01-N055.csv) · [S01-N091](../../implementation/semantic/rules/S01-N091.csv).

이번 표는 각 원문 단위의 주체·입력/요건·처리·상태효과·예외·기한·장부를 구체화한다. 기존 규칙과 함께 적용하며, 원문이 최종 기준이다. [전체 현황/미작성 범위](../../implementation/semantic/README.md)와 [사건 적용순서](../../implementation/semantic/OPERATING-RULES.md)를 먼저 확인한다. 빈 실제값과 아직 작성되지 않은 법적 규칙을 구별한다.

## 2026-11-03 후속 규칙 연결

[S01-N001 조문별 규칙](../../implementation/semantic/rules/S01-N001.csv) · [적용/쟁점/검토사례](../../implementation/semantic/CIVIL-CONSTITUTION.md).

기존경로와 원문 전체를 함께 적용한다. 작성상태를 전수교차해석/실제국가 검증완료로 해석하지 않으며, 쟁점과 실제값의 공란을 분리한다.

## 국가사무위원회·내각·인사 조문별 규칙

[위원회법33](../../implementation/semantic/rules/S01-N002.csv) · [운영35](../../implementation/semantic/rules/S01-N003.csv) · [비서지원실34](../../implementation/semantic/rules/S01-N004.csv) · [각료평의회43](../../implementation/semantic/rules/S01-N005.csv) · [통계총국지위5](../../implementation/semantic/rules/S01-N007.csv) · [고위공직임면26](../../implementation/semantic/rules/S01-N011.csv).

의결·공포·시행·통지를 분리하고, 회피정족수·긴급지시 사후보고/추인·비서 원문/병행기록·권한별 인사경로를 원문과 함께 적용한다. 내부규칙 발의문언 SEM-008은 해당요건만 보류한다. [176개 추가범위·미완](../../implementation/semantic/CENTRAL-GOVERNMENT.md) · [32개 사례](../../verification/semantic/CENTRAL-GOVERNMENT-CASES.csv).

## 중앙행정·직제·전결 조문별 규칙

[중앙행정기관조직법58](../../implementation/semantic/rules/S01-N006.csv) · [내부조직직제법38](../../implementation/semantic/rules/S01-N009.csv) · [사무국전결규칙33](../../implementation/semantic/rules/S02-N050.csv) · [전결별표36업무경로](../../implementation/semantic/rules/S02-N050-ROUTING.csv).

먼저 기관소속·설치규범·실제재직을 확인하고, 본문상 고유결재/의결·전결금지·상향요건을 적용한 뒤 표의 담당/전결/후열을 조회한다. 대결은 부재긴급·지정승인·금지요건을 별도로 확인한다. [129개 작성범위와 한계](../../implementation/semantic/ADMINISTRATION-DELEGATION.md) · [32개 사례](../../verification/semantic/ADMINISTRATION-DELEGATION-CASES.csv).

## 내각·중앙기관 전결 및 기관간 분쟁조정

[내각전결38개 규칙](../../implementation/semantic/rules/S02-N051.csv) · [중앙전결/독립분쟁령71개](../../implementation/semantic/rules/S02-N052.csv) · [내각전결44행](../../implementation/semantic/rules/S02-N051-ROUTING.csv) · [중앙전결54행](../../implementation/semantic/rules/S02-N052-ROUTING.csv) · [분쟁단계12행](../../implementation/semantic/rules/S02-N052-DISPUTE-STAGES.csv) · [핵심기관7행](../../implementation/semantic/rules/S02-N052-COORDINATORS.csv).

일반전결→상향/금지→법정최종권한을 대조하고, 분쟁은 기관자체/핵심1차/내각최종과 위원회 의결·위원장필요인정의 직접조정을 구분한다. S02-N052-U037 이후는 독립위원장령이며 중앙기관전결규정 부칙으로 인용하지 않는다. [범위·한계](../../implementation/semantic/CABINET-DISPUTES.md) · [40개 사례](../../verification/semantic/CABINET-DISPUTES-CASES.csv).

## 최고인민의회·위원회·상임위원회

[의회법53](../../implementation/semantic/rules/S01-N012.csv) · [의사규칙85](../../implementation/semantic/rules/S01-N013.csv) · [위원회구성31](../../implementation/semantic/rules/S01-N014.csv) · [사무처33](../../implementation/semantic/rules/S01-N015.csv) · [상임위29](../../implementation/semantic/rules/S01-N016.csv) · [상임사무국21](../../implementation/semantic/rules/S01-N017.csv) · [소관17분기](../../implementation/semantic/rules/COMMITTEE-JURISDICTION.csv).

의안접수→회부→전문/법제심사→본회의→정본→상임공포→게재·시행을 연결한다. 본회의동수재투표와상임위장결정, 위원별정원/임기/겸임/최초회의, 휴회규칙개정미추인장래실효를 별도적용한다. SEM-009/010은 결론의존부분만 확인대기다. [범위와미완](../../implementation/semantic/ASSEMBLY.md) · [48개사례](../../verification/semantic/ASSEMBLY-CASES.csv).

## 법률 거부 및 대의원 제명·해임

헌법 제42조제2항의 법률 거부와 최고인민의회법 제49조부터 제49조의4까지의 [현행 처리 기준](../../implementation/revision-20261201/APPLICATION.md)을 먼저 조회한다. 회기 상태, 건의·송달·소집의 각 시점, 정족수, 실제 직위 변경을 기록한다.
