# 📖 우리 아이 일기장 — 프로젝트 매뉴얼

가족 전용 비공개 전자책(플립북) 웹사이트입니다. 아이의 성장일기 PDF를 이미지로 변환해 올리면, 책장에서 선택해 플립북처럼 넘겨볼 수 있습니다.

---

## 1. 전체 구조 한눈에 보기
[일반 사용자] [관리자]
index.html (entry, 버튼 2개)
├─ 📖 사진 보러가기 ├─ ⚙️ 관리자 모드
│ ↓ │ ↓
│ children.html (아이 선택) admin-login.html (이메일/비번 로그인)
│ ↓ │ ↓
│ shelf.html (책장, 권수별 표지) admin.html (관리자 전용 기능)
│ ↓ ├─ 책 페이지 스캔
│ viewer.html (플립북 뷰어) ├─ 아이 관리 (프로필/숨기기)
│ └─ 책 표지 관리 (업로드/수정)

### 역할 분담

| 서비스 | 역할 |
|---|---|
| **GitHub Pages** | 웹사이트 코드(html/js) 호스팅 (무료) |
| **Firebase Firestore** | 아이 정보, 권수, 페이지 수 등 "데이터" 저장 |
| **Firebase Authentication** | 관리자 로그인 기능 |
| **Cloudflare R2** | 사진, 음악 등 "대용량 파일" 저장소 |
| **Cloudflare Worker** | R2에 파일을 업로드/목록조회 하도록 중계하는 서버 코드 |

---

## 2. 필요한 사이트 가입 목록

| 사이트 | 용도 | 링크 |
|---|---|---|
| GitHub | 코드 저장 및 웹사이트 호스팅 | github.com |
| Firebase | 데이터베이스 + 로그인 기능 | console.firebase.google.com |
| Cloudflare | 사진/음악 저장소(R2) + 업로드 서버(Worker) | dash.cloudflare.com |

---

## 3. 처음부터 따라하기 (Step by Step)

### STEP 1. GitHub 저장소 만들기

1. github.com 가입 및 로그인
2. 우측 상단 `+` → `New repository`
3. Repository name 입력 (예: `my-kids-diary`)
4. **Public**으로 생성
5. `Settings` → `Pages` → Source: `Deploy from a branch`, Branch: `main` / `(root)` 선택 → Save
6. 발급된 주소 확인: `https://[내아이디].github.io/my-kids-diary/`

### STEP 2. Firebase 프로젝트 만들기

1. console.firebase.google.com 접속 → 로그인
2. `프로젝트 추가` → 이름 입력 (예: `my-kids-diary`) → 생성
3. 왼쪽 메뉴 → `Authentication` → `시작하기` → `이메일/비밀번호` 활성화
4. `Authentication` → `Users` 탭 → `사용자 추가` → 관리자 이메일/비밀번호 등록
5. 왼쪽 메뉴 → `Firestore Database` → `데이터베이스 만들기` → 위치: `asia-northeast3(서울)` → 테스트 모드로 시작
6. 왼쪽 메뉴 → `프로젝트 설정`(⚙️) → `일반` → `내 앱` → 웹 앱(`</>`) 추가 → 아래 형태의 설정값 복사해두기

```javascript
const firebaseConfig = {
  apiKey: "여기에 본인 값",
  authDomain: "여기에 본인 값",
  projectId: "여기에 본인 값",
  storageBucket: "여기에 본인 값",
  messagingSenderId: "여기에 본인 값",
  appId: "여기에 본인 값"
};

⚠️ 이 값은 모든 html 파일(index.html, shelf.html, viewer.html, admin.html, admin-login.html)에 동일하게 들어갑니다.

###STEP 3. Firestore에 아이 데이터 등록

Firestore Database → 컬렉션 시작 → 컬렉션 ID: children
문서 ID: child01 (직접 입력)
필드 추가:
name (string) : 예) "첫째 아들"
bookCount (number) : 예) 19
avatar (string) : 처음엔 빈 값
pageCounts (array) : 처음엔 빈 배열 []
STEP 4. Cloudflare R2 저장소 만들기
dash.cloudflare.com 가입 → 로그인
왼쪽 메뉴 → R2 → 결제 정보(신용카드) 등록 (무료 한도 10GB, 초과 전까지 과금 없음)
Create bucket → 이름 입력 (예: my-kids-diary)
버킷 → Settings → Public Development URL → Enable
발급된 공개 주소 확인 (예: https://pub-xxxxxxxxxxxx.r2.dev)
STEP 5. Cloudflare Worker 만들기 (파일 업로드/목록조회용 서버)
Cloudflare 대시보드 → Workers & Pages → Create Worker
아래 코드를 전체 붙여넣기

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const corsHeaders = {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, PUT, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type',
    };

    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: corsHeaders });
    }

    // 폴더 안의 파일 목록 조회 (뷰어, 표지 목록용)
    if (request.method === 'GET' && url.pathname === '/list') {
      const prefix = url.searchParams.get('prefix');
      const listed = await env.MY_BUCKET.list({ prefix: prefix });
      const fileNames = listed.objects
        .map(obj => obj.key.replace(prefix, ''))
        .filter(name => name.length > 0)
        .sort((a, b) => a.localeCompare(b, undefined, { numeric: true, sensitivity: 'base' }));

      return new Response(JSON.stringify(fileNames), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' }
      });
    }

    // 파일 업로드 (관리자 페이지용)
    if (request.method === 'PUT') {
      const key = url.searchParams.get('key');
      const body = await request.arrayBuffer();
      await env.MY_BUCKET.put(key, body);
      return new Response('업로드 완료', { status: 200, headers: corsHeaders });
    }

    return new Response('허용되지 않는 요청', { status: 405, headers: corsHeaders });
  }
}

### STEP 4. R2 폴더/파일명 규칙

버킷 루트
 └─ Pages/
     ├─ child01/
     │    ├─ profile.jpg                     ← 아이 프로필 사진 (jpg 고정)
     │    ├─ vol01/
     │    │    └─ (사진 파일들, png/jpg 자유, 파일명 자유)
     │    ├─ vol02/
     │    ├─ vol01_bgm.mp3                    ← 1권 배경음악
     │    └─ covers/
     │         ├─ bookcover01.jpg             ← 1권 표지
     │         └─ bookcover02.jpg             ← 2권 표지
     └─ child02/
          └─ (동일 구조)

"💡 본문 사진(vol01 폴더 안)은 파일명이 자유롭습니다. Worker의 "목록 조회" 기능이 폴더 안의 모든 파일을 가져와 이름 순서(숫자 포함 자연 정렬)로 보여주기 때문에, 스마트폰에서 찍은 날짜/시간 형식 파일명(20261205_102533.jpg)을 그대로 올려도 촬영 순서대로 자동 정렬됩니다."

### STEP 5. 코드 파일 올리는 방법 (GitHub)
회사/공용 PC에서 로컬 저장(DRM 등) 문제가 있다면, 아래처럼 GitHub 웹 화면에서 직접 작성/수정합니다.

새 파일 만들기: 저장소 화면 → Add file → Create new file → 파일명 입력(index.html 등) → 코드 붙여넣기 → Commit changes
파일 수정하기: 해당 파일 클릭 → 연필(✏️) 아이콘 → 수정 → Commit changes
이미지/음악 업로드: 저장소 화면 → Add file → Upload files (단, 대용량 사진/음악은 GitHub가 아니라 R2에 올립니다)

### STEP 6. 파일 구성 및 역할
파일명
역할
로그인 필요
index.html
진입 화면 (사진 보러가기 / 관리자 모드 버튼)
❌
children.html
아이 선택 화면
❌
shelf.html
책장 (아이별 권수만큼 표지 표시)
❌
viewer.html
플립북 뷰어 (페이지 넘기기, BGM)
❌
admin-login.html
관리자 로그인 폼
-
admin.html
관리자 기능 (페이지 스캔/아이 관리/표지 관리)
✅


### STEP 7. 자주 겪는 문제 체크리스트
증상
확인할 것
"불러오는 중"에서 멈춤
F12 → Console 탭에서 빨간 오류 메시지 확인 (대부분 코드 문법 오류)
이미지/음악이 안 보임
① R2 Public URL이 Enabled 상태인지 ② 파일 경로/이름이 코드와 일치하는지 ③ 브라우저 캐시(강제새로고침 Ctrl+Shift+R)
로그인 안 됨
Authentication에서 이메일/비밀번호 방식이 Enabled인지, Authorized domains에 GitHub Pages 주소가 등록되어 있는지
업로드 시 CORS 오류
Worker 코드에 OPTIONS 처리와 CORS 헤더가 모든 응답에 포함되어 있는지, Deploy를 눌렀는지
회사 PC에서 사진/업로드 테스트 안 됨
회사망에서 R2/Worker 도메인이 차단된 경우가 많음 → 개인 PC/휴대폰으로 테스트


### STEP 8. 보안 관련 주의사항
Firestore, Storage 보안 규칙은 **테스트 모드(만료일 있음)**로 시작했습니다. 만료일 전에 아래처럼 "로그인한 사용자만 접근 가능"으로 변경해야 합니다.

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}

Cloudflare R2의 Public Development URL은 URL을 아는 사람은 누구나 접근 가능합니다. 실제 아이 사진 운영 시에는 접근 제어를 추가로 고려해야 합니다.
### STEP 9. 다음에 추가하면 좋은 기능 (TODO)

음악(BGM) 파일 업로드 및 재생 테스트

아이 프로필 사진도 "목록 조회 + 캐시 방지" 방식으로 통일

책 표지 업로드 후 목록 자동 새로고침

Firestore/Storage 보안 규칙 영구 적용





---

## 사용 방법

1. GitHub 저장소 메인 화면 → `README.md` 파일 클릭 → 연필(✏️) 아이콘
2. 기존 내용을 지우고 위 내용 전체를 복사해서 붙여넣기
3. `Commit changes`

이렇게 하면 저장소 메인 화면에 자동으로 이 매뉴얼이 보이게 됩니다. 민감한 실제 값(API 키, Worker 주소 등)은 "예시"로만 표시해뒀으니, 필요하시면 총명님만 보는 별도 메모장에 실제 값을 따로 기록해두시는 걸 추천드려요. 확인해보시고 수정하고 싶은 부분 있으면 알려주세요 😊




