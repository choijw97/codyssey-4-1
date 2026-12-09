# Project_wiki · AI 기반 UI/UX 디자인 시안

업로드한 논문을 AI가 요약·핵심 추출해 위키 문서로 정리하고, 메모를 덧붙이는 개인 연구 노트 서비스의 데스크탑 웹 UI 시안입니다.

## 프로토타입

- Figma 보기 링크: (여기에 링크)
- 화면 흐름 캡처: [codyssey-4-1
/project-wiki-ui/figma/화면흐름_Hotspot.png](codyssey-4-1
/project-wiki-ui/figma/화면흐름_Hotspot.png)

## 사용한 도구

| 용도 | 도구 |
|---|---|
| 이미지 생성 | ChatGPT 이미지 생성 (모델명: Astra 6.2 alutra) |
| 후가공 · 화면 배치 · 프로토타입 | Figma |
| 글꼴 | Pretendard (SIL OFL 1.1) |

## 화면 구성

| 파일 | 역할 |
|---|---|
| [ui/화면1_메인.png](ui/화면1_메인.png) | 대시보드: 검색, PDF 업로드, 최근 논문, 인기 주제 |
| [ui/화면2_목록.png](ui/화면2_목록.png) | 논문 목록: 필터, 정렬, TL;DR, 메모 수 |
| [ui/화면3_상세.png](ui/화면3_상세.png) | 논문 위키 페이지: 목차, AI 요약, 핵심 추출, 메모, 관련 논문 |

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
`-- code/                  project_wiki.html
```
