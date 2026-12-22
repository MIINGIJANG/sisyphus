# 시시포스 프로젝트 개요

게임 규칙, 조작, 만든 방법, 파일 구조, 배포 방법을 정리한 문서예요. 처음 쓰는 방법은 [README](../README.md)를 보세요.

| No <img width="10%"> | 22212058 <img width="10%"> |
| --- | --- |
| Name | 장민기 |
| E-mail | min030415y11@icloud.com |

---

# Revision history

| Revision date <img width="10%"> | Version # <img width="10%"> | Description <img width="10%"> | Author <img width="10%"> |
| --- | --- | --- | --- |
| 2026년 12월 11일 금요일 <img height="50"> | v1.0 | 게임 공개 · GitHub Pages 배포 | 장민기 |
| 2026년 12월 17일 목요일 <img height="50"> | v1.0 | 라이선스 · 보안 정책 · 문서 정리 | 장민기 |

---


## 1. 프로젝트 개요

시시포스는 쇠막대의 양 끝을 올리고 내려서 쇠구슬을 빛나는 구멍까지 굴려 올리는 픽셀아트 브라우저 게임입니다. 휴대용 게임기 모양 화면 안에서 플레이합니다.

| 항목 | 내용 |
|------|------|
| 플레이 | https://miingijang.github.io/sisyphus/ |
| 플랫폼 | 웹 브라우저 (PC 키보드, 폰 터치) |
| 언어 | HTML, CSS, JavaScript |
| 그래픽 | Canvas 2D |
| 소리 | Web Audio |
| 파일 | `index.html` 하나 (외부 파일·라이브러리 없음) |
| 저장 | 소리 켜기·끄기 설정만 localStorage |

---

## 2. 게임 규칙

1. START 버튼이나 스페이스바를 눌러 시작해요.
2. 막대 양 끝을 올리고 내려서 빛나는 구멍에 구슬을 넣어요.
3. 넣으면 새 판이 시작되고, 다른 구멍에 빛이 들어와요. 판이 바뀔 때마다 구멍이 2개씩 늘어나요(최대 90개).
4. 다른 구멍에 빠지면 구슬이 하늘에서 다시 떨어지고, 같은 구멍을 다시 노려요.

---

## 3. 조작

| 입력 | 동작 |
| --- | --- |
| W / S | 막대 왼쪽 끝 올리기·내리기 |
| ↑ / ↓ | 막대 오른쪽 끝 올리기·내리기 |
| ← / → | 막대 기울이기 |
| 스페이스바 / Enter | START |
| M | 소리 켜기·끄기 |
| 왼쪽·오른쪽 십자 패드 (폰) | 막대 왼쪽·오른쪽 끝 올리기·내리기 |

---

## 4. 만든 방법

그림, 소리, 물리는 모두 코드로 직접 그리고 합성했어요. 외부 이미지와 유료 에셋은 쓰지 않았어요. 한글과 영문 픽셀 글자는 GNU Unifont(OFL)에서 필요한 글자만 가져와 코드 안에 넣었어요.

---

## 5. 파일 구조

```
index.html                  게임 전체 (화면, 물리, 소리, 글꼴 데이터)
.nojekyll                   GitHub Pages 가 파일을 그대로 서비스하게 함
.github/workflows/test.yml  푸시마다 index.html 스크립트 문법 확인
docs/overview.md            이 문서
README.md · LICENSE · SECURITY.md
```

---

## 6. 배포

게임은 `gh-pages` 브랜치의 루트 `index.html`로 서비스돼요. `main`에 올린 뒤 같은 내용을 `gh-pages`에도 올려야 사이트에 반영돼요.

```bash
git push origin main
git push origin main:gh-pages
```

`index.html`은 저장소 루트에 있어야 해요. 옮기거나 이름을 바꾸면 https://miingijang.github.io/sisyphus/ 가 열리지 않아요.
