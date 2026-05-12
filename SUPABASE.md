# SUPABASE.md — Supabase 연결 가이드

이 앱은 Supabase를 통해 이메일 인증과 데이터 저장을 처리합니다.

---

## 1. API 키 확인

Supabase 대시보드 → 프로젝트 선택 → **Project Settings → API**

| 항목 | 설명 |
|---|---|
| **Project URL** | `https://<프로젝트ID>.supabase.co` 형식 |
| **anon public key** | `eyJ...` 형식의 JWT 토큰 (클라이언트에 노출 가능한 공개 키) |

---

## 2. 데이터베이스 테이블 생성

대시보드 → **SQL Editor → New query** → 아래 SQL 붙여넣기 후 실행

```sql
create table todos (
  id         bigint generated always as identity primary key,
  user_id    uuid references auth.users not null,
  text       text not null,
  done       boolean default false,
  priority   text default 'medium' check (priority in ('high', 'medium', 'low')),
  sort_order integer default 0,
  created_at timestamptz default now()
);

-- 사용자별 데이터 격리 (RLS)
alter table todos enable row level security;

create policy "사용자별 todo 격리" on todos
  for all
  using  (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```

### Run 실행 시 팝업 선택

쿼리 실행 시 아래 팝업이 뜰 수 있습니다:

> **"Ensure that these are intentional before executing this query"**
> - `Run without RLS`
> - `Run and enable RLS` ← **이것을 선택**

**반드시 `Run and enable RLS`를 선택해야 합니다.**
RLS(Row Level Security)가 활성화되어야 사용자별 데이터 격리 정책이 적용됩니다.
`Run without RLS`를 선택하면 모든 사용자가 서로의 할일을 조회·수정·삭제할 수 있게 됩니다.

---

## 3. index.html에 키 입력

`index.html` 상단의 두 줄을 수정합니다:

```js
const SUPABASE_URL      = 'https://<프로젝트ID>.supabase.co';
const SUPABASE_ANON_KEY = 'eyJ...';
```

---

## 4. (선택) 이메일 인증 비활성화

기본 설정에서는 회원가입 후 이메일 인증 링크를 클릭해야 로그인이 가능합니다.
개발 중에는 이 단계를 건너뛸 수 있습니다:

대시보드 → **Authentication → Providers → Email** → **Confirm email** 토글 **OFF**

| 설정 | 동작 |
|---|---|
| Confirm email **ON** (기본) | 가입 후 이메일 링크 클릭 필요 → 앱에서 안내 메시지 표시 |
| Confirm email **OFF** | 가입 즉시 로그인 처리 |

---

## 5. RLS(Row Level Security) 개념

RLS는 DB 수준의 접근 제어입니다.
anon key는 클라이언트 코드에 포함되도록 설계된 공개 키이므로 노출되어도 안전하지만,
RLS 없이는 해당 키로 다른 사용자 데이터에 접근할 수 있습니다.

이 앱의 정책 요약:
- `using (auth.uid() = user_id)` — 로그인한 사용자 본인의 행만 **조회** 허용
- `with check (auth.uid() = user_id)` — 로그인한 사용자 본인의 행만 **쓰기** 허용
