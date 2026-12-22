# 시시포스 (SISYPHUS)

[![Play](https://img.shields.io/badge/Play-GitHub_Pages-1d1d1f?style=flat-square&logo=github&logoColor=white)](https://miingijang.github.io/sisyphus/)
[![Tests](https://img.shields.io/github/actions/workflow/status/MIINGIJANG/sisyphus/test.yml?style=flat-square&label=tests)](https://github.com/MIINGIJANG/sisyphus/actions/workflows/test.yml)

시시포스는 쇠막대의 양 끝을 올리고 내려서 쇠구슬을 빛나는 구멍까지 굴려 올리는 픽셀아트 브라우저 게임이에요. 휴대용 게임기 모양 화면 안에서 플레이하고, 구슬을 넣을 때마다 다른 구멍에 빛이 들어오며 판이 바뀔 때마다 구멍이 2개씩 늘어나요. 그림, 소리, 물리는 모두 코드로 직접 만들었어요.

**자세한 내용은 [프로젝트 개요 문서](docs/overview.md)를 참고하세요.**

<img src="docs/assets/demo-iphone.webp" width="320">

## 최신 개발 기록 (2026-12-11)

키보드 조작(위·아래와 W·S로 막대 양 끝 움직이기, 스페이스로 시작)과 단계가 오를수록 구멍이 늘어나는 규칙을 정하고, 시작 화면의 시범 플레이를 자연스럽게 다듬었어요. 일시정지 기능은 뺐어요.

## 시작하기

> [!NOTE]
> 설치 없이 바로 플레이하려면 [miingijang.github.io/sisyphus](https://miingijang.github.io/sisyphus/)에 접속하세요. `index.html` 파일 하나로 돌아가서 직접 열 때도 브라우저만 있으면 돼요.

1. 저장소를 내려받으세요:

```bash
git clone https://github.com/MIINGIJANG/sisyphus.git
```

2. 브라우저로 여세요:

**MacOS:**

```bash
open sisyphus/index.html
```

**Windows:**

```bash
start sisyphus\index.html
```

3. START 버튼이나 스페이스바를 눌러 시작하세요.

키보드와 폰 조작은 [조작](docs/overview.md#3-조작)을 참고하세요.

## 문서

게임 규칙, 조작, 만든 방법, 파일 구조, 배포 방법은 [프로젝트 개요](docs/overview.md)에 정리돼 있어요.

## 버그 제보

문제를 발견하면 [GitHub 이슈](https://github.com/MIINGIJANG/sisyphus/issues)로 알려주세요. 어떤 판에서 무엇을 했는지와 사용한 브라우저, 기기를 함께 적어주시면 빨리 고칠 수 있어요.

## 데이터 수집, 사용, 보관

시시포스는 사용자의 정보를 모으지 않아요.

### 데이터를 쓰는 방식

로그인도, 서버도 없어요. 게임은 브라우저 안에서만 돌아가고, 소리를 켜고 끈 설정만 브라우저 저장소(localStorage)에 남겨요.

### 개인정보 보호

게임 중에 외부로 나가는 통신이 없어요. 브라우저 저장소의 설정은 사이트 데이터를 지우면 함께 지워져요.

## 소개

쇠막대로 쇠구슬을 굴려 빛나는 구멍에 넣는 픽셀아트 브라우저 게임. HTML, CSS, JavaScript(Canvas 2D, Web Audio)로 만들었어요.

- 문서: [프로젝트 개요](docs/overview.md)
- 개발: 장민기 (min030415y11@icloud.com)
