# SP 영토·주소·청사·공관

**완료수준: 수동 절차 정의·장부 연결. 실제 국가 운영검증은 7·8번 자료로 별도 수행한다.**

[공통 판정서](../../procedures/DECISION-SHEET.md) · [저장·복구](../../procedures/TRANSACTIONS.md) · [전체 원문 경로](../../implementation/coverage/README.md)

## 적용 원문과 연결 대장

원문: [S01-N018](../../implementation/norms/S01-N018.md) · [S01-N067](../../implementation/norms/S01-N067.md) · [S01-N068](../../implementation/norms/S01-N068.md) · [S01-N070](../../implementation/norms/S01-N070.md) · [S01-N090](../../implementation/norms/S01-N090.md) · [S01-N091](../../implementation/norms/S01-N091.md) · [S04-N001](../../implementation/norms/S04-N001.md) · [S04-N002](../../implementation/norms/S04-N002.md) · [S04-N003](../../implementation/norms/S04-N003.md) · [S04-N004](../../implementation/norms/S04-N004.md) · [S04-N013](../../implementation/norms/S04-N013.md)

대장: [territory_details](../../state-templates/territory_details.csv) · [parcels](../../state-templates/parcels.csv) · [buildings](../../state-templates/buildings.csv) · [rooms](../../state-templates/rooms.csv) · [occupancy](../../state-templates/occupancy.csv) · [지도상 인접 대장](../ADJACENCY.csv) · [실제 상태 인접 기록 양식](../../state-templates/adjacency.csv)

## 처리 경로

### SP-01 공간 등록·주소 확정

조건·예외·관할: 기존 공간 규칙과 추가 대장의 상태를 적용한다. 법정 소재·4급 설치·토지번호·건물·층·실·점유를 분리하고 각 단계의 증빙을 확인한다.

진행: 소재구역 확인→4급/필지 근거→건물/방 등록→점유/출입 결정→주소 출력.

기록·실패 통제: 미정 주소는 부분 소재지만 표시한다. 빈칸을 가상의 4급 명칭·지번으로 채우지 않는다.

근거: S01-N018·067; S04-N001~004.

### SP-02 시설 변경·공관·직책기 연결

조건·예외·관할: 배치 별표·공동사용·공관 적격·방의 실제 사용자·보안범위·기 사용을 대조한다.

진행: 변경요구→상위규범/시설관리권→결정→전후 공간 이력→공관/기/출입 연계.

기록·실패 통제: 방 이름과 법정 조직명이 충돌하면 기관을 신설하거나 별표를 몰래 바꾸지 않는다.

근거: S01-N070; S04-N001~007.

## 접수부터 종결까지의 공통 처리

각 경로는 관련 원문 **본문·항·호·단서·별표·부칙**을 함께 열어 판정서에 옮긴 뒤 수행한다. 접수된 사실만으로 승인·효력을 만들지 않는다. 법정 권한, 현재 재직/대리, 적용시점, 증빙, 기한, 재량 사유, 결과문서, 개별 통지, 집행, 이의/사후통제의 해당 여부를 모두 적는다. 없는 항목은 이유를 붙여 해당없음, 미확인 사항은 자료확인대기다.

정상 경로·명시적 예외·권한 부재·증빙 누락·기한 경과를 확인하고 각 분기에서 전후 대장·후속 사건·정보를 알게 되는 주체를 적는다. 분야별 법정 기한을 찾지 못했다면 임의 법정 기한을 생성하지 않는다.

## 경계와 미정값

실제 4급 설치·경계·필지·건축과 실주소는 법령의 정적 규칙만으로 확정할 수 없다. SP 슬롯은 실제 시설 설치 사실이 아니다.

이 모듈은 법령을 개정하지 않는다. 현행성·충돌·하위규범 공백은 [공백대장](../../implementation/OPEN-DEPENDENCIES.csv)에서 확인하고, 판정에 결정적인 공백은 별도 보완/해석 사건으로 분리한다.

## 조문별 추가 처리규칙

[S01-N067](../../implementation/semantic/rules/S01-N067.csv) · [S01-N090](../../implementation/semantic/rules/S01-N090.csv) · [S01-N091](../../implementation/semantic/rules/S01-N091.csv).

이번 표는 각 원문 단위의 주체·입력/요건·처리·상태효과·예외·기한·장부를 구체화한다. 기존 규칙과 함께 적용하며, 원문이 최종 기준이다. [전체 현황/미작성 범위](../../implementation/semantic/README.md)와 [사건 적용순서](../../implementation/semantic/OPERATING-RULES.md)를 먼저 확인한다. 빈 실제값과 아직 작성되지 않은 법적 규칙을 구별한다.
