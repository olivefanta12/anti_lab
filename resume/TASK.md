# 개발 진행 계획 (TASK)

## Phase 1: 기본 구조 및 레이아웃 (Skeleton)
> **Goal**: HTML 파일 생성 및 레이아웃 구획 잡기 (디자인 배제)
- [ ] **프로젝트 초기화**
  - `index.html`, `style.css` 생성
  - CSS Reset 및 기본 폰트 설정
- [ ] **Debug 스타일 적용**
  - 모든 `div`에 `border: 1px solid black`, `padding: 5px` 적용 (요청사항)
- [ ] **전체 레이아웃 그리드 설정**
  - Main Container 생성
  - CSS Grid를 사용하여 주요 영역(Header, Main, Footer 등) 구획 나누기

## Phase 2: 섹션별 HTML 구조 구현 (Structure)
> **Goal**: PRD에 정의된 필수 데이터를 포함하는 HTML 마크업 작성
- [ ] **내 정보 섹션 (Profile)**
  - 사진(Placeholder), 이름, 직군, 연락처, 개발자 정보
- [ ] **좌우명 섹션 (Motto)**
  - 강조된 텍스트 영역
- [ ] **기술 스킬 섹션 (Skills)**
  - 기술 스택 목록 (Flutter, MSA, AI, MVVM)
  - 숙련도 표시를 위한 마크업 구조
- [ ] **자격증 섹션 (Certificates)**
  - 자격증 목록 및 취득일
- [ ] **포트폴리오 섹션 (Portfolio)**
  - 프로젝트 카드 리스트 (제목, 설명, 스택, 이미지)

## Phase 3: 디자인 및 스타일링 (Design & Polish)
> **Goal**: RULES.md 준수하며 시각적 완성도 높이기
- [ ] **Grid Layout 세부 조정**
  - 각 섹션 내부의 아이템 배치 (Grid 활용)
- [ ] **색상 테마 적용**
  - 최대 **4가지** 색상 팔레트 선정 및 적용
  - 배경색, 글자색, 포인트 컬러
- [ ] **Debug 스타일 제거**
  - 임시 테두리 및 패딩 정리
- [ ] **디테일 수정**
  - 컴포넌트 간 간격(Gap), 폰트 사이즈, 반응형 처리
