# 매일 단어 — 수능 3000

- 학생용: https://liftoffhohyun.github.io/daily-vocab/
- 관리자: https://liftoffhohyun.github.io/daily-vocab/admin.html

## 고치는 법

`index.html` 을 고치고 커밋·푸시하면 1분 안에 자동 반영됩니다.

```bash
git add -A && git commit -m "수정" && git push
```

## 점수

- 학생 화면은 결과 화면에서 Supabase `daily_scores` 표로 보냅니다(이름·Day·점수·1부/2부).
- 관리자 페이지는 비밀번호를 받아 RPC `get_daily_scores` 로 읽습니다. 남의 점수는 직접 못 봅니다.
- 비밀번호 변경: Supabase SQL Editor 에서 `select public.set_admin_pass('지금비번','새비번');`

## 표 만든 SQL

`schema.sql` 참고 (Supabase 프로젝트의 SQL Editor 에서 한 번 실행).
