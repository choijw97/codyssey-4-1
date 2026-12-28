# Project_wiki · AI 기반 UI/UX 디자인 시안

업로드한 논문을 AI가 요약·핵심 추출해 위키 문서로 정리하고, 메모를 덧붙이는 개인 연구 노트 서비스의 데스크탑 웹 UI 시안입니다.

## 프로토타입

- Figma 보기 링크: https://www.figma.com/proto/pwgbJ3O93BeTrsMsqwlF1h/codyssey?node-id=3-9&p=f&t=sdykVsO6yn4EFIiu-0&scaling=contain&content-scaling=fixed&page-id=1%3A2&starting-point-node-id=3%3A9
- 화면 흐름 캡처: [figma/flow_hotspot.png](figma/flow_hotspot.png)

## 사용한 도구

| 용도 | 도구 |
|---|---|
| 이미지 생성 | ChatGPT 이미지 생성 (모델명: Astra 6.2 Ultra) |
| 후가공 · 화면 배치 · 프로토타입 | Figma |
| 글꼴 | Pretendard (SIL OFL 1.1), 코드 변환 결과물에는 Inter (SIL OFL 1.1) |
| 코드 변환 (보너스) | ChatGPT Astra |

## 화면 구성

| 파일 | 역할 |
|---|---|
| [ui/screen1_main.png](ui/screen1_main.png) | 대시보드: 검색, PDF 업로드, 최근 논문, 인기 주제 |
| [ui/screen2_list.png](ui/screen2_list.png) | 논문 목록: 필터, 정렬, TL;DR, 메모 수 |
| [ui/screen3_detail.png](ui/screen3_detail.png) | 논문 위키 페이지: 목차, AI 요약, 핵심 추출, 메모, 관련 논문 |

화면 흐름: 메인 → 목록 → 상세 → (뒤로) 목록, 메인 → 상세, 모든 화면 → 홈

## 참고한 레퍼런스

이미지는 캡처하거나 AI에 넣지 않았고, 화면 구조(패턴)만 글로 바꿔 프롬프트에 반영했습니다.

| 레퍼런스 | 출처 | 참고한 부분 |
|---|---|---|
| Wikipedia Vector 2022 | https://www.mediawiki.org/wiki/Skin:Vector/2022/Design_documentation | 상세 화면 왼쪽 고정 목차 |
| Semantic Reader | https://www.semanticscholar.org/product/semantic-reader | Goal/Method/Result 하이라이트 분류 |
| NotebookLM | https://notebooklm.google.com | 3열 레이아웃 중 메모 패널 |
| Material Design 3 | https://m3.material.io/components/navigation-rail | 사이드 내비게이션 레일 |
| Pretendard | https://github.com/orioncactus/pretendard | 전체 글꼴 |

## 파일 구성

```
.
|-- README.md
|-- 작업로그.md            프롬프트 초안 → 수정 → 최종 기록
|-- 코랩세션리포트.md
|-- ui/                    최종 화면 3장
|-- versions/              단계별 생성 원본 (v1, v2, v3)
|-- figma/                 화면 흐름 · Hotspot 캡처
`-- code/                  보너스: HTML/CSS 코드 변환 결과
```

## 보너스 · 코드 변환

- 파일: [code/Project_wiki-prototype.html](code/Project_wiki-prototype.html)
- 사용한 도구: ChatGPT Astra
- 디자인 시안 3장을 HTML/CSS/JavaScript 한 파일로 옮긴 동작하는 프로토타입입니다. 외부 라이브러리나 네트워크 연결 없이 브라우저에서 바로 열립니다.
- 보는 방법: 파일을 내려받아(Raw 또는 Download raw file) 브라우저로 열면 됩니다. GitHub 파일 화면에서는 코드만 보입니다.

| 시안 화면 | 코드에서 구현한 동작 |
|---|---|
| 메인 | 최근 논문 카드 4개, 북마크 저장, 인기 주제 칩을 누르면 해당 태그로 목록 필터링 |
| 목록 | 검색, 연도·태그·메모 유무 필터, 정렬(최신·오래된·제목순), 메모 수 배지를 누르면 상세의 메모로 이동 |
| 상세 | 목차 이동과 스크롤에 따른 현재 섹션 표시, AI 요약 4섹션, Goal/Method/Result 추출, 관련 논문 이동, 메모 추가 |
| 공통 | 상단 검색창(⌘/Ctrl+K), PDF 업로드, 태그·메모 모아 보기 창, 화면 크기별 반응형 레이아웃 |

북마크와 메모는 브라우저의 localStorage에, 업로드한 PDF는 IndexedDB에 저장되어 같은 브라우저에서만 유지됩니다.
