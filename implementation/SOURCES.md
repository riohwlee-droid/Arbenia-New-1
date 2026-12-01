# 현행 원문과 판본

현재 원문 추출본은 아래 다섯 파일만 사용한다. 구판은 Git 이력에 보존하며 활성 경로에 중복본을 두지 않는다. PDF 파일 자체는 GitHub에 올리지 않았다. 2026-11-26은 실제 법령의 시행일을 뜻하지 않는다.

|출처|최신 첨부 PDF|쪽수|PDF SHA-256|현행 추출본|
|---|---|---:|---|---|
|S01|아르베니아 법전(20261201-135932).pdf|518|`57e540979fd162488e6ec5b335e91fc9f4c75728ee54c0883b8c5bf0f1416c05`|[S01.txt](../sources/S01.txt)|
|S02|아르베니아 각종 규칙(7).pdf|371|`7d731c572affcda352bdf4e6b7fee5bb3ffc1c50241b22795f92adfc5cd9d443`|[S02.txt](../sources/S02.txt)|
|S03|아르베니아 당 규약(8).pdf|102|`7b188bf4b05576fcd2efdb9be4c32fd63976cc53407db6f9aee0c8dfb1159f89`|[S03.txt](../sources/S03.txt)|
|S04|아르베니아 청사법(5).pdf|47|`e561b8c0bccb99d9d4b2c1a9e3a1427f66cb24b843411eba86be961048d71bd2`|[S04.txt](../sources/S04.txt)|
|S05|아르베니아 국가기관기법(9).pdf|4|`76bc797de2cefc82e3253de6c9f4e3dfb2b58122ee5cd296d7cd351d82e67d85`|[S05.txt](../sources/S05.txt)|

법전(4) 522쪽의 PDF 텍스트를 이전 개정본 추출과 NFC·공백 제거 후 10쪽씩 64비트 문자 해시로 비교했다. 444쪽만 차이였고 여권법 제43조제1항을 최신 문언으로 교체한 뒤 모든 53개 구간 해시가 일치했다. 427쪽 출입국법 제20조제2항은 이미 일치했다. 다른 4개 법령 PDF와 지도·명단·경력표는 기존 첨부본의 PDF SHA-256과 동일하다. 이 검증은 이미지·조판의 동일성 보증이 아니다.

[이전 구판 기록](https://github.com/riohwlee-droid/Arbenia-New-1/tree/bfa17c861e00c0599a9d77211e08aa5ba42665ea/sources) · [개정 전 증거 추출본](https://github.com/riohwlee-droid/Arbenia-New-1/tree/c6fa8c188500b9a6c6b1fb0faf4d7daf78e7e87d/sources/2026-11-26) · [현행 개정 적용](revision-20261126/APPLICATION.md)

## 2026-11-27 판본 추가 대조

파일명 끝 번호가 큰 법전(8)·당 규약(7)·청사법(7)은 직전 재첨부와 해시가 같았다. 같은 날 앞서 첨부된 법전(6)·당 규약(5)·청사법(5)의 해당 조문에는 사용자가 지정한 개정 문구와 해석공고가 있다. 위 세 PDF를 해당 출처의 현행 추출 근거로 교체했다. 개행·장식용 공백을 제외한 텍스트 차이를 대조했고, 차이가 나는 조·항과 별표는 [개정 적용대장](revision-20261126/SOURCE-UNIT-CHANGES.csv)에 기록했다. PDF 제출 날짜는 법정 공포·시행일과 구분한다.

[교체 전 추출본과 원문](https://github.com/riohwlee-droid/Arbenia-New-1/tree/9a6d01e33ec748bfcf442bb6e0f074a59d08df72/sources) · [개정 조·항 대응](revision-20261126/FOLLOWUP-CLAUSES.csv)

[쪽수 대응표](revision-20261126/SOURCE-PAGE-MOVES.csv)에 채택한 PDF에서 원문 위치가 바뀐 단위 666개를 기록했다. 내용이 같은 전사는 문자 위치와 기존 ID를 유지하기 위해 종전 줄바꿈을 보존했다.

## 2026-11-28 법전 대조

522쪽 전부를 NFC 정규화 및 공백 제거 후 쪽별로 비교했다. 9쪽에서 차이가 확인됐고 6개 원문 단위와 2개 조문의 쪽수에 반영했다. 인민군 부대설치법 제65조제1항의 ‘부여단장’은 이번 PDF 원문에도 명시됐다. 종전 추출본과 원문 단위는 2026-11-27판 커밋에 보존한다.

[교체 전 추출본](https://github.com/riohwlee-droid/Arbenia-New-1/blob/ff85180d23575d7919a8ca1e9c9778f44ab00bf2/sources/S01.txt) · [원문 단위 변경](revision-20261126/SOURCE-UNIT-CHANGES.csv)

## 2026-12-01 법전·당 규약

법전 518쪽과 당 규약 102쪽을 대조하고 현행 추출본과 조문 단위의 위치를 갱신했다. 청사법과 국가기관기법은 기존 추출본과 공백을 제외한 페이지별 문자 대조 결과가 같았다. 각종 규칙은 서식 예시의 말줄임표 글리프 차이 외에 규범 문언이 같아 기존 기준본을 유지했다. [이전 추출본](https://github.com/riohwlee-droid/Arbenia-New-1/tree/8bdbbd53e1b572e5996a89c7d49a091917e59874/sources) · [개정과 폐지 대응](revision-20261201/README.md)

## 2026-12-01 사용자 확정 자구 정정

S01 최고인민의회법 제49조제4항의 ‘송달받은 날아’를 ‘송달받은 날이’로 정정했다. 사용자 직접 지시를 근거로 현행 추출본·원문 단위·항호 문자 색인 및 단위 해시를 갱신했다. 위 PDF SHA-256은 첨부 당시 파일의 해시로 유지한다. PDF 자체를 수정하거나 새로 대조한 것은 아니다. 정정 전 판본은 Git 이력에서 확인한다.
