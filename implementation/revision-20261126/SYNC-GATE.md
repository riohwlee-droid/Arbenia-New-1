# 개정 조문 적용 순서

1. [현행 적용대장](ACTIVE-UNIT-GATE.csv)에서 사건의 원문 단위 ID를 조회한다. `DISABLED`인 단위는 적용하지 않는다. `REPLACED_UNIT_DISABLED`에 표시된 종전 조문은 폐기하고, 새 단위는 별도의 시행근거로 조회한다. 이동된 단위는 같은 ID로 현재 법령에서 찾는다. `REUSE_RELOCATED_RULE`은 이동 전후 본문이 일치하는 규칙을 현행 법령 위치에서 재사용한다.
2. [현행 항·호 대응표](CURRENT-CLAUSES.csv)에서 원문, 상위 항·호, 처리 규칙을 확인한다. `USE_CURRENT_RULE`인 단위는 연결된 개정 처리 정의를 적용한다. 그 밖의 단위는 [현행 법문과 사용자 확정 적용 기준](APPLICATION.md)을 가지고 원문에 직접 대조한다. 사건번호 규칙·국가안전 특례처럼 별도 법령에 의존하는 판단은 관련 근거와 함께 검토한다.
3. 예전 처리표·가정 사례에서 바뀐 항·호를 인용하거나 종전 요건·권한·기한을 사용한 행은 현행 판정의 근거에서 제외한다. 같은 행의 다른 요건도 독립적으로 원문을 확인한다. 현행 검증 사례는 [회귀 사례](VERIFICATION.csv)와 분야별 규칙표에서 조회한다.
4. [활성 SEM 원장](../semantic/issues/REGISTER.csv)과 [보충 원장](../semantic/issues/SUPPLEMENT.csv)을 조회한다. SEM-100과 R21-ISS-008은 판단 보류다. 이미 해결된 SEM 번호는 쟁점 이력으로만 사용한다.
5. 구조·재직·관할은 [기관등록부](../../registry/REGISTRY.md)에서 확인한다. 공간 접경은 [지도 인접 대장](../../spatial/ADJACENCY.csv), 도로·거리·이동 증빙은 별도 장부에서 각각 조회한다.

[이번 동기화 범위와 검증](SYSTEM-SYNC.md) · [현행 출처](../SOURCES.md)
