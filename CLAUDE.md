# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

빌드 도구나 패키지 매니저 없이 `index.html` 단일 파일로 동작하는 Todo 앱.
브라우저에서 직접 열면 되고, 서버나 컴파일 단계가 없다.

```bash
# 브라우저에서 열기 (예시)
open index.html          # macOS
xdg-open index.html      # Linux
```

## 아키텍처

모든 코드가 `index.html` 한 파일 안에 `<style>` / `<body>` / `<script>` 세 블록으로 구성된다.

### 데이터 모델

`localStorage["todos"]`에 JSON 배열로 저장된다. 각 항목 구조:

```js
{ id: number, text: string, done: boolean, priority: 'high' | 'medium' | 'low' }
```

`id`는 `Date.now()`로 생성되며 드래그 앤 드롭 이벤트에서 항목을 특정하는 키로 사용된다.

### 렌더링 흐름

상태를 DOM에 직접 반영하는 단방향 구조다.

```
loadTodos() → sort → list.innerHTML 재생성 → 이벤트 핸들러(inline)
```

모든 변경(추가·완료·우선순위·드래그)은 동일한 패턴을 따른다:
1. `loadTodos()` 로 배열 읽기
2. 배열 수정
3. `saveTodos()` 로 localStorage 저장
4. `renderTodos()` 로 전체 재렌더링

### 정렬 규칙

- 완료 항목은 항상 맨 아래
- 미완료 항목은 `PRIORITY_ORDER { high: 0, medium: 1, low: 2 }` 순
- 같은 우선순위 내 순서는 배열 인덱스(사용자가 드래그로 지정한 순서)

### 드래그 앤 드롭

HTML5 Drag & Drop API 사용. 드롭 시 대상 항목의 `priority`를 그대로 이어받아 우선순위가 자동 변경된다. 배열에서 항목을 제거 후 대상 위치에 삽입하는 방식으로 순서를 조정한다.

## 외부 의존성 (CDN)

인터넷 연결이 필요하다.

- **Noto Sans KR** — Google Fonts
- **Material Icons Round** — Google Fonts Icons

## 디자인 시스템

CSS 커스텀 프로퍼티(`:root`)로 색상·그림자·radius를 관리한다.
우선순위 색상 변수: `--high-bg/fg`, `--medium-bg/fg`, `--low-bg/fg`

반응형 breakpoint: `≤480px` (모바일), `≥640px` (데스크톱)
