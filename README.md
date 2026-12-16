# 탐구 주제 탐색기

학생부종합전형 합격 사례의 세특 탐구 주제를 과목·계열·대학·학과로 찾아보는 수업용 탐색기입니다.

- 주소: https://jetphysics.kr/explorer/ (2026-12-15부터. 옛 주소 https://funnyastrophysics.github.io/explorer/ 는 새 주소로 넘어감)
- 암호 풀기(WebCrypto)는 보안 연결(https)에서만 동작합니다. http로 열리면 https 주소로 안내합니다.
- 자료(`data.bin`)는 **수업 코드로 암호화**되어 있어, 코드를 넣어야 열립니다. 수업 코드는 이 저장소에 적지 않습니다.
- `backup/작업자료.zip.enc`: 탐색기를 만든 작업 자료(원문, 주제 나누기·오타 교정, 임베딩, 프로그램)를 수업 코드로 암호화한 백업입니다.
  되살리기: `PRACTICE_CODE=수업코드 python3 backup/backup_crypt.py dec backup/작업자료.zip.enc 작업자료.zip` (`pip install cryptography` 필요)

© 2026 이정태. All Rights Reserved. 수업용 비영리 자료입니다. 본 사이트의 콘텐츠와 데이터(시뮬레이션, 문항, 교재, 자료 등)를 AI 에이전트, 크롤러 등 자동화된 수단으로 무단 수집·복제·재배포하는 행위를 금지하며, 위반 시 관련 법령에 따라 처벌받을 수 있습니다.

## 화면 모양 (2026-12-15)

- jetphysics.kr과 같은 테마: 메인 색 파랑(`--acc` #2f6fdf, 어두운 화면 #7fa8ff), 위쪽 밤하늘 띠
- 위쪽 막대(`header.bar`) 안의 '뒤로 링크 → h1 → p.hint'를 physimul의 공통 테마 조각(`src/theme.html`, `<!--JET-THEME-->`)이 밤하늘 띠로 옮김. 조각을 고치면 여기에도 다시 붙여 넣기
- `<!--MEADOW-->` 조각: 띠 아래 언덕에 등을 보이고 앉은 아이(SVG)와, 아이 앞 하늘로 떨어지는 별똥별(canvas, 1~3초마다). 처음 화면(`is-home`)에서만 보이고, 검색 결과를 볼 때는 띠가 얇아짐. 움직임 줄이기 설정이면 별똥별 하나를 멈춘 채로 그림
- 화면 밝기: jetphysics.kr 공통 조각(physimul `src/dark.html`)이 띠 오른쪽 위 단추와 `jet-theme`(예전 `tse-theme`도 읽음)으로 정함. 이 화면은 자체 어두운 색을 쓰므로 `<html data-dark-native>`
- 주소 끝 `#major=학과이름`으로 열면 '학과 이름'으로 바로 찾음(학과정보 탐색의 '이 학과 선배들의 탐구 주제 보기', 2026-12-15)
