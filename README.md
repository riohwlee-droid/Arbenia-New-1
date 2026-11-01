# Arbenia-New-1

아르베니아의 법령에 근거한 대화형 생활 시뮬레이션 구축 저장소.

## 먼저 읽기

- **[2단계 국가·당·지역 기관 통합등록부](registry/REGISTRY.md)**
- **[2단계 검증 결과](registry/PHASE2-VALIDATION.md)**
- [2단계 미정·누락 추적](registry/OPEN-ITEMS.md)
- [전체 법령 구현 목록](implementation/INDEX.md)
- [집계·검증·현재 한계](implementation/COVERAGE.md)
- [출처와 버전](implementation/SOURCES.md)
- [작성·운영 기준](implementation/METHOD.md)
- [원문 대조 작업](implementation/REVIEW.md)
- [구현 작업 순서](implementation/ROADMAP.md)

1단계에서 첨부 PDF 5개를 대상으로 185개 문서·편, 본문·부칙 6,807개 조문 표제를 집계했으나, **2단계에서 S02 부령 1건의 문서 분리 누락을 발견하여 보완**했다([정정 기록](implementation/ERRATA.md)). 기존 수치는 정정 전 집계다. **이는 구현 대상 목록이며 국가 구현 완료가 아니다.** 2단계에서는 전국 1~3급 행정구역·지방 인민기관·중앙 직제·군·당·법원·사회조직을 정적 법정대장으로 연결했다. 다만 설치 후보, 기본편제와 실제 현행 조직을 구별하며, 모든 규범·조문 및 실제 운영까지 완료된 것은 아니다. 기존 문서에는 조문별 작업·상태·출처·추출 원문이 있다. 법적 요건과 예외의 항·호별 해석은 다음 단계다.

GitHub Actions 및 Python/JavaScript 실행 파일 없이 문서와 대장으로 관리한다. 자동 실행이나 백그라운드 운영을 전제로 하지 않는다.
