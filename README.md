# Season PT

회원이 일정을 변경하면 트레이너의 수업표와 센터의 운영 일정도 함께 확인해야 합니다. 역할별 화면은 나누고, 수강권 차감과 잔액 계산은 공통 모듈로 관리합니다.

[회원 화면](./src/app/%28app%29/m) → [트레이너 화면](./src/app/%28app%29/t) → [운영 콘솔](./src/app/console) → [차감 규칙](./src/lib/data/deduction.ts)

## 수강권 계산 검증

[차감 테스트](./src/lib/data/deduction.test.ts)와 [잔액 테스트](./src/lib/data/balance.test.ts)를 함께 보면 수업과 수강권이 연결되는 방식을 확인할 수 있습니다.

```sh
bun install
bun test src/lib/data/deduction.test.ts src/lib/data/balance.test.ts
```

## 환경 설정

Create `.env.local` with:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
MEMBER_SESSION_SECRET=
CREDENTIAL_ENC_KEY=
TRAINER_EMAIL_DOMAIN=trainer.seasonpt.local
CRON_SECRET=
```

`MEMBER_SESSION_SECRET` is required in production. `SUPABASE_SERVICE_ROLE_KEY` is server-only and must never be exposed to client components.

## 로컬 실행

```bash
bun install
bun run dev
```

Open `http://localhost:3000`.

## 전체 검증

```bash
bunx tsc --noEmit
bun run lint
bun test
bun run build
```
