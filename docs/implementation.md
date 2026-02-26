# 커뮤니티 웹 서비스 - 구현 기록

## 📋 STEP 1: 검색 기능 추가 (2026-02-26)

### ✅ 완료 사항

#### 1️⃣ HTML 수정 (index.html)
- **검색 입력 필드 추가**
  - ID: `search-input`
  - 제목/내용으로 실시간 검색 가능
  - 플레이스홀더: "제목이나 내용으로 검색하기"
  
- **정렬 선택 드롭다운 추가**
  - ID: `sort-select`
  - 옵션 1: 최신순 (latest)
  - 옵션 2: 오래된 순 (oldest)
  - 옵션 3: 댓글 많은 순 (popular)

#### 2️⃣ JavaScript 수정 (script.js)
- **검색 및 정렬 DOM 요소 추가**
  ```javascript
  const searchInput = document.getElementById('search-input');
  const sortSelect = document.getElementById('sort-select');
  ```

- **renderPosts() 함수 개선** ⭐
  - 검색 필터링: 제목 + 내용 포함 검색
  - 3가지 정렬 방식 구현
    - 최신순: ID 내림차순
    - 오래된 순: ID 오름차순
    - 댓글 많은 순: comments 배열 길이 기준
  - 검색 결과 없을 시 메시지 표시
  - 댓글 수 표시 추가

- **실시간 검색 이벤트**
  - `searchInput` input 이벤트
  - 입력할 때마다 renderPosts() 호출
  
- **정렬 변경 이벤트**
  - `sortSelect` change 이벤트
  - 정렬 방식 변경 시 renderPosts() 호출

---

### 🎯 인수 조건 달성도

✅ 사용자가 제목/내용으로 게시글을 검색할 수 있음
  - 실시간 검색 기능 완료

✅ 최신순/인기순 정렬 옵션이 즉시 시각화됨
  - 3가지 정렬 옵션 드롭다운 추가

✅ 모바일에서도 검색/필터링이 쉽게 작동함
  - 반응형 레이아웃 적용 (flex 레이아웃)
  - 모바일 화면에서도 검색/정렬 접근 가능

---

### 📝 기술 상세

**검색 로직:**
```javascript
const searchTerm = searchInput.value.toLowerCase();
let filteredPosts = posts.filter(post => 
    post.title.toLowerCase().includes(searchTerm) || 
    post.content.toLowerCase().includes(searchTerm)
);
```

**정렬 로직:**
- 최신순: `b.id - a.id` (내림차순)
- 오래된 순: `a.id - b.id` (오름차순)
- 댓글 많은 순: `b.comments.length - a.comments.length` (내림차순)

---

### 🔄 다음 단계

**STEP 2: 게시글 정렬/필터링 강화** (선택사항)
- 더 이상 필요하면 STEP 2 진행
- 현재 기본 정렬 기능 완전히 구현됨

---

### 📌 주의사항
- 검색은 대소문자 무시 처리
- 검색 결과 없을 시 사용자 친화적 메시지 표시
- 기존 기능(로그인, 게시글 작성, 댓글)은 영향 없음

