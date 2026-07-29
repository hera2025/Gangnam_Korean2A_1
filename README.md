# 도란도란 강남한국어 - 서울대 한국어+ 2A 통합 형성평가

서울대 한국어+ 2A 교재 1~9과 형성평가(각 25문항)와 단원 복습 평가를 모은 웹 앱입니다.

## 폴더 구성

```
index.html        메인 페이지 (전체 과 목록 + 사진 + copyright)
2a_1.html          1과 형성평가 (25문항)
2a_2.html          2과 형성평가 (25문항)
2a_3.html          3과 형성평가 (25문항)
2a_4.html          4과 형성평가 (25문항)
2a_5.html          5과 형성평가 (25문항)
2a_6.html          6과 형성평가 (25문항)
2a_7.html          7과 형성평가 (25문항)
2a_8.html          8과 형성평가 (25문항)
2a_9.html          9과 형성평가 (25문항)
2a_1_3_25.html     1~3과 복습 형성평가 (25문항)
2a_3_6.html        3~6과 복습 형성평가 (30문항)
profile.jpg        메인 페이지 상단 우측 프로필 사진
```

각 과 페이지는 독립적인 React 앱(HTML 한 파일)으로 되어 있고, 하단의 "과 목록으로 돌아가기" 링크로 `index.html`에 돌아올 수 있습니다.

## GitHub Pages로 배포하는 방법

이미 `hera2025.github.io/Gangnam_Korean2A` 저장소를 사용 중이시라면, 아래 순서대로 기존 저장소의 파일들을 이 폴더의 파일로 교체하시면 됩니다.

### 1) 기존 저장소를 컴퓨터에 내려받기 (아직 로컬에 없다면)

```bash
git clone https://github.com/hera2025/Gangnam_Korean2A.git
cd Gangnam_Korean2A
```

### 2) 이 폴더의 모든 파일을 저장소 폴더에 복사

압축 해제한 이 폴더(`site`)의 `index.html`, `2a_1.html` ~ `2a_9.html`, `2a_1_3_25.html`, `2a_3_6.html`, `profile.jpg`, `README.md` 파일을 저장소 최상위 폴더에 덮어쓰기로 복사합니다.

### 3) 변경 사항 커밋 및 푸시

```bash
git add .
git commit -m "9개 과 형성평가 25문항 전체 연결, 프로필 사진 및 저작권 표시 추가"
git push origin main
```

(브랜치 이름이 `main`이 아니라 `master`인 경우 `git push origin master`)

### 4) GitHub Pages 설정 확인

저장소 Settings → Pages 에서 Source가 `main`(또는 `master`) 브랜치의 `/ (root)` 폴더로 지정되어 있는지 확인합니다. 이미 배포되어 있던 저장소라면 별도 설정 없이 push만 하면 1~2분 내에 자동으로 반영됩니다.

배포 후 주소: **https://hera2025.github.io/Gangnam_Korean2A/**

### 저장소가 아직 없는 경우 (처음부터 새로 만들 때)

```bash
cd site
git init
git add .
git commit -m "Initial commit: 2A 형성평가 앱"
git branch -M main
git remote add origin https://github.com/hera2025/Gangnam_Korean2A.git
git push -u origin main
```

그 다음 GitHub 저장소 Settings → Pages 에서 Source를 `main` 브랜치 `/ (root)`로 설정하면 배포가 완료됩니다.

## 이번에 수정된 내용

1. 1~9과 형성평가 전체를 메인 페이지(`index.html`)의 카드 목록에서 바로 연결
2. 각 과 문제가 5개만 보이던 문제를 해결 — 첨부해주신 25문항 전체 데이터가 담긴 파일로 교체
3. 1~3과, 3~6과 단원 복습 평가도 메인 페이지에 추가로 연결
4. 모든 페이지 하단에 `© Hyehyun Chun. All rights reserved.` 저작권 표시 추가
5. 메인 페이지 상단 우측 빈 공간에 프로필 사진을 둥근 형태(원형)로 배치
6. GitHub Pages 배포 안내 포함
