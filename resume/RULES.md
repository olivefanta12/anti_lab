# 프로젝트 규칙 (RULES)

## 1. 기술 스택 (Tech Stack)
- **허용 기술**: HTML5, CSS3
- **금지 기술**: JavaScript, Database, Server, React/Vue/Angular 등 프레임워크
- **비고**: 오직 HTML과 CSS만으로 정적인 사이트를 구축한다.

## 2. 디자인 가이드 (Design Rules)
- **색상 제한**: 최대 **4가지** 색상만 사용한다.
- **레이아웃**: 모든 배치는 반드시 **CSS Grid Layout**을 사용한다.
  - Flexbox 등 다른 레이아웃 방식은 사용하지 않는다.
- **스타일 파일 분리**: 모든 CSS는 `style.css` 파일에 작성하며, HTML 내 인라인 스타일이나 `<style>` 태그 사용을 지양한다.

## 3. 코드 구조 (Code Structure)
- **컴포넌트 단위 개발**:
  - 화면의 각 영역(기능)을 독립적인 `div` 박스(컴포넌트)로 나눈다.
  - 클래스 네이밍은 `BEM` 또는 의미 있는 이름을 사용하여 구분을 명확히 한다.
  - 예: `<div class="profile-card">`, `<div class="skill-grid">`
