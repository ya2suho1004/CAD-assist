# 4차 작업 지시 프롬프트 v3 — cadassist

> **MOON (이재문) — 대구공업고등학교 학교발전부**
> **AI융합교육대학원 연구 프로젝트 4차 작업**
> v1: 초안 / v2: 실제 자료 반영 / **v3: 풀스택 웹 서비스로 재설계**
> 갱신일: 2026-05-27

---

## 0. v2 대비 변경 요약

| 항목 | v2 (Apps Script) | v3 (cadassist 풀스택) |
|---|---|---|
| 아키텍처 | Google Apps Script + Sheets | **Next.js + Vercel + Supabase** |
| 언어 | JavaScript (Apps Script 변형) | **TypeScript** |
| 데이터 저장 | Google Sheets | **PostgreSQL (Supabase)** |
| 파일 저장 | Google Drive | **Supabase Storage** |
| 인증 | (단순 본인 입력) | **Google OAuth + 학교 도메인 제한** |
| 권한 구분 | (URL 파라미터) | **`admins` 테이블 + Row Level Security** |
| 배포 | Apps Script 편집기 복붙 | **`git push` 자동 배포** |
| 학술적 격상 | "Google 매크로" 인상 | **"풀스택 AI 채점 서비스"** |

---

## 1. 시스템 정의 및 설계원리 매핑

### 1.1 한 줄 정의
대구공업고등학교 기초제도·기계제도 수행평가에서 학생이 제출한 DXF 도면을 표준 채점 기준표 기반 AI(Claude Vision)로 자동 채점하고, 교사가 검토·조정할 수 있도록 하는 **풀스택 웹 서비스**.

### 1.2 8가지 설계원리 매핑
| 설계원리 | 본 시스템에서의 구현 |
|---|---|
| 5. 개별화 피드백 원리 | 학생별 답안 1:1 분석, 5개 영역 + 8개 감점 항목별 코멘트 |
| 6. 교사 수업 보조 원리 | 30명분 채점 자동화 + 교사 수동 조정 UI + 통계 대시보드 |
| 7. 실습 안전 중심 설계 원리 | 기계제도 KS 표준 (레이어·선 종류·치수기입) 준수 평가 |
| 8. AI 윤리 및 검증 원리 | **학교 SSO 통합 인증**, 표준 채점표 기반 검증, AI 신뢰도 자동 평가, 교사 검토 큐 |

---

## 2. 기술 스택

### 2.1 프론트엔드
- **Next.js 14+ (App Router)** — React 기반, Vercel 표준
- **TypeScript** — 타입 안정성
- **Tailwind CSS** — 스타일링 (기존 시스템과 동일 디자인 언어)
- **shadcn/ui** — 컴포넌트 라이브러리
- **dxf-parser** (npm) — 클라이언트에서 DXF → JSON 파싱
- **자체 SVG 렌더러** — DXF 엔티티 → SVG 미리보기

### 2.2 백엔드 (Next.js API Routes)
- **Vercel Serverless Functions** (Node.js 런타임)
- **@anthropic-ai/sdk** — Claude API 호출
- **@supabase/supabase-js** — DB·Storage 접근

### 2.3 데이터 인프라
- **Supabase (PostgreSQL)** — 모든 데이터 저장
- **Supabase Storage** — 도면 파일(.dxf, .dwg, .png) 저장
- **Supabase Auth (Google Provider)** — 학교 Google 계정 로그인

### 2.4 배포·CI
- **GitHub** — 코드 저장소
- **Vercel** — 자동 빌드·배포 (GitHub push 시)

### 2.5 AI 모델
- **Claude Sonnet 4.6** (`claude-sonnet-4-6`) — Vision + JSON 분석
- 시뮬레이션 모드 별도 구축 (API 비용 절감)

---

## 3. 표준 채점 기준표 (v2와 동일)

### 3.1 5개 평가 영역 (총 100점)
| 영역 코드 | 평가 영역 | 배점 | AI 채점 방법 |
|---|---|---|---|
| A | 형상 작도 정확성 | 35 | Claude Vision + 좌표·반지름 매칭 |
| B | 치수기입 | 25 | DIMENSION 개수·값·위치 비교 |
| C | CAD 명령 활용 | 15 | 레이어 다양성·엔티티 종류 |
| D | 선 표현 및 정리 | 15 | 레이어별 분포 일치 + Vision |
| E | 작업 시간 | 10 | 제출 timestamp 자동 |

### 3.2 8개 감점 항목 (v2와 동일)
F1 형상 오류 / F2 선·중심선 / F3 치수 누락(개당 -2) / F4 치수 위치(개당 -1) / F5 불필요한 선 / F6 미완성 / F7 파일명 / F8 시간 초과

### 3.3 채점 알고리즘
v2 동일. AI는 영역별 충족도 + F1/F2/F6 감점만 판단. 나머지 감점은 시스템이 자동 검출.

---

## 4. Supabase 데이터베이스 스키마

### 4.1 `profiles` — 사용자 메타데이터
```sql
create table public.profiles (
  id uuid references auth.users on delete cascade primary key,
  email text not null unique,
  full_name text,
  student_class text,        -- 학반 (예: "1-4")
  student_number text,       -- 번호 (예: "01")
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
```
- Google 로그인 시 자동 생성 (트리거)
- 학번·학반은 첫 접속 시 입력

### 4.2 `admins` — 교사 명단
```sql
create table public.admins (
  user_id uuid references auth.users on delete cascade primary key,
  granted_at timestamptz default now(),
  granted_by uuid references auth.users,
  note text                  -- 예: "기초제도 담당, 이재문"
);
```
- 이 테이블에 `user_id`가 있으면 교사. 없으면 학생.
- 첫 교사 등록은 Supabase 콘솔에서 직접 INSERT
- 이후 다른 교사는 첫 교사가 등록

### 4.3 `assignments` — 과제
```sql
create table public.assignments (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  subject text not null check (subject in ('기초제도', '기계제도')),
  exam_round text,           -- "수행1", "수행2"
  description text,
  reference_dxf_path text,   -- Storage: "assignments/{id}/reference.dxf"
  reference_dwg_path text,
  reference_image_path text, -- 미리보기 PNG
  reference_meta jsonb,      -- 파싱된 메타데이터
  area_weights jsonb default '{"A":35,"B":25,"C":15,"D":15,"E":10}'::jsonb,
  time_limit_min integer default 45,
  max_score integer default 100,
  is_active boolean default true,
  due_at timestamptz,
  created_at timestamptz default now(),
  created_by uuid references auth.users
);
```

### 4.4 `submissions` — 학생 답안
```sql
create table public.submissions (
  id uuid primary key default gen_random_uuid(),
  assignment_id uuid references public.assignments not null,
  user_id uuid references auth.users not null,
  -- 학생 정보 스냅샷 (profile 변경에 영향 받지 않게)
  student_class text,
  student_number text,
  student_name text,
  file_name text,
  started_at timestamptz,
  submitted_at timestamptz default now(),
  duration_min numeric,
  -- 파일
  dxf_path text,
  dwg_path text,
  image_path text,
  meta jsonb,
  -- 채점 결과
  total_score numeric,
  area_scores jsonb,          -- {"A":33, "B":22, "C":15, "D":14, "E":10}
  deductions jsonb,           -- [{"code":"F3", "amount":-4, "reason":"..."}, ...]
  feedback text,
  status text default 'pending' check (status in ('pending','grading','graded','needs_review','finalized')),
  ai_confidence numeric,
  teacher_adjusted_score numeric,
  teacher_comment text,
  unique (assignment_id, user_id)  -- 학생당 과제 1회 제출
);
```

### 4.5 `area_evaluations` — 영역별 평가 상세
```sql
create table public.area_evaluations (
  id uuid primary key default gen_random_uuid(),
  submission_id uuid references public.submissions on delete cascade not null,
  area_code text check (area_code in ('A','B','C','D','E')),
  area_name text,
  max_score integer,
  ai_satisfaction numeric,    -- 0.0 ~ 1.0
  ai_score numeric,
  ai_comment text,
  teacher_adjusted_score numeric,
  teacher_comment text
);
```

### 4.6 Row Level Security (RLS) 정책

```sql
-- profiles: 본인만 읽고 수정, admin은 모두 읽기
alter table profiles enable row level security;
create policy "own profile" on profiles for select using (auth.uid() = id);
create policy "admins read all profiles" on profiles for select using (
  exists (select 1 from admins where user_id = auth.uid())
);
create policy "own profile update" on profiles for update using (auth.uid() = id);

-- assignments: 모든 인증 사용자 읽기, admin만 쓰기
alter table assignments enable row level security;
create policy "anyone authed read assignments" on assignments for select using (
  auth.role() = 'authenticated'
);
create policy "admin write assignments" on assignments for all using (
  exists (select 1 from admins where user_id = auth.uid())
);

-- submissions: 본인+admin 읽기, 본인만 INSERT, admin만 UPDATE
alter table submissions enable row level security;
create policy "own submission read" on submissions for select using (auth.uid() = user_id);
create policy "admin read all submissions" on submissions for select using (
  exists (select 1 from admins where user_id = auth.uid())
);
create policy "own submission insert" on submissions for insert with check (auth.uid() = user_id);
create policy "admin update submissions" on submissions for update using (
  exists (select 1 from admins where user_id = auth.uid())
);

-- area_evaluations: 같은 패턴
alter table area_evaluations enable row level security;
create policy "own area eval read" on area_evaluations for select using (
  exists (select 1 from submissions s where s.id = submission_id and s.user_id = auth.uid())
);
create policy "admin area eval all" on area_evaluations for all using (
  exists (select 1 from admins where user_id = auth.uid())
);
```

### 4.7 Storage 버킷
- **`assignments`** (비공개) — 모범답안
  - 경로: `{assignment_id}/reference.dxf`, `.dwg`, `.png`
  - 정책: 모든 인증 사용자 읽기, admin만 쓰기
- **`submissions`** (비공개) — 학생 답안
  - 경로: `{user_id}/{assignment_id}/answer.dxf`, `.dwg`, `.png`
  - 정책: 본인만 쓰기, 본인+admin 읽기

---

## 5. 인증 흐름 (Google OAuth + 학교 도메인)

### 5.1 학교 Workspace 도메인 제한
Google OAuth `hosted_domain` 옵션으로 학교 도메인 이메일만 로그인 허용.
- 도메인 예: `daegu-tech.hs.kr` (0주차에 확정)
- Supabase Auth 설정에서 외부 도메인 차단

### 5.2 권한 분기
로그인 직후:
1. `profiles`에 레코드 없으면 → 생성 + 학번/학반 입력 페이지
2. `admins`에 `user_id`가 있으면 → 교사 (`/teacher` 라우트)
3. 아니면 → 학생 (`/assignments` 라우트)

### 5.3 첫 admin 등록 (수동)
0주차 마지막에 Supabase 콘솔에서:
```sql
insert into admins (user_id, note) values
  ('이재문-uuid-여기-붙여넣기', '기초제도 담당, MOON');
```
이재문 선생님의 uuid는 본인이 처음 로그인한 후 `auth.users`에서 확인.

---

## 6. 페이지 구조 (Next.js App Router)

```
src/app/
├── page.tsx                    # 랜딩 (로그인 안내)
├── login/page.tsx              # Google 로그인
├── (student)/
│   ├── layout.tsx              # 학생 인증 + 학번 등록 확인
│   ├── assignments/
│   │   ├── page.tsx            # 과제 목록
│   │   └── [id]/
│   │       ├── page.tsx        # 답안 제출
│   │       └── result/page.tsx # 결과 조회
│   └── profile/page.tsx        # 학번·학반 입력 (첫 로그인)
├── (teacher)/
│   ├── layout.tsx              # 관리자 권한 체크
│   └── teacher/
│       ├── page.tsx            # 대시보드
│       ├── assignments/
│       │   ├── page.tsx        # 과제 목록 + 새 과제 만들기
│       │   ├── new/page.tsx    # 과제 만들기
│       │   └── [id]/
│       │       ├── page.tsx    # 과제 상세 + 제출 현황
│       │       └── edit/page.tsx
│       └── submissions/
│           └── [id]/page.tsx   # 채점 상세 + 수동 조정
├── api/
│   ├── upload/route.ts         # DXF 파일 업로드
│   ├── grade/route.ts          # 채점 트리거 (Anthropic)
│   └── dxf/parse/route.ts      # 서버측 DXF 메타 추출 (백업)
└── components/
    ├── DxfPreview.tsx          # DXF → SVG 미리보기
    ├── AssignmentCard.tsx
    └── ...
```

---

## 7. 채점 흐름 (상세 시퀀스)

```
[학생] 로그인 → 과제 페이지 진입 → started_at 자동 기록
   ↓
[학생] .dxf + .dwg 업로드
   ↓
[브라우저] dxf-parser로 .dxf 파싱 → JSON
   ↓
[브라우저] SVG 렌더링 → PNG 변환 (canvas)
   ↓
[브라우저 → /api/upload] FormData 전송
   ↓
[서버] Supabase Storage에 파일 업로드 (RLS 확인)
   ↓
[서버] submissions 테이블에 'pending' INSERT
   ↓
[서버 → /api/grade] 채점 트리거
   ↓
[서버] 자동 감점 검출 (F3, F4, F5, F7, F8)
   ↓
[서버] Anthropic SDK로 Claude API 호출
   - 시스템 프롬프트 + 모범답안 이미지·메타 + 학생 답안 이미지·메타 + 자동 감점 정보
   ↓
[서버] 응답 파싱 → submissions, area_evaluations UPDATE
   ↓
[서버] status = 'graded' 또는 'needs_review'
   ↓
[학생] result 페이지에서 점수 확인
```

---

## 8. Claude API 호출 명세

### 8.1 시스템 프롬프트 (v2와 동일)
v2의 시스템 프롬프트 그대로 사용. 5개 영역 + F1/F2/F6 감점만 AI가 판단.

### 8.2 호출 방식 (Anthropic SDK)
```typescript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

const response = await client.messages.create({
  model: 'claude-sonnet-4-6',
  max_tokens: 2000,
  system: GRADING_SYSTEM_PROMPT,
  messages: [{
    role: 'user',
    content: [
      { type: 'text', text: '[교사 모범답안 도면]' },
      { type: 'image', source: { type: 'base64', media_type: 'image/png', data: refImage } },
      { type: 'text', text: '[모범답안 메타]\n' + JSON.stringify(refMeta) },
      { type: 'text', text: '\n[학생 답안 도면]' },
      { type: 'image', source: { type: 'base64', media_type: 'image/png', data: stuImage } },
      { type: 'text', text: '[학생 답안 메타]\n' + JSON.stringify(stuMeta) },
      { type: 'text', text: '\n[자동 검출 감점]\n' + JSON.stringify(autoDeductions) },
      { type: 'text', text: '\n위 정보를 바탕으로 채점하고 JSON으로만 응답하세요.' }
    ]
  }]
});
```

### 8.3 시뮬레이션 모드
환경변수 `USE_SIMULATION=true` 일 때 Claude 호출 대신 가짜 응답 반환.
- 발표·시연·로컬 테스트 시 API 비용 0
- 가짜 응답에는 약간의 랜덤성 추가 (실제처럼 보이게)

---

## 9. 환경변수 목록

`.env.local` (Mac 로컬 개발) + Vercel 환경변수 (운영):

| 변수명 | 용도 | 어디서 얻나 |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 프로젝트 URL | Supabase 콘솔 → Settings → API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase 공개 키 (브라우저용) | 동일 |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase 관리자 키 (서버 전용, RLS 우회) | 동일 |
| `ANTHROPIC_API_KEY` | Claude API 키 | console.anthropic.com |
| `GOOGLE_OAUTH_HOSTED_DOMAIN` | 학교 도메인 (예: `daegu-tech.hs.kr`) | 0주차에 확인 |
| `USE_SIMULATION` | 시뮬레이션 모드 ON/OFF | `true`/`false` |

⚠️ `NEXT_PUBLIC_` 접두사가 있는 것만 브라우저에 노출됨. 나머지는 서버 전용.

---

## 10. 회귀 테스트 시나리오 (v2 동일 + 학생 18명 실데이터 추가)

### TS-01 ~ TS-06: v2와 동일
모범답안 자체 / 치수 누락 / 중심선 누락 / 부분 미완성 / 파일명·시간 오류 / 손상 파일

### TS-07: 실제 학생 18명 답안 (3주차 추가)
- `samples/(1-4) 전체학생 이미지 파일/` 안의 학생 답안 18개
- AI 채점 vs 교사 실제 채점 점수 비교
- 평균 오차, 표준편차, 일치율 측정
- **학술적 결과**: AI 채점의 신뢰도 정량적 검증

---

## 11. 개발 단계 (3-4주, 0주차 추가)

### 0주차: 환경 구축 (이번 주, 약 2일)
- [ ] GitHub 저장소 생성 (`cadassist`)
- [ ] Vercel·Supabase 계정 생성 + 프로젝트 생성
- [ ] Next.js 프로젝트 초기화 (`create-next-app`)
- [ ] Supabase·Tailwind·shadcn/ui 설치
- [ ] Google OAuth 설정 (Google Cloud Console)
- [ ] Supabase Auth에 Google Provider 연결 + 도메인 제한
- [ ] 환경변수 설정 (Mac 로컬 + Vercel)
- [ ] 빈 페이지 첫 배포 (`Hello, cadassist`)
- [ ] 로그인 화면 + 첫 로그인 테스트 (선생님 본인 계정)
- [ ] 첫 admin 등록
- **마일스톤**: 선생님 계정으로 로그인까지 가능한 빈 페이지가 진짜 URL로 보임

### 1주차: DB 스키마 + 교사 페이지
- [ ] Supabase 마이그레이션 (테이블 + RLS + Storage 버킷)
- [ ] profiles 자동 생성 트리거
- [ ] 학번 입력 페이지 (학생 첫 로그인 시)
- [ ] 교사 대시보드 골격
- [ ] 과제 만들기 페이지 (DXF 업로드·미리보기·메타 추출)
- [ ] 영역별 가중치 조정 UI
- [ ] 클라이언트 DXF 파서 + SVG 렌더러 컴포넌트
- **마일스톤**: 교사가 수행1 과제를 등록할 수 있음

### 2주차: 학생 페이지 + 채점 엔진 (시뮬레이션)
- [ ] 학생 과제 목록·상세 페이지
- [ ] 답안 제출 페이지 (DXF/DWG 업로드, 진행 표시)
- [ ] 자동 감점 검출 함수 (F3, F4, F5, F7, F8)
- [ ] 시뮬레이션 모드 채점 API (`/api/grade`)
- [ ] 결과 조회 페이지 (영역별 점수, 감점 내역, 피드백)
- **마일스톤**: 학생이 답안 제출 시 (시뮬레이션) 점수 나옴

### 3주차: 실제 Claude API + 교사 검토 + 시연 준비
- [ ] Anthropic SDK 통합
- [ ] 교사 채점 상세 페이지 (수동 조정)
- [ ] AI 신뢰도 기반 검토 큐
- [ ] TS-01 ~ TS-07 회귀 테스트 실행
- [ ] 18명 실데이터로 채점 정확도 측정
- [ ] 시연 시나리오 3가지 + 발표용 README
- **마일스톤**: 실제 채점 + 발표 가능

---

## 12. 알려진 한계 + 향후 확장

### 한계 (v2 동일)
- DWG 직접 파싱 불가 → DXF 병행 저장 안내 필수
- AI Vision은 도면 회전·이동에 민감
- AutoCAD 외 CAD에서 만든 DXF의 레이어 명명 차이

### 향후 확장
- AI 학습 에이전트(`index.html`)와 단일 도메인 통합
- 학기별 누적 통계 + 학생 성장 추이
- 자가진단 모드 (제출 전 셀프 채점)
- 도면 자동 정렬 (좌표계 보정)

---

## 13. Claude Code 위임 시 추가 지시

1. **모든 코드는 TypeScript**. JavaScript 안 됨.
2. **shadcn/ui 컴포넌트 우선 사용** — 커스텀 UI는 필요할 때만.
3. **Supabase Row Level Security를 처음부터 enable** — 나중에 추가하면 권한 오류 디버깅이 지옥.
4. **시뮬레이션 모드를 2주차에 먼저 완성** — 3주차에 실제 API 붙임.
5. **에러 처리는 사용자 친화적 한국어 메시지** — "FileUploadError" 같은 영문 직역 안 됨.
6. **각 주차 끝에 사용자(MOON)에게 보고하고 승인 받기**.
7. **0주차는 별도 가이드(`0주차_작업_가이드_cadassist.md`) 참조** — 계정 생성·환경 구축 단계별 절차.
8. **모든 텍스트 UI는 한국어** — 코드 주석도 한국어로 풍부히.

---

**문의·수정 사항은 작성자(MOON)와 사전 협의 후 본 문서를 갱신할 것.**
