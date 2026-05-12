# DEPLOY.md — GitHub Pages 배포 가이드

---

## 배포 URL

```
https://weable-kosa.github.io/kosa-vibecoding-2026-1st/src/exercise/woojesun/day02/todo/
```

---

## 1. GitHub Pages 활성화 (최초 1회)

1. GitHub 저장소 → **Settings → Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `/ (root)`
4. **Save** 클릭
5. 수 분 후 위 URL로 접근 가능

> 이후 `main` 브랜치에 push할 때마다 자동 재배포됩니다.

---

## 2. 파일 변경사항

**변경 필요 없음.**

| 항목 | 이유 |
|---|---|
| `index.html` 코드 | Supabase JS SDK가 `https://` 환경을 자동 처리 |
| CDN 링크 | 이미 모두 `https://` 사용 (Google Fonts, Material Icons, Supabase JS) |
| API 키 | 이미 실제 키로 교체 완료 |

---

## 3. Supabase 설정 변경사항

GitHub Pages 배포 후 **반드시** 아래 설정을 변경해야 이메일 인증이 정상 동작합니다.

### 경로: Authentication → URL Configuration

| 항목 | 변경 전 | 변경 후 |
|---|---|---|
| **Site URL** | `http://localhost:3000` (기본값) | `https://weable-kosa.github.io/kosa-vibecoding-2026-1st/src/exercise/woojesun/day02/todo/` |
| **Redirect URLs** | (비어 있음) | 아래 두 줄 추가 |

**Redirect URLs에 추가할 항목:**
```
https://weable-kosa.github.io/kosa-vibecoding-2026-1st/src/exercise/woojesun/day02/todo/
https://weable-kosa.github.io/kosa-vibecoding-2026-1st/src/exercise/woojesun/day02/todo/**
```

### 설정이 필요한 이유

이메일 인증을 활성화하면 Supabase가 사용자에게 확인 링크를 보냅니다.
사용자가 링크를 클릭하면 Supabase는 **Site URL**로 리다이렉트합니다.
Site URL이 실제 배포 주소와 다르면 인증 후 앱으로 돌아오지 못합니다.

```
이메일 링크 클릭
  → Supabase 서버 인증 처리
  → Site URL로 리다이렉트 (#access_token=... 해시 포함)
  → 앱 로드 → onAuthStateChange 발동 → 자동 로그인
```

---

## 4. 로컬 개발 vs 배포 환경 병행 시

`file://` 프로토콜은 Supabase Redirect URL로 등록할 수 없습니다.
로컬에서도 이메일 인증을 테스트하려면 간단한 로컬 서버를 사용하세요:

```bash
# Python
python -m http.server 8080

# Node.js (npx 사용)
npx serve .
```

그 후 Supabase Redirect URLs에 추가:
```
http://localhost:8080/src/exercise/woojesun/day02/todo/
```

> **이메일 인증을 끈 경우(Confirm email OFF)** 는 리다이렉트가 없으므로
> Site URL 설정 없이도 로컬·배포 환경 모두 정상 동작합니다.

---

## 5. 배포 체크리스트

- [ ] GitHub Pages 활성화 (`Settings → Pages`)
- [ ] `main` 브랜치에 `index.html` push
- [ ] Supabase → Authentication → URL Configuration
  - [ ] Site URL → GitHub Pages URL로 변경
  - [ ] Redirect URLs → GitHub Pages URL 추가
- [ ] 브라우저에서 배포 URL 접속 확인
- [ ] 회원가입 → 로그인 → 할일 추가 동작 확인
