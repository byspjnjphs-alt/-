
# 米プレラ サイト（予約 + 管理者ページ）

## ファイル
- `index.html`  
  一般参加者向けページ。曲を仮予約できる。
- `admin.html`  
  管理者向けページ。仮予約の承認・却下・削除ができる。

---

## できること
### 一般ページ
- 親 1〜5 を選んで仮予約
- 開始時刻も設定可能
- URL / 曲名 / 投稿者 / 補足を送信
- 仮予約一覧に反映
- 承認されたものだけ正式予約リストに表示

### 管理者ページ
- 仮予約を承認
- 仮予約を却下
- 予約を削除
- 承認済みと仮予約の状態を管理

---

## 今の保存方法
そのまま開くと **localStorage** 保存です。  
つまり、同じブラウザ内だけで一般ページと管理者ページが連動します。

---

## みんなで共有するには
Supabase を使います。

### 作成するテーブル
```sql
create table public.kome_prerush_entries (
  id text primary key,
  artist text not null,
  title text not null,
  parent_slot integer not null,
  start_time text not null,
  url text not null,
  note text,
  status text not null default 'pending',
  created_at timestamptz default now()
);
```

### RLS
```sql
alter table public.kome_prerush_entries enable row level security;

create policy "read entries"
on public.kome_prerush_entries
for select
to anon
using (true);

create policy "insert entries"
on public.kome_prerush_entries
for insert
to anon
with check (true);

create policy "update entries"
on public.kome_prerush_entries
for update
to anon
using (true)
with check (true);

create policy "delete entries"
on public.kome_prerush_entries
for delete
to anon
using (true);
```

### API情報を埋める
`index.html` と `admin.html` の両方にある次の2か所を埋めます。

```js
const SUPABASE_URL = "ここにProject URL";
const SUPABASE_ANON_KEY = "ここにanon key";
```

---

## 注意
今の管理者ページにはログイン制限がありません。  
本番公開するなら、
- Basic認証
- 管理者だけ別URL
- Supabase Auth
- Cloudflare Access

みたいな保護を入れたほうが安全です。
