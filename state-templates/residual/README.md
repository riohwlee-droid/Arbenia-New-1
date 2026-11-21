# 잔여 원문 적용을 위한 빈 보조양식

[적용지침](../../implementation/semantic/atomic/RESIDUAL-APPLICATION-20261121.md) · [논리 장부 94개와 실제 파일의 대응](../../implementation/semantic/atomic/RESIDUAL-REGISTER-CONTRACTS-20261121.csv) · [기존 공통양식](../README.md)

모든 CSV는 헤더만 있다. 실제 인물·국가상태·발급·선거·근무를 생성한 것이 아니다. 문서 ID는 기존 `documents`, 사건은 `cases`, 임명은 `appointments`, 소속은 `memberships`, 송수신은 `reports`, 시각은 `deadlines`/`transactions`에 연결한다. 법정 서식과 필수 기재사항은 해당 원문이 우선한다.

| 빈 양식 | 연결할 기록 |
|---|---|
| [hearing_reports.csv](hearing_reports.csv) | 신분/겸임·청취·신고·사회조직 송수신·원기록 상충과 부속보완 |
| [hearing_certificates.csv](hearing_certificates.csv) | 당/비당원 증명유형·필수기재·발급과 교부·보안제한·발급대장 |
| [hearing_honors.csv](hearing_honors.csv) | 발언의 긍정취지/관련성·선전선동국 예우판단·중앙위 특례·가입우대 |
| [speech_records.csv](speech_records.csv) | 원기록/병행/수명/동석/전달/녹음서면화·제출·일일전달·배제사실 |
| [speech_symbols.csv](speech_symbols.csv) | 현장/관련·상시장소예외·승인문구·임시/정식·관리/교체 |
| [party_election_rounds.csv](party_election_rounds.csv) | 선출석수/후보/재적/출석/표수·회피/비밀투표·추천/선출/임명 |
| [special_duty.csv](special_duty.csv) | 후보→중앙심사→승인→등록→교육→배치→평정→종료/사후관리 |
| [office_flag_layouts.csv](office_flag_layouts.csv) | 실제직책/대리기사용허용·회기·겸직선택·순위/시점/보안·배치도/협의/회수 |
| [local_functional_guidance.csv](local_functional_guidance.csv) | 지도와 본급집행·분야별 보고/긴급직보·협의/동의·시정/결과 |

`*_doc`는 실제 문서의 ID이고 `*_basis`는 기산/효력/권한의 증빙이다. 기록배제 대상은 `content_doc`, 녹음/서면화/불명확부분 문서에 내용을 남기지 않는다. `exclusion_fact_only_doc`에는 허용된 청취사실 메타데이터만 담으며 배제된 원문·요지·재구성문을 포함하지 않는다. 비당원 적용관계 미해결은 SEM-004를 그대로 따른다.

예우판단과 임명·급부, 후보명부와 등록효력, 자료요구와 응답, 배치결정과 실제 인수, 게양예정과 실제 게양은 서로 다른 필드/문서로 남긴다. 미입력은 0·없음·허가로 간주하지 않는다. 이 양식에 필드가 없으면 공통 판정서에 원문 필수항목을 추가하여 연결한다.
