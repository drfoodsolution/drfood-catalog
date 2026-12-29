# 디알푸드솔루션 2026 전자 카탈로그
2026년 12월 29일 최종 수정본 (16페이지, A4 · 오버프린트 반영)

## 사용 방법
압축을 푼 뒤 `index.html`을 Chrome 또는 Edge에서 열면 미리 볼 수 있습니다.
- PC: 양면 보기, 페이지 넘김, 키보드 방향키
- 모바일: 한 페이지씩 보기, 터치 스와이프
- 전체 페이지 썸네일, 목차, 확대, 현재 페이지 URL 공유, PDF 다운로드
- 인터넷 연결 없이 로컬로도 카탈로그 열람 가능 (URL 공유는 게시 후 사용)

## GitHub Pages 게시 방법
1. 회사 GitHub 계정으로 로그인하고 새 Public 저장소를 생성합니다. 예: `drfood-catalog`.
2. 저장소의 Add file → Upload files를 선택합니다. (빈 저장소에서는 uploading an existing file 링크)
3. 압축을 푼 폴더 **안의 전체 내용**을 드래그해 업로드합니다. ZIP 파일 자체나 상위 폴더를 올리지 마세요.
4. 저장소 루트에 `index.html`, `catalog.pdf`, `assets/`, `README.md`가 있는지 확인하고 Commit changes를 누릅니다.
5. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → / (root) → Save를 선택합니다.
6. 게시가 완료되면 Pages에 표시된 실제 주소로 접속합니다.

예상 주소: https://회사계정.github.io/drfood-catalog/

이미 회사 계정에 같은 저장소가 있다면 동일한 경로의 파일을 교체하면 됩니다.
Public 저장소에는 공개 가능한 자료만 업로드하세요.

## 파일 구성
- `index.html`: 기존 회사 카탈로그 HTML (기능 및 디자인 유지, A4 비율 및 수정 목차 반영)
- `catalog.pdf`: 첨부된 2026년 12월 최종 수정 PDF의 이미지 기반 웹 최적화 버전 (원본 디자인 보존, 텍스트 검색은 제한됨)
- `assets/pages/p01.jpg` ~ `p16.jpg`: 페이지별 고화질 이미지 (폭 2000px)
- `assets/thumbs/t01.jpg` ~ `t16.jpg`: 페이지별 미리보기 이미지

카탈로그를 다시 수정할 때 PDF, 본문 이미지, 썸네일을 함께 바꿔 주세요. 페이지 수나 순서가 달라진다면 HTML의 목차 및 페이지 설정도 수정해야 합니다.

기존 저장소 업데이트 시: Add file → Upload files에서 이 ZIP을 푼 내부 전체 내용을 동일한 위치에 업로드하고 Commit changes를 누릅니다. 배포 후 Ctrl+F5로 강력 새로고침하세요.
