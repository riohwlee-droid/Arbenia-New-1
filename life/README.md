# 5번 생활제도 수동 운영 구성

> **제공자료 추가 보완:** [원문 판정 보완](SOURCE-DECISIONS.md) · [입력과 내부 미완의 구분](../implementation/phase36/README.md).
> **추가 보완 완료:** [5·6번 구체 판정·장부 계약](../implementation/phase56/README.md), [44건 전후상태 검토](../verification/phase56/README.md), [확인/해결한 미정](../implementation/phase56/DEPENDENCY-RESOLUTIONS.csv).

법적 구조를 실제 사건과 장부로 연결하기 위한 분야별 절차를 정의했다. **각 절차의 원문 판정·서명·의결·대장 갱신은 대화 운영자가 직접 수행한다.** 자동 실행·자동 저장은 없다.

| 모듈 | 내용 | 처리 경로 수 |
|---|---|---:|
| [LI01](modules/LI01.md) | 주민·신분증명·거주등록 | 4 |
| [LI02](modules/LI02.md) | 노동배치·주거·배급·생활공급 | 4 |
| [LI03](modules/LI03.md) | 교육·학적·진학·졸업배치 | 4 |
| [LI04](modules/LI04.md) | 의료·보건·진료정보 | 3 |
| [LI05](modules/LI05.md) | 국내 통행·여행증·검문 | 3 |
| [LI06](modules/LI06.md) | 재산·계약·가족·상속 | 4 |
| [LI07](modules/LI07.md) | 생활반·사회조직·당원생활 | 4 |

[전수 원문 경로](../implementation/coverage/README.md) · [공통 장부](../state-templates/README.md) · [접수·판정서](../procedures/DECISION-SHEET.md) · [저장/복구](../procedures/TRANSACTIONS.md) · [인수 검토](../verification/PHASE3-6-REVIEW.md)

## 실행할 때

1. 행동을 소관 절차와 원문 단위에 연결한다.
2. 현재 인물·기관·직위·공간·자원·정보접근 상태를 읽는다.
3. 항·호·예외·위임·법정기한·서식·효력을 판정서에 기록한다.
4. 권한 있는 결정과 통지 이후에 해당 상태를 변경한다.
5. 다른 분야의 후속 사건을 만들어 인계하고, 전후값과 근거를 한 변경 묶음으로 저장한다.

**이 단계에서 생성하지 않은 것:** 실제 국민·재직자·초기 재고·예산·위원·가동시설·사건. 이는 7번의 시작 상태다. 실제 플레이와 장기 저장 재개 검증은 8번에서 한다. 원문 경로의 전수 등록은 모든 조문을 개별 해석/운영검증했다는 의미가 아니다.
