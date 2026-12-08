# 코딩 수업 교안 사이트

Markdown으로 쓴 교안을 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/)로 웹사이트로 만듭니다.

## 폴더 구조

```
LessonSite/
├─ mkdocs.yml                  사이트 설정 (메뉴 nav 도 여기서 추가)
├─ requirements.txt            필요한 파이썬 패키지
├─ .github/workflows/deploy.yml  GitHub Pages 자동 배포
└─ docs/
   ├─ index.md                 홈
   ├─ stylesheets/extra.css    이미지·박스 꾸미기
   ├─ assets/files/            학생이 받을 파일 (unitypackage 등)
   └─ unity-3d/
      ├─ index.md              과정 소개
      ├─ week01.md             1주차 교안
      └─ images/week01/        1주차 캡처·GIF
```

## 내 컴퓨터에서 미리 보기

```bash
pip install -r requirements.txt
mkdocs serve
```

브라우저에서 http://127.0.0.1:8000 을 열면 됩니다. 파일을 저장하면 바로 반영됩니다.

## 학생에게 공개하기 (GitHub Pages)

1. GitHub에 새 저장소를 만들고 이 폴더를 올립니다 (main 브랜치).
2. 저장소 **Settings > Pages > Source** 를 **GitHub Actions** 로 바꿉니다.
3. 몇 분 뒤 `https://<아이디>.github.io/<저장소이름>/` 주소로 접속할 수 있습니다.
4. 이후에는 파일을 고쳐서 올리기만 하면 자동으로 다시 배포됩니다.

## 교안 쓰는 법 (자주 쓰는 문법)

| 하고 싶은 것 | 쓰는 법 |
| --- | --- |
| 이미지 | `![설명](images/week01/파일.png)` |
| GIF | 이미지와 같음 `![설명](images/week01/파일.gif)` |
| 다운로드 버튼 | `[파일 받기](../assets/files/파일.zip){ .md-button }` |
| 팁 박스 | `!!! tip "제목"` 다음 줄부터 4칸 들여쓰기 |
| 접히는 박스 | `??? question "제목"` |
| 키보드 키 | `++ctrl+s++` |

## 아직 할 일

- [ ] `docs/unity-3d/week01.md` 의 **GIF 자리** 박스에 직접 녹화한 GIF 넣기 (ScreenToGif 추천)
- [ ] GitHub 저장소를 만든 뒤 `mkdocs.yml` 의 `site_url` 적기
