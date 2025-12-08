# 2분기: Tailwind CSS

> 유틸리티 우선 CSS 프레임워크 심층 탐구

## 📖 라이브러리 소개

**Tailwind CSS**는 빠르게 커스텀 사용자 인터페이스를 구축할 수 있는 유틸리티 우선 CSS 프레임워크입니다.

### 주요 특징
- 유틸리티 우선 접근 방식으로 빠른 개발
- JIT(Just-In-Time) 컴파일러로 필요한 CSS만 생성
- Rust 기반 고성능 빌드 시스템
- 디자인 시스템 기반 일관된 스타일링
- 최신 CSS 기능 활용

---

## 🗓️ 주차별 학습 내용

### 1주차: 기본 개념과 빌드 시스템

| 이름 | 주제 | 핵심 키워드 | 발표 자료 |
|------|------|-------------|-----------|
| 서재완 | Rust를 사용하는 이유 & 빌드 순서 | Rust, NAPI, 빌드 프로세스 | [Rust 사용 이유](./1주차/서재완/1주차%20-%20RUST를%20사용하는%20이유.md) / [빌드 순서](./1주차/서재완/1주차%20-%20빌드%20순서.md) |
| 김진주 | Tailwind의 특징 | 유틸리티 우선, 장단점 | [보기](./1주차/김진주/1주차%20-%20tailwind의%20특징.md) |
| 김형택 | 테일윈드를 왜 쓸까 | 사용 이유, 실무 적용 | [보기](./1주차/김형택/1주차-테일윈드를%20왜%20쓸까.md) |
| 박성경 | JIT 컴파일러 | Just-In-Time 컴파일 | [보기](./1주차/박성경/1주차-JIT.md) |
| 김건호 | 이전 버전과 최신버전 차이 | 버전별 변화, 성능 개선 | [보기](./1주차/김건호/1주차%20-%20tailwindcss_이전%20버전과%20최신버전%20차이.md) |

---

### 2주차: 설정과 색상 시스템

| 이름 | 주제 | 핵심 키워드 | 발표 자료 |
|------|------|-------------|-----------|
| 김진주 | Tailwind CSS의 설정 해석 구조 | Config 파일, 설정 우선순위 | [보기](./2주차/김진주/2주차%20-%20Tailwind%20CSS의%20설정%20해석%20구조.md) |
| 서재완 | OKLCH 색상 방식 | OKLCH, 색상 공간 | [보기](./2주차/서재완/2주차%20-%20tailwindcss는%20oklch%20방식을%20왜%20사용했을까.md) |
| 박성경 | 디렉티브 | @apply, @layer, @config | [보기](./2주차/박성경/2주차-디렉티브.md) |
| 김건호 | Tailwind CSS 4.1 사용 + 최신 CSS | v4.1 기능, 최신 CSS 문법 | [보기](./2주차/김건호/2주차%20-%20tailwindcss%204.1%20사용%20+%20최신%20css.md) |

---

### 3주차: JIT 엔진과 캐싱

| 이름 | 주제 | 핵심 키워드 | 발표 자료 |
|------|------|-------------|-----------|
| 서재완 | Tailwind JIT 동작 원리 | JIT 엔진, AST 파싱 | [보기](./3주차/서재완/3주차%20-%20Tailwind%20JIT.md) |
| 김건호 | CSS 비교적 신문법 | Container Queries, :has() | [보기](./3주차/김건호/3주차%20-%20css%20비교적%20신문법.md) |
| 김형택 | Attribute Selector Parser 성능 최적화 | 파서 최적화, CSS 선택자 | [보기](./3주차/김형택/Tailwind%20Attribute%20Selector%20Parser%20성능%20최적화%20+%20CSS%20Attribute%20Selector%20문법.md) |
| 박성경 | 전체 흐름과 캐싱 기법 | 빌드 흐름, 캐싱 전략 | [보기](./3주차/박성경/3주차%20-%20전체%20흐름과%20캐싱%20기법.md) |
| 김진주 | extractConfigs 함수 자세히 보기 | Config 추출, 내부 구조 | [보기](./3주차/김진주/3주차%20-%20extractConfigs함수%20자세히%20보기.md) |

---

### 4주차: 인터랙티브 UI와 접근성

| 이름 | 주제 | 핵심 키워드 | 발표 자료 |
|------|------|-------------|-----------|
| 서재완 | JavaScript JIT | JS에서의 JIT, 런타임 최적화 | [보기](https://github.com/IGIS-Web/frontend-library-study/blob/main/2_tailwindcss/4%EC%A3%BC%EC%B0%A8/%EC%84%9C%EC%9E%AC%EC%99%84/4%EC%A3%BC%EC%B0%A8%20-%20JavaScript%20JIT.md) |
| 김건호 | 최신 CSS문법 Tailwind 적용 및 플러그인 | 플러그인 시스템, 커스텀 유틸리티 | [보기](https://github.com/IGIS-Web/frontend-library-study/blob/main/2_tailwindcss/4%EC%A3%BC%EC%B0%A8/%EA%B9%80%EA%B1%B4%ED%98%B8/4%EC%A3%BC%EC%B0%A8%20-%20%EC%B5%9C%EC%8B%A0%20CSS%EB%AC%B8%EB%B2%95%20tailwind%EC%A0%81%EC%9A%A9%20%EB%B0%8F%20%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8%20%EC%82%AC%EC%9A%A9.md) |
| 김진주 | 인터랙티브 UI | 상태 변화, transition, animation | [보기](https://github.com/IGIS-Web/frontend-library-study/blob/main/2_tailwindcss/4%EC%A3%BC%EC%B0%A8/%EA%B9%80%EC%A7%84%EC%A3%BC/4%EC%A3%BC%EC%B0%A8%20-%20%EC%9D%B8%ED%84%B0%EB%9E%99%ED%8B%B0%EB%B8%8C%20UI.md) |
| 김형택 | 접근성을 고려한 클래스 | a11y, sr-only, focus-visible | [보기](https://github.com/IGIS-Web/frontend-library-study/blob/main/2_tailwindcss/4%EC%A3%BC%EC%B0%A8/%EA%B9%80%ED%98%95%ED%83%9D/4%EC%A3%BC%EC%B0%A8%20-%20%EC%A0%91%EA%B7%BC%EC%84%B1%EC%9D%84%20%EA%B3%A0%EB%A0%A4%ED%95%9C%20%ED%81%B4%EB%9E%98%EC%8A%A4.md) |
| 박성경 | 제너레이터 | CSS 생성 메커니즘 | [보기](https://github.com/IGIS-Web/frontend-library-study/blob/main/2_tailwindcss/4%EC%A3%BC%EC%B0%A8/%EB%B0%95%EC%84%B1%EA%B2%BD/4%EC%A3%BC%EC%B0%A8-%EC%A0%9C%EB%84%88%EB%A0%88%EC%9D%B4%ED%84%B0.md) |

---

#### 주요 질문

-   **Q1**
> "[[제너레이터](https://github.com/IGIS-Web/frontend-library-study/blob/main/2_tailwindcss/4%EC%A3%BC%EC%B0%A8/%EB%B0%95%EC%84%B1%EA%B2%BD/4%EC%A3%BC%EC%B0%A8-%EC%A0%9C%EB%84%88%EB%A0%88%EC%9D%B4%ED%84%B0.md)] 제너레이터에서 yield의 장점 중 하나가, 값이 필요할 때마다 하나씩 생성해서 반환하고 더 이상 필요 없으면 버릴 수 있는 흐름이라고 알려주셨는데, 
이때 next()를 호출할 때마다 제너레이터 함수가 어떤식으로 동작하는지 조금 더 자세히 설명해 주실 수 있을까요?"

-   **A1**

## 🎯 실무 적용 사례

### 실제 적용 경험

**김진주**:
> "실무 중 css를 적용할 때, 유지 보수, 성능 등을 위하여 tailwind에서 기본적으로 제공하는 유틸리티 클래스를 최대한 활용하여 이용하여 구현하려 하였다."


**김건호**:
> "실무에서 테일윈드 3.4.13 버전에서 지원하지 않는 클래스를 적용 하기위해 tailwind.config에 플러그인을 추가하여, 커스텀 유틸리티를 사용 하였습니다. ex) text-shadow"

**김형택**:
> "CSS문법을 어느정도 안다고 자만하고 있었는데 빙산의 일각이었던 것 같다. 그리고 라이브러리 내 코드들을 보면서 무지성 함수 분리보다 필요에 의한 반복적인 코드는 가독성 측면에서 나쁘지 않을 수도 있다는 관점도 경험해보았다."
---

**학습 기간**: 4주
**참여 인원**: 5명
**작성일**: 2025 Q2
