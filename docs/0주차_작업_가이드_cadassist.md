# 0주차 작업 가이드 — cadassist 환경 구축

> 비전공자(MOON 선생님)용 단계별 가이드
> 목표: "Hello, cadassist" 화면이 진짜 URL로 보이게 만들기
> 예상 소요: 2-3시간 (실제 작업 시간), 2일 정도 여유 두기

---

## 전체 흐름 한눈에

```
1. 계정 생성 (Vercel + Supabase)         ← 선생님이 직접 (10분)
2. GitHub 저장소 만들기                    ← 선생님이 직접 (5분)
3. 학교 도메인 메모                        ← 선생님이 직접 (1분)
4. Mac 환경 점검                           ← 선생님이 직접 (5분)
5. Next.js 프로젝트 만들기                 ← Claude Code (자동)
6. Supabase 프로젝트 만들기                ← 선생님이 직접 (10분)
7. Google OAuth 설정                       ← 선생님 + Claude Code (15분)
8. 환경변수 등록                            ← 선생님 + Claude Code (10분)
9. 첫 배포 (Vercel)                        ← Claude Code 안내, 선생님 클릭 (10분)
10. 로그인 테스트 + admin 등록             ← 선생님 직접 (5분)
```

---

## 단계 1: Vercel 계정 생성 (5분)

1. https://vercel.com 접속
2. 우측 상단 [Sign Up] 클릭
3. **[Continue with GitHub]** 선택 (GitHub 계정 있으니까)
4. GitHub 권한 허용
5. 가입 완료 화면이 보이면 끝

**확인**: 우측 상단에 선생님 GitHub 프로필 사진이 보이면 성공.

---

## 단계 2: Supabase 계정 생성 (5분)

1. https://supabase.com 접속
2. 우측 상단 [Start your project] 또는 [Sign in] → [Sign Up]
3. **[Continue with GitHub]** 선택
4. GitHub 권한 허용
5. Supabase 대시보드가 보이면 성공

**확인**: "Start a new project" 또는 "All projects" 화면이 보임.

---

## 단계 3: GitHub 저장소 만들기 (5분)

1. https://github.com 접속 (로그인된 상태)
2. 우측 상단 **+** 아이콘 → **[New repository]**
3. 입력:
   - Repository name: `cadassist`
   - Description: (선택) "AI-based CAD drawing grading system for Korean technical high schools"
   - **Private** 또는 **Public** 선택 (학술 발표 위해서는 Public 권장 — 코드 공개로 신뢰도 ↑)
   - "Add a README file" **체크하지 마세요** (Claude Code가 만듭니다)
   - "Add .gitignore" **체크하지 마세요**
   - License: 선택 안 함 (나중에 추가 가능)
4. **[Create repository]** 클릭
5. 저장소 URL이 보입니다. 메모해두세요:
   - 예: `https://github.com/선생님계정명/cadassist`
   - SSH 또는 HTTPS 주소도 보임 (Claude Code가 사용)

**확인**: "Quick setup" 페이지에서 git 명령어들이 보임.

---

## 단계 4: 학교 도메인 메모 (1분)

평소 사용하시는 학교 Google 이메일을 봐주세요.

예시:
- `iaemoon@daegu-tech.hs.kr` → 도메인: `daegu-tech.hs.kr`
- `moon@dgis.es.kr` → 도메인: `dgis.es.kr`
- (실제 학교 도메인은 선생님 이메일 기준)

**도메인을 메모장에 적어두세요.** 0주차 7단계에서 씁니다.

---

## 단계 5: Mac 환경 점검 (5분)

터미널에서 다음 명령어를 하나씩 입력하세요.

### 5-1. Node.js 설치 확인

```bash
node --version
```

- v18 이상 숫자 보이면 ✅ OK
- v18 미만이면 업데이트 필요
- "command not found"이면 설치 필요:
  ```bash
  brew install node
  ```
  (Homebrew가 없으면 https://brew.sh 에서 먼저 설치)

### 5-2. git 설치 확인

```bash
git --version
```

- 버전 보이면 ✅ OK
- 없으면: Xcode Command Line Tools 설치 (`xcode-select --install`)

### 5-3. git 사용자 정보 설정 (처음이면)

```bash
git config --global user.name "선생님 이름"
git config --global user.email "github계정 이메일"
```

(GitHub 계정 가입한 이메일을 정확히 써야 합니다)

### 5-4. 작업 폴더 정리

기존 폴더를 보존하면서 새로 시작합니다:

```bash
cd ~/Documents
mv dxf-grading-system dxf-grading-system-old   # 기존 폴더 백업
mkdir cadassist
cd cadassist
pwd
```

`/Users/선생님계정/Documents/cadassist` 가 보이면 성공.

이전 폴더의 자료 파일(.dxf, .md, .json 등)은 나중에 Claude Code가 새 구조로 옮겨줄 거예요. 일단 보존만 해둡니다.

---

## 단계 6: Supabase 프로젝트 만들기 (10분)

### 6-1. 새 프로젝트 생성

1. Supabase 대시보드 → **[New project]**
2. 입력:
   - Organization: 본인 (자동 선택됨)
   - Project name: `cadassist`
   - Database Password: **강한 비밀번호 생성** (옆에 자동 생성 버튼 있음)
     - ⚠️ **비밀번호를 메모장에 안전하게 저장**. 잃어버리면 데이터 잠김.
   - Region: `Northeast Asia (Seoul)` 선택 ← 가장 가까움
   - Pricing Plan: `Free` (기본 선택)
3. **[Create new project]** 클릭
4. 약 2분 기다림 (DB 프로비저닝 중)

### 6-2. API 정보 메모

프로젝트 생성 완료 후:

1. 왼쪽 메뉴 → **⚙️ Project Settings** → **API**
2. 메모장에 복사:
   - **Project URL**: `https://xxxxxxxxxx.supabase.co`
   - **anon public key**: 매우 긴 문자열
   - **service_role key**: ⚠️ 매우 위험, 안전하게 보관 (이건 서버에서만 사용)

이 세 가지 값을 잘 보관하세요. 8단계에서 사용합니다.

---

## 단계 7: Google OAuth 설정 (15분)

이 단계가 가장 복잡합니다. 단계별로 차근차근.

### 7-1. Google Cloud Console 접속

1. https://console.cloud.google.com 접속 (학교 Google 계정으로 로그인)
2. 상단에 "프로젝트 선택" → **[새 프로젝트]**
3. 프로젝트 이름: `cadassist`
4. 위치: 조직 없음 (또는 학교 조직)
5. **[만들기]** 클릭

### 7-2. OAuth 동의 화면 구성

1. 좌측 메뉴 → **API 및 서비스** → **OAuth 동의 화면**
2. User Type: **내부** 선택
   - ⚠️ "내부"는 학교 Google Workspace 사용자만 로그인 가능
   - 학교 도메인 이메일만 받을 거니까 이게 정답
3. **[만들기]**
4. 앱 정보 입력:
   - 앱 이름: `cadassist`
   - 사용자 지원 이메일: 선생님 학교 이메일
   - 앱 로고: (선택, 나중에)
   - 개발자 연락처: 선생님 학교 이메일
5. **[저장 후 계속]**
6. 범위(Scopes): 그대로 **[저장 후 계속]**
7. 요약 화면에서 **[대시보드로 돌아가기]**

### 7-3. OAuth 클라이언트 ID 만들기

1. 좌측 메뉴 → **사용자 인증 정보** (Credentials)
2. 상단 **+ 사용자 인증 정보 만들기** → **OAuth 클라이언트 ID**
3. 입력:
   - 애플리케이션 유형: **웹 애플리케이션**
   - 이름: `cadassist-web`
   - **승인된 자바스크립트 원본**:
     - `http://localhost:3000` (로컬 개발용)
     - `https://cadassist.vercel.app` (배포 후 URL — 일단 가짜로 넣고 나중에 수정)
   - **승인된 리디렉션 URI**:
     - `https://xxxxxxxxxx.supabase.co/auth/v1/callback`
     - (xxxxx 자리에는 단계 6에서 메모한 Supabase URL의 앞부분)
4. **[만들기]**
5. **Client ID** 와 **Client Secret** 이 보임 → 메모장에 복사 (잠시만 보임)

### 7-4. Supabase에 Google 인증 연결

1. Supabase 대시보드 → 왼쪽 메뉴 **Authentication** → **Providers**
2. 목록에서 **Google** 찾기 → 클릭
3. 토글 켜기 (Enabled)
4. 입력:
   - Client ID: 단계 7-3에서 메모한 Client ID 붙여넣기
   - Client Secret: 단계 7-3에서 메모한 Client Secret 붙여넣기
   - Authorized Client IDs: 비워둠
5. **[Save]**

---

## 단계 8: Claude Code 다시 시작 + Next.js 프로젝트 초기화 (20분)

### 8-1. Claude Code 시작

```bash
cd ~/Documents/cadassist
claude
```

### 8-2. 첫 지시

아래 글을 그대로 복사해서 Claude Code에 붙여넣으세요.

```
프로젝트 cadassist를 시작합니다.

저는 비전공자입니다. 모든 단계마다 무엇을 왜 하는지 한국어로 설명하고
저에게 OK를 받은 뒤 다음으로 진행해주세요.

먼저 ~/Documents/dxf-grading-system-old 폴더의 다음 파일들을
현재 폴더(cadassist)로 복사해주세요:

- 4차_작업_지시_프롬프트_v3_cadassist.md  (없으면 v3는 새로 받을 예정)
- 0주차_작업_가이드_cadassist.md  (이 가이드)
- 모범답안1_메타.json
- 기초제도 수행(1) 모범답안.dxf
- 2026 기초제도 수행평가.pdf
- 학생 이미지 18장이 들어있는 폴더

복사한 뒤에는 폴더 구조를 다음과 같이 정리해주세요:

cadassist/
├── docs/        ← .md 문서들
├── samples/     ← 모범답안, 학생 이미지
└── (이후 Next.js가 만들 파일들)

작업 완료 후 폴더 구조를 확인 보고하고
다음 단계로 진행 OK를 요청해주세요.
```

### 8-3. 응답 받은 후 그대로 저(claude.ai)에게 복붙

폴더 정리 끝나면 그 응답을 저에게 보여주세요.

### 8-4. Next.js 초기화 지시 (저와 함께)

폴더 정리 후 다음 지시를 보냅니다:

```
이제 Next.js 14 프로젝트를 초기화해주세요. 옵션은:

- TypeScript: Yes
- ESLint: Yes
- Tailwind CSS: Yes
- src/ 디렉터리 사용: Yes
- App Router: Yes
- import alias: 기본값 (@/*)

설치 후 다음을 추가로 설치해주세요:

- @supabase/supabase-js
- @supabase/ssr  
- @anthropic-ai/sdk
- dxf-parser

설치가 끝나면 npm run dev로 잠깐 실행해서
http://localhost:3000 에서 Next.js 기본 페이지가 보이는지 확인하고
저에게 보고해주세요.
```

---

## 단계 9: 환경변수 + Vercel 배포 (15분)

### 9-1. .env.local 만들기 (Claude Code 안내)

Claude Code에게:

```
.env.local 파일을 만들고 다음 환경변수를 등록해주세요.
저는 비전공자이니, 각 변수가 무엇인지 한국어로 설명도 함께 주석으로 달아주세요.

(저는 실제 값들을 따로 모아두었습니다.)
```

그러면 Claude Code가 빈 양식을 만들어줍니다. 선생님이 직접:

1. `cadassist/.env.local` 파일 열기 (Finder에서 .env.local 클릭, VSCode나 메모장으로)
2. 단계 6에서 메모한 Supabase 값들 입력
3. 단계 4에서 메모한 학교 도메인 입력
4. (Anthropic 키는 아직 없으면 나중에 — 1, 2주차는 시뮬레이션 모드)
5. 저장

### 9-2. .gitignore 확인

`.env.local`이 GitHub에 올라가면 안 됩니다 (API 키 노출). Claude Code에게:

```
.gitignore에 .env.local과 .env가 포함되어 있는지 확인하고
없으면 추가해주세요.
```

### 9-3. GitHub에 첫 푸시

```
GitHub 저장소(https://github.com/선생님계정/cadassist)에
첫 푸시를 진행해주세요. 명령어를 하나씩 보여주고 제가 OK 하면 실행해주세요.
```

Claude Code가 `git init` → `git add` → `git commit` → `git remote add` → `git push` 순서대로 안내합니다.

### 9-4. Vercel에 프로젝트 연결

1. https://vercel.com/dashboard → **[Add New]** → **[Project]**
2. **Import Git Repository** → `cadassist` 찾기 → **[Import]**
3. Configure Project:
   - Framework Preset: **Next.js** (자동 감지)
   - Root Directory: 기본값
   - Build Settings: 기본값
4. **Environment Variables**: 단계 9-1의 변수들을 하나씩 추가
   - 이름과 값을 정확히 복사
5. **[Deploy]** 클릭
6. 2-3분 기다림
7. 성공 시 URL 표시: 예 `cadassist.vercel.app`

### 9-5. Google OAuth URL 업데이트

배포 URL이 확정됐으니 Google Cloud Console로 돌아가서:

1. 사용자 인증 정보 → OAuth 클라이언트 ID 클릭
2. **승인된 자바스크립트 원본**에 실제 Vercel URL 추가
   - 예: `https://cadassist.vercel.app`
3. **저장**

---

## 단계 10: 로그인 테스트 + 첫 admin 등록 (5분)

### 10-1. 로그인 테스트

(여기까지 오면 로그인 화면이 만들어졌을 거예요. 1주차 첫 작업이 이것)

1. Vercel URL 접속
2. "Sign in with Google" 클릭
3. 학교 Google 계정 선택
4. 권한 허용
5. 로그인 후 페이지가 보이면 성공

### 10-2. 첫 admin 등록

선생님이 처음 로그인한 후:

1. Supabase 대시보드 → **Authentication** → **Users**
2. 본인 이메일 찾아서 **UID** 복사 (긴 문자열)
3. Supabase → **SQL Editor** → **New query**
4. 입력:
   ```sql
   insert into admins (user_id, note) 
   values ('붙여넣은-UID', '기초제도 담당, MOON');
   ```
5. **[Run]**

이제 선생님은 교사 권한.

---

## 단계 11: 0주차 마무리 보고

Claude Code에게:

```
0주차 작업이 모두 끝났습니다. 다음을 README.md에 기록하고
1주차로 넘어갈 준비를 해주세요:

1. 0주차 달성 항목
2. 현재 상태 (URL, DB 연결, 인증 작동 여부)
3. 1주차 첫 작업으로 무엇을 할지 계획
4. 다음 작업 시작 시 첫 명령어
```

이걸로 0주차 끝!

---

## 막혔을 때 대처법

### 상황 1: GitHub git push 시 인증 에러
- GitHub Personal Access Token이 필요할 수 있습니다.
- https://github.com/settings/tokens → Generate new token → repo 권한
- 토큰을 비밀번호 대신 사용

### 상황 2: Vercel 배포 실패
- 빌드 로그를 캡처해서 Claude Code에게 보여주세요.

### 상황 3: Google 로그인 시 "오류: 이 앱은 허용되지 않습니다"
- Google Cloud Console → OAuth 동의 화면이 "내부"인지 확인
- 또는 학교 Workspace 관리자에게 외부 앱 허용 문의

### 상황 4: Supabase 비밀번호 잃어버림
- Supabase 대시보드 → Settings → Database → Reset password
- 환경변수 다시 등록 필요

---

## 0주차 체크리스트

다음에 모두 ✅ 표시되면 1주차 진입 OK.

- [ ] Vercel 계정 생성 + GitHub 연결
- [ ] Supabase 계정 생성 + cadassist 프로젝트 생성
- [ ] GitHub 저장소 `cadassist` 생성
- [ ] 학교 Google 도메인 메모
- [ ] Mac에 Node.js 18+ / git 설치 확인
- [ ] Google Cloud Console에서 OAuth 클라이언트 발급
- [ ] Supabase Auth에 Google Provider 연결
- [ ] Next.js 프로젝트 초기화 (Claude Code)
- [ ] Supabase·Anthropic·dxf-parser 패키지 설치
- [ ] .env.local 환경변수 설정
- [ ] .gitignore에 .env.local 추가 확인
- [ ] GitHub 첫 푸시 성공
- [ ] Vercel 자동 배포 + URL 확인
- [ ] Google 로그인 테스트 성공
- [ ] Supabase admins 테이블에 본인 등록

---

## 마지막 한마디

0주차는 **선생님이 가장 많이 클릭해야 하는 주차**입니다. 1주차부터는 Claude Code가 대부분 일을 합니다. 0주차만 잘 넘기시면 그 다음은 훨씬 부드러워져요.

막힐 때마다 화면을 캡처해서 저(claude.ai)에게 보여주세요. 단계별로 함께 풀어가겠습니다.
