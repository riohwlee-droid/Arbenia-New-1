# 6번 전문영역 수동 운영 구성

> **제공자료 추가 보완:** [원문 판정 보완](SOURCE-DECISIONS.md) · [입력과 내부 미완의 구분](../implementation/phase36/README.md).
> **추가 보완 완료:** [5·6번 구체 판정·장부 계약](../implementation/phase56/README.md), [44건 전후상태 검토](../verification/phase56/README.md), [확인/해결한 미정](../implementation/phase56/DEPENDENCY-RESOLUTIONS.csv).

법적 구조를 실제 사건과 장부로 연결하기 위한 분야별 절차를 정의했다. **각 절차의 원문 판정·서명·의결·대장 갱신은 대화 운영자가 직접 수행한다.** 자동 실행·자동 저장은 없다.

| 모듈 | 내용 | 처리 경로 수 |
|---|---|---:|
| [EX01](modules/EX01.md) | 국가계획·재정·금융·통계·표준 | 3 |
| [EX02](modules/EX02.md) | 농업·협동농장·수매·분배 | 3 |
| [EX03](modules/EX03.md) | 국영기업·공업·금속·기계 | 3 |
| [EX04](modules/EX04.md) | 에너지·발전소·전력·열 공급 | 3 |
| [EX05](modules/EX05.md) | 항공·철도·도로·항만·수송 | 3 |
| [EX06](modules/EX06.md) | 국방·군 편제·군인사 | 3 |
| [EX07](modules/EX07.md) | 경찰·국가보안·경호·소방 | 4 |
| [EX08](modules/EX08.md) | 민형사 사법·검찰·형벌·교정 | 5 |
| [EX09](modules/EX09.md) | 대외관계·국외출행·여권·외국인·재외공민 | 4 |
| [EX10](modules/EX10.md) | 언론·방송·문화·예술·혁명사적 | 3 |
| [EX11](modules/EX11.md) | 공무원·고위공직·선거·상훈 | 4 |
| [EX12](modules/EX12.md) | 당 지도·당 문건·정치국·특별근무 | 4 |
| [EX13](modules/EX13.md) | 자원·통신·과학·환경·관광·체육 행정 | 3 |
| [EX14](modules/EX14.md) | 국가상징·기관기·휘장·직책기 | 2 |
| [EX15](modules/EX15.md) | 국가중점건설·준공·운영전환 | 3 |

[전수 원문 경로](../implementation/coverage/README.md) · [공통 장부](../state-templates/README.md) · [접수·판정서](../procedures/DECISION-SHEET.md) · [저장/복구](../procedures/TRANSACTIONS.md) · [인수 검토](../verification/PHASE3-6-REVIEW.md)

## 실행할 때

1. 행동을 소관 절차와 원문 단위에 연결한다.
2. 현재 인물·기관·직위·공간·자원·정보접근 상태를 읽는다.
3. 항·호·예외·위임·법정기한·서식·효력을 판정서에 기록한다.
4. 권한 있는 결정과 통지 이후에 해당 상태를 변경한다.
5. 다른 분야의 후속 사건을 만들어 인계하고, 전후값과 근거를 한 변경 묶음으로 저장한다.

**이 단계에서 생성하지 않은 것:** 실제 국민·재직자·초기 재고·예산·위원·가동시설·사건. 이는 7번의 시작 상태다. 실제 플레이와 장기 저장 재개 검증은 8번에서 한다. 원문 경로의 전수 등록은 모든 조문을 개별 해석/운영검증했다는 의미가 아니다.
