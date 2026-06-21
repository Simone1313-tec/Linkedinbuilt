# Kiezherz — Daten-Roadmap: vom Prototyp zum echten Dienst (Schritt 4)

**Ausgangslage (aus deinem Code):** Das Hauptprodukt läuft auf `localStorage` (`kiezherz_state_v1`) +
Seed-Daten (`lib/seed`) + lokalem `TreffenProvider`. Nur die **Warteliste** ist echt an Supabase
angebunden. Auth ist verkabelt, aber im Hauptflow noch nicht genutzt.

**Ziel:** Profile, Treffen, Chat, Meldungen in **Supabase** mit **Row Level Security (RLS)** — damit jede
Nutzerin nur sieht/ändert, was sie darf.

> Diese Änderungen müssen **in Lovable** (deinem `kiezherz-app`-Repo) passieren. Ich kann sie nicht direkt
> pushen — aber unten sind **fertige SQL-Migrationen** und **copy-paste-Prompts für Lovable**.

---

## Reihenfolge (technisch)
1. **Auth im Hauptflow** aktivieren (Login/Signup) — Basis für alles Weitere.
2. **`profiles`-Tabelle** + Onboarding schreibt dorthin statt in localStorage.
3. **`treffen`- + `teilnahmen`-Tabellen** + Seed durch echte Queries ersetzen.
4. **`reports`- + `blocks`-Tabellen** (Safety).
5. **Realtime-Chat** (`messages`-Tabelle + Supabase Realtime) + serverseitige Moderation.
6. **Rechtsseiten** `/impressum`, `/datenschutz`, `/community`.

---

## Beispiel-Migration (SQL) — Profile mit RLS
```sql
create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  display_name text not null,
  birth_year int,
  city text,
  kiez text,
  created_at timestamptz default now()
);

alter table public.profiles enable row level security;

create policy "own profile read"   on public.profiles for select using (auth.uid() = id);
create policy "own profile insert" on public.profiles for insert with check (auth.uid() = id);
create policy "own profile update" on public.profiles for update using (auth.uid() = id);
```

## Beispiel-Migration — Treffen + Teilnahmen
```sql
create table if not exists public.treffen (
  id uuid primary key default gen_random_uuid(),
  host_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  city text, kiez text,
  starts_at timestamptz,
  is_spontan boolean default false,
  created_at timestamptz default now()
);
alter table public.treffen enable row level security;
create policy "treffen lesbar fuer eingeloggte" on public.treffen for select using (auth.role() = 'authenticated');
create policy "host darf anlegen" on public.treffen for insert with check (auth.uid() = host_id);
create policy "host darf aendern" on public.treffen for update using (auth.uid() = host_id);

create table if not exists public.teilnahmen (
  treffen_id uuid references public.treffen(id) on delete cascade,
  user_id uuid references auth.users(id) on delete cascade,
  created_at timestamptz default now(),
  primary key (treffen_id, user_id)
);
alter table public.teilnahmen enable row level security;
create policy "eigene teilnahme" on public.teilnahmen for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

## Beispiel-Migration — Safety (reports + blocks)
```sql
create table if not exists public.reports (
  id uuid primary key default gen_random_uuid(),
  reporter_id uuid references auth.users(id) on delete set null,
  reported_id uuid references auth.users(id) on delete cascade,
  reason text not null,
  context text,
  status text default 'open',
  created_at timestamptz default now()
);
alter table public.reports enable row level security;
create policy "melden erlaubt" on public.reports for insert with check (auth.uid() = reporter_id);
-- Lesen nur für Admins (separate Rolle/Policy) — nicht für normale Nutzerinnen.

create table if not exists public.blocks (
  blocker_id uuid references auth.users(id) on delete cascade,
  blocked_id uuid references auth.users(id) on delete cascade,
  created_at timestamptz default now(),
  primary key (blocker_id, blocked_id)
);
alter table public.blocks enable row level security;
create policy "eigene blocks" on public.blocks for all using (auth.uid() = blocker_id) with check (auth.uid() = blocker_id);
```

---

## Copy-paste-Prompts für Lovable
Diese Texte kannst du **direkt in Lovable** (send message) einfügen — die KI dort baut es in deinen Code:

**Prompt 1 — Auth im Hauptflow**
> „Aktiviere echtes Supabase-Auth im Hauptflow: Login/Signup-Screen (E-Mail + Magic Link), und ersetze
> das localStorage-Profil in KiezherzApp.tsx durch das eingeloggte Supabase-User-Profil. Nutze den
> bestehenden Supabase-Client und die auth-middleware. Onboarding nur beim ersten Login zeigen."

**Prompt 2 — Profile in die DB**
> „Lege eine `profiles`-Tabelle mit RLS an (Felder: display_name, birth_year, city, kiez). Onboarding
> schreibt das Profil in diese Tabelle statt in localStorage. Beim App-Start Profil aus der DB laden."

**Prompt 3 — Treffen echt machen**
> „Ersetze die Seed-Daten in JetztScreen und GeplantTab durch echte Supabase-Queries auf eine neue
> `treffen`-Tabelle (+ `teilnahmen`) mit RLS. Treffen erstellen, beitreten, verlassen."

**Prompt 4 — Safety-Backend**
> „Speichere Meldungen aus dem ReportSheet in einer `reports`-Tabelle und füge Blockieren über eine
> `blocks`-Tabelle hinzu. Blockierte Nutzerinnen werden in Listen und Chats ausgeblendet."

**Prompt 5 — Realtime-Chat + Moderation**
> „Mach den Chat echt: `messages`-Tabelle + Supabase Realtime. Wende `lib/moderation` serverseitig an
> (Edge Function oder DB-Trigger), nicht nur im Client."

**Prompt 6 — Rechtsseiten**
> „Füge Routen `/impressum`, `/datenschutz` und `/community` hinzu und verlinke sie im Footer der
> Warteliste-Seite. Inhalte kommen als Markdown (liefere ich)."

> 💡 Wenn du willst, kann ich auch **direkt über die Lovable-Integration** mit deinem Projekt sprechen und
> diese Schritte dort anstoßen (verbraucht deine Lovable-Credits) — sag einfach Bescheid und nenn mir das
> Lovable-Projekt.
