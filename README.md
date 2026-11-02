# Arbenia-New-1

아르베니아의 법령에 근거한 대화형 생활 시뮬레이션 구축 저장소. **정적 법정자료·설계·실제 국가상태를 구별한다.** GitHub Actions, Python/JavaScript 실행 코드, 외부 AI API 없이 Markdown·CSV·원본 텍스트로 구축한다.

## 먼저 읽기

- **[구현 로드맵](implementation/ROADMAP.md)**: 1~8번과 각 단계의 완료수준
- **[2번 국가기관·당·지방 등록부](registry/REGISTRY.md)** / [검증](registry/PHASE2-VALIDATION.md) / [미정](registry/OPEN-ITEMS.md)
- **[3번 영토·주소·청사·공관·직책기](spatial/README.md)** / [청사 층별 공간](spatial/BUILDINGS-AND-FLOORS.md) / [확정성과 미정](spatial/VERIFICATION.md)
- **[4번 규범·문서·회의·예산·구제 절차](procedures/README.md)** / [절차 23개 목록](procedures/CATALOG.csv) / [검증 명세 32개](procedures/ACCEPTANCE-TESTS.md)
- [전체 법령 구현 목록](implementation/INDEX.md) / [원문 대조](implementation/REVIEW.md) / [출처](implementation/SOURCES.md) / [원문 누락 정정](implementation/ERRATA.md) / [운영 기준](implementation/METHOD.md)

1단계는 PDF 5개 법령/규정 목록의 기초(옛 통계 185문서·6,807개 조문)를 작성했다. 2단계에 S02 부령 문서 1개 분리 누락을 발견해 [S02-X001](implementation/norms/S02-X001.md)을 보완했다. **옛 집계는 재계산 전 수치**다. 2단계는 실명 697개 1~3급 행정구역, 지역 기관, 중앙 직제, 사법기관, 사회조직 정적 대장을 구축했다.

3번에서는 기존 법정구역/청사에 3개 청사의 별표 층별 공간 및 주소·공관·직책기 규칙을 연결했다. 4번에서는 핵심 국가행정 절차를 상태·권한·증빙·반례 중심으로 정의했다. **실제 4급 구역, 건물별 완전주소, 재직자, 예산액, 모든 특별절차, 실제 사건 검증·플레이는 아직 미완료**. 문서가 있다고 실제 국가가 자동 실행되는 것은 아니다.
