# 현행 원문과 판본

현재 원문 추출본은 아래 다섯 파일만 사용한다. 구판은 Git 이력에 보존하며 활성 경로에 중복본을 두지 않는다. PDF 파일 자체는 GitHub에 올리지 않았다. 2026-11-26은 실제 법령의 시행일을 뜻하지 않는다.

|출처|최신 첨부 PDF|쪽수|PDF SHA-256|현행 추출본|
|---|---|---:|---|---|
|S01|아르베니아 법전(4).pdf|522|`5e9513e839fe91ff4aed7900dbc674588a1f887814fe1c1631779375bdde0a25`|[S01.txt](../sources/S01.txt)|
|S02|아르베니아 각종 규칙(3).pdf|371|`7d731c572affcda352bdf4e6b7fee5bb3ffc1c50241b22795f92adfc5cd9d443`|[S02.txt](../sources/S02.txt)|
|S03|아르베니아 당 규약(3).pdf|102|`697b9ee11565b3dbaca2f72149a5c3d180994acf8712e351fae716e31f5ee603`|[S03.txt](../sources/S03.txt)|
|S04|아르베니아 청사법(3).pdf|47|`bc73fc761794429f8a247dc404d4c3421217f507318745a5085a44e881871eb7`|[S04.txt](../sources/S04.txt)|
|S05|아르베니아 국가기관기법(5).pdf|4|`76bc797de2cefc82e3253de6c9f4e3dfb2b58122ee5cd296d7cd351d82e67d85`|[S05.txt](../sources/S05.txt)|

법전(4) 522쪽의 PDF 텍스트를 이전 개정본 추출과 NFC·공백 제거 후 10쪽씩 64비트 문자 해시로 비교했다. 444쪽만 차이였고 여권법 제43조제1항을 최신 문언으로 교체한 뒤 모든 53개 구간 해시가 일치했다. 427쪽 출입국법 제20조제2항은 이미 일치했다. 다른 4개 법령 PDF와 지도·명단·경력표는 기존 첨부본의 PDF SHA-256과 동일하다. 이 검증은 이미지·조판의 동일성 보증이 아니다.

[이전 구판 기록](https://github.com/riohwlee-droid/Arbenia-New-1/tree/bfa17c861e00c0599a9d77211e08aa5ba42665ea/sources) · [개정 전 증거 추출본](https://github.com/riohwlee-droid/Arbenia-New-1/tree/c6fa8c188500b9a6c6b1fb0faf4d7daf78e7e87d/sources/2026-11-26) · [현행 개정 적용](revision-20261126/APPLICATION.md)
