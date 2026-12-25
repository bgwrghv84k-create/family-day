# 현우 오전 미션

태블릿·스마트폰 '홈 화면에 추가'(PWA)로 열어 쓰는 오전 루틴 체크리스트.

- 배포 주소: https://bgwrghv84k-create.github.io/family-day/mission/
- 기록은 기기 브라우저의 `localStorage`에 날짜별로 저장됩니다.
- 설정(⚙️)에서 Supabase URL·anon key·방 코드를 넣으면 기기 간 실시간 동기화(선택)를 씁니다.

## Supabase 설정 (선택)

SQL Editor에서 한 번 실행:

```sql
create table if not exists public.mission_state (
  room text primary key,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.mission_state enable row level security;

drop policy if exists "mission_state_all" on public.mission_state;
create policy "mission_state_all"
  on public.mission_state
  for all
  to anon
  using (true)
  with check (true);

alter publication supabase_realtime add table public.mission_state;
```

## 파일

- `index.html` — 앱 본체 (HTML/CSS/JS 단일 파일)
- `manifest.json` — PWA 매니페스트
- `sw.js` — 오프라인 캐시 서비스 워커
- `icons/` — 앱 아이콘
