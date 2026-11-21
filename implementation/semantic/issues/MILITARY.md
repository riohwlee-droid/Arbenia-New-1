# 군·경호 — 13개 쟁점

[전체 119개](README.md) · [상태 뜻과 적용법](APPLYING-ISSUES.md) · [원장 CSV](REGISTER.csv)

기준은 2026-11-21의 저장소 추출 원문이다. 아래의 정리는 법령 개정·공식 해석 발령이 아니다. 관련 효과 외의 완결된 절차는 각 원문 요건에 따라 진행한다.

| 번호 | 쟁점 | 분류 |
|---|---|---|
| [SEM-011](#sem-011) | 해군 함대 관할구역 결정권자의 군종 불일치 | T · 정본·자구 확인 |
| [SEM-012](#sem-012) | 해군상급중위와 해군상급대위 계급 명칭 충돌 | T · 정본·자구 확인 |
| [SEM-013](#sem-013) | 공군 편제 계통상 공군여단과 공군연대 사이의 명칭 차이 | T · 정본·자구 확인 |
| [SEM-014](#sem-014) | 중대장 부재 시 대행자 주체의 직명 불일치 | T · 정본·자구 확인 |
| [SEM-015](#sem-015) | 독립연대 직책의 법적 설치범위 불명확 | L · 적용관계·추가규범 확인 |
| [SEM-039](#sem-039) | 한 원문 U에 법률 부칙과 별도의 국가사무위원장령 제16032호 표제 혼재 | R · 후속 구현 반영·잔여 확인 |
| [SEM-040](#sem-040) | 경호편제에 제49경호중대·부대명칭 혼입 | T · 정본·자구 확인 |
| [SEM-042](#sem-042) | 경호사령부 군인 전속의 인민군 지휘체계와 예외범위 | K · 자료로 구분 가능 |
| [SEM-113](#sem-113) | 함대 관할결정권자 및 공군 여단/연대 편제문언 불일치 | D · 중복 통합 |
| [SEM-114](#sem-114) | 독립연대·중대 부지휘관·해군상급대위 명칭 혼입 | D · 중복 통합 |
| [SEM-115](#sem-115) | 하위병 선발특례의 대상소대 인용 및 관사관리부대 명칭 불일치 | T · 정본·자구 확인 |
| [SEM-116](#sem-116) | 경호 준사관 소관 누락과 20년 자동퇴직의 승인절차 준용 | L · 적용관계·추가규범 확인 |
| [SEM-118](#sem-118) | 퇴직 경호구성원의 당원 유지와 당원취득은 구별 | K · 자료로 구분 가능 |

## SEM-011

**해군 함대 관할구역 결정권자의 군종 불일치**

- 분류: **T · 정본·자구 확인**.
- 확인한 근거: 부대설치법 제37조제3항은 해군 함대의 명칭을 최고사령관, 예속배속을 최고사령관/총참모장, 관할구역을 육군사령관이 정한다고 적음. 해군사령부 지휘 규정은 별도 존재.
- 현재 적용 기준: 함대 명칭·예속배속·관할구역의 결정권자를 각 필드로 유지한다.
- 후속 확인·처리: 함대 관할의 육군사령관 표기가 의도된 권한인지 정본·해석으로 확인한다.
- 영향 범위: 해군 함대 관할구역 결정.
- 연결 쟁점: [SEM-113](MILITARY.md#sem-113) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N027-U038](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u038) · [S01-N027-U037](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u037)

<details>
<summary>기존 대장의 처리기준 보존</summary>

원문 육군사령관 표시 유지; 군종 불일치가 단순 오기인지 특별 관할인지 원문/제정권자 해석 전 확정 보류; 임의 해군사령관으로 수정 금지

</details>

## SEM-012

**해군상급중위와 해군상급대위 계급 명칭 충돌**

- 분류: **T · 정본·자구 확인**.
- 확인한 근거: 계급법 제4조제1항은 해군상급중위(Senior Lieutenant); 부대설치법 제52조의 2급정 정장 및 1급정 부정장 등은 해군상급대위(Senior Lieutenant)라고 표기.
- 현재 적용 기준: 해군상급중위와 해군상급대위의 원문명·영문명을 각각 보존한다.
- 후속 확인·처리: 계급법과 정장 보직조항 사이의 공식 명칭 대응을 확인한다.
- 영향 범위: 정장·부정장 보임 적격성과 계급 대응.
- 연결 쟁점: [SEM-114](MILITARY.md#sem-114) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N026-U005](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N026.md#s01-n026-u005) · [S01-N027-U053](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u053)

<details>
<summary>기존 대장의 처리기준 보존</summary>

두 명칭을 자동 동일 계급으로 등록하지 않음; 영문 표기도 함께 보존하고 정장 임명 적격판정의 해당 효과만 권한있는 정정/해석까지 보류

</details>

## SEM-013

**공군 편제 계통상 공군여단과 공군연대 사이의 명칭 차이**

- 분류: **T · 정본·자구 확인**.
- 확인한 근거: 부대설치법 제54조제1항은 공군사령부-공군군-공군사단-공군여단-비행대대-편대를 규정하나 제64조는 공군연대를 공군사단 예하에 설치하고 제68조는 비행대대를 공군연대 예하로 둠.
- 현재 적용 기준: 공군여단과 공군연대를 자동 합병하지 않고 충돌하는 부모관계를 표시한다.
- 후속 확인·처리: 제54조 계층과 제60·64·68조의 항공연대·공군연대 관계를 확인한다.
- 영향 범위: 공군 부대의 예속계통 확정.
- 연결 쟁점: [SEM-113](MILITARY.md#sem-113) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N027-U055](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u055) · [S01-N027-U065](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u065) · [S01-N027-U069](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u069)

<details>
<summary>기존 대장의 처리기준 보존</summary>

원문 두 명칭을 보존; 공군여단과 공군연대가 동일 단위/병렬 단위인지 근거 없이 확정 금지; 구체 부모관계의 충돌 부분은 보류

</details>

## SEM-014

**중대장 부재 시 대행자 주체의 직명 불일치**

- 분류: **T · 정본·자구 확인**.
- 확인한 근거: 부대설치법 제28조제1항은 중대장·부중대장을 두나 제2호에는 '부대대장'이 중대장을 보좌·대행한다고 표기.
- 현재 적용 기준: 중대의 부중대장 설치와 부대대장 대행 문언을 분리한다.
- 후속 확인·처리: 중대장 유고 시 대행자가 누구인지 정정 또는 공식 해석으로 확인한다.
- 영향 범위: 중대장 직무대행 지정.
- 연결 쟁점: [SEM-114](MILITARY.md#sem-114) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N027-U029](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u029)

<details>
<summary>기존 대장의 처리기준 보존</summary>

부중대장으로 조용히 원문 정정하거나 실제 부대대장을 일률 지정하지 않음; 중대장 유고 사건의 대행권 근거 부분만 보류

</details>

## SEM-015

**독립연대 직책의 법적 설치범위 불명확**

- 분류: **L · 적용관계·추가규범 확인**.
- 확인한 근거: 부대설치법 제20조제2항은 독립여단 여단장·부여단장과 독립연대 연대장·부연대장을 언급하지만 제15·16조의 연대 설치는 사단급 예하 연대를 규정.
- 현재 적용 기준: 독립연대 직책의 언급을 실제 독립연대 설치명령으로 취급하지 않는다.
- 후속 확인·처리: 독립연대 설치근거·예속과 독립여단 조문 속 연대직책의 관계를 확인한다.
- 영향 범위: 독립연대 생성·지휘계통·보직 임명.
- 연결 쟁점: [SEM-114](MILITARY.md#sem-114) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N027-U021](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u021) · [S01-N027-U016](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u016) · [S01-N027-U017](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u017)

<details>
<summary>기존 대장의 처리기준 보존</summary>

제20조의 직책 명칭과 계급문언은 보존; 별도 독립연대 실제 설치·예속관계는 법적 근거/특례 확인 전 생성 금지

</details>

## SEM-039

**한 원문 U에 법률 부칙과 별도의 국가사무위원장령 제16032호 표제 혼재**

- 분류: **R · 후속 구현 반영·잔여 확인**.
- 확인한 근거: S01-N056-U016은 국가경호사령부법 부칙 제1조의 시행일 바로 뒤에 독립 규범 '국가경호사령부 기본 구성에 관한 국가사무위원장령 제16032호' 표제가 이어지며 U017부터 위원장령 본문.
- 현재 적용 기준: BND-01에 따라 경호사령부법과 제16032호 위원장령을 분리해 연결했다.
- 후속 확인·처리: 혼재 U016의 법률 부칙·후속 표제 경계와 각 규범의 발령·시행정보는 정본으로 마감한다.
- 영향 범위: 두 규범의 잘못된 합산·인용을 방지.
- 연결 쟁점: [SEM-040](MILITARY.md#sem-040) · [SEM-115](MILITARY.md#sem-115) · [SEM-116](MILITARY.md#sem-116) (연관 표시이며 D 외에는 중복 판정이 아님).
- 후속 산출물: [BND-01 원문경계](../../coverage/DOCUMENT-BOUNDARIES.csv).

원문: [S01-N056-U016](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u016) · [S01-N056-U017](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u017)

<details>
<summary>기존 대장의 처리기준 보존</summary>

원문 U ID는 유지하되 정식 규범·공포일·법령위계를 두 건으로 모델링; 경계 재분절과 이미지대조 완료 전 하나의 법령으로 동일시하지 않음

</details>

## SEM-040

**경호편제에 제49경호중대·부대명칭 혼입**

- 분류: **T · 정본·자구 확인**.
- 확인한 근거: 제16032호 제14조에는 제11경호대대의 제39~40경호중대가 지정되지만 제15조는 '제49경호중대'를 열거; 제9조는 제2경비여단 체계에서 '경호경비여단'이라 표기; 제14조에는 중대명칭/대대명칭 일부 불일치.
- 현재 적용 기준: 제39~40중대 편제와 제49중대 언급을 별도 증거로 유지한다.
- 후속 확인·처리: 제49중대·경호경비여단·중대/대대 명칭을 전체 편제 및 정본과 대조한다.
- 영향 범위: 부대 생성·예속·정원 합산.
- 연결 쟁점: [SEM-115](MILITARY.md#sem-115) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N056-U030](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u030) · [S01-N056-U031](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u031) · [S01-N056-U025](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u025)

<details>
<summary>기존 대장의 처리기준 보존</summary>

부대번호 49를 자동 신설하지 않고 40과의 문언충돌 및 전체 편제·소대정원 교차검증; 정확한 지휘·정원 계산 전 판정보류

</details>

## SEM-042

**경호사령부 군인 전속의 인민군 지휘체계와 예외범위**

- 분류: **K · 자료로 구분 가능**.
- 확인한 근거: 경호사령부법 제10조는 군 장병을 영구파견 방식으로 전속, 제11조는 위원장 지시 없으면 인민군 지휘/복귀 불가; 인민군 기본·조직법의 최고사령관·총참모부 지휘체계와 특수지휘 예외 관계.
- 현재 적용 기준: 경호 전속자의 군 계급과 실제 지휘복종·복귀 권한을 구별한다.
- 후속 확인·처리: 위원장 지시 없는 인민군 지휘·복귀를 허용하지 않는다. 실제 전속·명령·인사기록은 별도 입력한다.
- 영향 범위: 군인 신분만으로 일반 지휘계통에 재편입하는 오류 방지.
- 연결 쟁점: [SEM-116](MILITARY.md#sem-116) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N056-U011](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u011) · [S01-N056-U012](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u012) · [S01-N025-U013](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N025.md#s01-n025-u013)

<details>
<summary>기존 대장의 처리기준 보존</summary>

군 계급보유를 인민군 일반지휘 복종과 같게 처리하지 않음; 경호부 지휘와 위원장 특수명령·인사승급/복귀 경계를 별도 검증

</details>

## SEM-113

**함대 관할결정권자 및 공군 여단/연대 편제문언 불일치**

- 분류: **D · 중복 통합**.
- 확인한 근거: 함대 제37조는 관할권자를 육군사령관으로 명시. 공군 제54조 계층은 공군여단이나 제60/64조는 항공연대·공군연대 설치를 규정.
- 현재 적용 기준: 함대 권한과 공군 계통 문제는 SEM-011·013으로 통합 추적한다.
- 후속 확인·처리: 추가 언급인 항공연대·공군연대 및 U061 근거는 보존하고 두 대표 항목에서 함께 확인한다.
- 영향 범위: 중복 의제의 별도 해결·완료 이중계상 방지.
- 연결 쟁점: [SEM-011](MILITARY.md#sem-011) · [SEM-013](MILITARY.md#sem-013) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N027-U038](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u038) · [S01-N027-U055](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u055) · [S01-N027-U061](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u061) · [S01-N027-U065](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u065)

<details>
<summary>기존 대장의 처리기준 보존</summary>

원문 보존. 함대 관할·공군 상위편제에 의존하는 효과만 권한있는 해석/현행규범 확인대기. 실제부대수 입력과 별개 내부해석 작업

</details>

## SEM-114

**독립연대·중대 부지휘관·해군상급대위 명칭 혼입**

- 분류: **D · 중복 통합**.
- 확인한 근거: 독립여단 조항에 독립연대/연대사령부, 중대 조항에 부대대장, 정장계급에 해군상급대위(Senior Lieutenant) 표기.
- 현재 적용 기준: 계급·중대 대행·독립연대 문제는 SEM-012·014·015로 통합 추적한다.
- 후속 확인·처리: 독립연대 사령부 언급 U023까지 남기고 각 대표 항목의 정본·설치근거 확인에 포함한다.
- 영향 범위: 복합 중복항목의 증거 유실·이중계상 방지.
- 연결 쟁점: [SEM-012](MILITARY.md#sem-012) · [SEM-014](MILITARY.md#sem-014) · [SEM-015](MILITARY.md#sem-015) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N027-U021](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u021) · [S01-N027-U023](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u023) · [S01-N027-U029](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u029) · [S01-N027-U053](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N027.md#s01-n027-u053)

<details>
<summary>기존 대장의 처리기준 보존</summary>

미설치 독립연대·새계급 자동생성 금지. 해당 설치/대리/보임효과만 법정 대응표·해석 확인. 원문을 몰래 정정하지 않음

</details>

## SEM-115

**하위병 선발특례의 대상소대 인용 및 관사관리부대 명칭 불일치**

- 분류: **T · 정본·자구 확인**.
- 확인한 근거: 제23조는 소대를 규정하지 않는 제21조제1항을 인용. 제36조는 제2지원대대 제1경호지원중대를 관리부대로 명시하나 편제는 제1복지지원중대 등.
- 현재 적용 기준: 하위병 선발특례와 관사관리 사무는 유지하고 적용 부대는 미확정 표시한다.
- 후속 확인·처리: 제23조의 대상소대 인용과 제36조 관리부대 명칭을 편제·정본과 대조한다.
- 영향 범위: 선발특례 대상과 관사관리 담당부대 지정.
- 연결 쟁점: [SEM-039](MILITARY.md#sem-039) · [SEM-040](MILITARY.md#sem-040) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N056-U039](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u039) · [S01-N056-U052](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u052)

<details>
<summary>기존 대장의 처리기준 보존</summary>

하위병특례 및 복지가능성 자체는 보존. 정확 적용소대/관리부대는 확인대기. 지원부대 임의신설·인용수정 금지

</details>

## SEM-116

**경호 준사관 소관 누락과 20년 자동퇴직의 승인절차 준용**

- 분류: **L · 적용관계·추가규범 확인**.
- 확인한 근거: 원법은 준사관 선발을 허용하나 감찰/신원/사직 승인경로 일부는 장교·부사관·병만 열거. 제32조20년자동퇴직은 승인시효력인 제35조를 준용.
- 현재 적용 기준: 준사관 신분, 근무 20년 도달, 승인·기록정리를 각각 보관한다.
- 후속 확인·처리: 준사관 심사·사직 경로와 자동퇴직의 승인절차 준용이 갖는 효력을 확인한다.
- 영향 범위: 준사관 사직·20년 퇴직의 최종 효력.
- 연결 쟁점: [SEM-039](MILITARY.md#sem-039) · [SEM-042](MILITARY.md#sem-042) · [SEM-118](MILITARY.md#sem-118) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N056-U041](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u041) · [S01-N056-U042](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u042) · [S01-N056-U044](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u044) · [S01-N056-U045](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u045) · [S01-N056-U048](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u048) · [S01-N056-U051](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u051)

<details>
<summary>기존 대장의 처리기준 보존</summary>

준사관을 병/장교로 임의분류하지 않음. 20년 시점과 사직승인·기록정리를 분리하고 해당효력은 권한있는 해석 확인. 실제신분·선발일 미입력과 별개

</details>

## SEM-118

**퇴직 경호구성원의 당원 유지와 당원취득은 구별**

- 분류: **K · 자료로 구분 가능**.
- 확인한 근거: 15년이상 근무퇴직자는 당원신분을 유지한다고 하나 이 문구만으로 비당원의 입당절차를 명시하지 않음.
- 현재 적용 기준: 퇴직 후 당원 유지와 새 당원 취득은 다른 신분변동이다.
- 후속 확인·처리: 종전 당원신분과 15년 근무·퇴직 사실을 확인한다. 비당원 입당은 별도 당규약 절차로 판단한다.
- 영향 범위: 유지 문구만으로 비당원을 자동 입당시키는 오류 방지.
- 연결 쟁점: [SEM-116](MILITARY.md#sem-116) (연관 표시이며 D 외에는 중복 판정이 아님).

원문: [S01-N056-U053](https://github.com/riohwlee-droid/Arbenia-New-1/blob/9bbe94c955f2c59db822d1ee0bf34eb0820f7868/implementation/norms/S01-N056.md#s01-n056-u053)

<details>
<summary>기존 대장의 처리기준 보존</summary>

기존당원 신분·당규약/적법취득을 조회. 유지문구로 자동입당/입당일 생성 금지. 기존신분 사실 미입력과 법률해석 범위를 분리

</details>
