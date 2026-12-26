# SQL_Researcher

**한국어** · [English](README.md)

> SQL을 한국어로 편하게 배우기 위한 작은 정적 학습 사이트이며 GitHub Pages로 게시됩니다.

![Pages](https://img.shields.io/badge/GitHub-Pages-222)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JS-E34F26)
![Status](https://img.shields.io/badge/status-legacy-lightgrey)

> **레거시.** 초기에 직접 작성한 HTML/CSS/JS 사이트로, 보관용이며 더 이상 관리하지 않습니다.

## 구조

```mermaid
flowchart LR
  idx[html/index.html] --> css[styles/style.css]
  idx --> js1[scripts/main.js]
  idx --> js2[scripts/main2.js]
  idx --> img[images/]
```

빌드 단계와 프레임워크가 없습니다.

## 빠른 시작

`html/index.html`을 직접 열거나 아무 정적 파일 서버로 저장소를 제공하십시오.

```bash
python -m http.server 8000
# http://localhost:8000/html/index.html 접속
```

## 요구 환경

웹 브라우저. 로컬 서버용 Python은 선택입니다.

## 라이선스

저장소에 라이선스 파일이 없어 기본적으로 모든 권리가 소유자에게 있습니다.
