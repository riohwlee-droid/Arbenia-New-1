# Arbenia-New-1

> **후속 반영:** 가족법63·의료법51·당원규약34, 합계148개 U의 처리규칙과24개 고정입력 사례를 추가했다. 누적16문서448개 U 규칙과 기존45개 검토를 구별하며, 추가작성 필요6,571개 U 및 혼재경계 일부는 내부미완이다. [추가내용](implementation/semantic/CONTINUATION.md).


> **이번 조문별 보완:** [13개 문서·300개 U 처리규칙](implementation/semantic/README.md), [44개 문서상 경계사례](verification/semantic/README.md)를 작성했다. **전수완료는 아니다.** 기존 개별검토45개와 구별해 추적하며, 추가 개별규칙이 필요한6,571개 U 및 혼재경계 일부는 내부미완으로 유지한다.

> **3~6번 추가 보완:** [59개 상세판정과 입력/내부미완 분리](implementation/phase36/README.md). 실제 시작값의 빈칸은 추후 입력이며, 전수 의미분해 미완과는 구별한다. 전체완료로 일괄 승격하지 않았다.
> **5·6번 후속 보완:** [22모듈·76경로의 구체 판정표122개](implementation/phase56/README.md) · [44건 고정입력 전후상태](verification/phase56/README.md). 기존61개 양식에12개를 추가하여 상태양식은 현재73개다.

아르베니아 법령에 근거한 대화형 생활 시뮬레이션 구축 저장소. **법령·정적 설계·실제 국가상태를 구별한다.** GitHub Actions·Python/JavaScript 실행 코드·외부 AI API 없이 Markdown·CSV·원본 텍스트로 운영한다.

## 이어서 읽기

- **[현재 로드맵](implementation/ROADMAP.md)** — 3·4번 보완 및 5·6번 작성 수준, 남은 과제
- **[3번 공간 보완](spatial/COMPLETION-RULES.md)** — 4급·장소 조사요구, 상세 배치증거와 실제주소 확정 규칙
- **[4번 절차 보완](procedures/SUPPLEMENT.md)** — 전결표·22개 서식·특별절차 연결·저장/복구
- **[5번 생활](life/README.md)** — 주민·배치·주거·배급·교육·의료·통행·가족·재산·사회조직
- **[6번 전문영역](specialist/README.md)** — 산업·농업·수송·군·보안·사법·대외·출입국·언론·당 운영 등
- [공통 상태장부 양식](state-templates/README.md) / [개별 판정서](procedures/DECISION-SHEET.md) / [사건·시간·저장](procedures/TRANSACTIONS.md)
- [원문 전수 연결](implementation/coverage/README.md) / [인수 검토](verification/PHASE3-6-REVIEW.md) / [남은 의존사항](implementation/OPEN-DEPENDENCIES.csv)

## 기존 구축자료

[전체 법령 목록](implementation/INDEX.md) · [출처](implementation/SOURCES.md) · [작성 기준](implementation/METHOD.md) · [원문 검토](implementation/REVIEW.md) · [정정이력](implementation/ERRATA.md) · [2번 기관등록](registry/REGISTRY.md) · [기관 미정](registry/OPEN-ITEMS.md) · [기존 공간](spatial/README.md) · [기존 절차23개](procedures/CATALOG.csv)

## 현재 상태

기존 구성에는 생활7·전문15개와 공간/국가일반을 합쳐 **24개 모듈·81개 수동 처리경로**, 원문186개 파일의 **7,065개 연결행**, 서식22개가 있고, 장부양식은 후속12개를 합쳐 현재73개다. 연결행은 중복을 제거한 법령·조문·요건 수가 아니다. 원문의 항·호별 개별 해석과 실제 사건 운영검증을 이 수치로 대신하지 않는다.

**7번 국가 초기상태와 8번 실제 운영검증·플레이는 아직 시작하지 않았다.** 실제 4급·완전주소·재직자·예산·실재고·진행사건을 임의 확정하지 않았다. 정적 파일은 대화 운영자가 읽고 판정·수정·저장해야 바뀐다. 법령집만 읽은 AI가 자동으로 전국을 실행하는 구조는 아니다.

최종 작업 기록: [3~6번 보완 기록](implementation/PHASE3-6-CHANGELOG.md).


[전수 항·호 문자분해](implementation/clauses/README.md) · [사건번호 규칙 개별검토](implementation/semantic/README.md)
