# Kiezherz — Safety- & Community-Konzept (Schritt 3)

Safety ist bei „von Frauen für Frauen" **kein Feature, sondern das Markenversprechen**. Es muss
sichtbar, glaubwürdig und im Produkt verankert sein. Im Code ist die Basis da (`lib/safety`,
`lib/moderation`, `lib/age`, `ReportSheet`) — fehlt: das **Backend** und die **Regeln**.

## A) Community-Richtlinien (öffentlich, kurz & klar)
1. **Wer darf rein:** Frauen, ab 18 (oder dein Zielalter). Verifizierung beschreiben.
2. **Respekt:** kein Belästigen, Hassrede, Werbung, Spam.
3. **Echtheit:** echte Profile, keine Fake-Accounts, kein Identitätsklau.
4. **Sicher treffen:** Tipps für erste Offline-Treffen (öffentlicher Ort, Bescheid sagen, etc.).
5. **Konsequenzen:** Verwarnung → Sperre. Null-Toleranz bei Übergriffen.

→ Als Seite `/community` + im Onboarding einmal bestätigen lassen.

## B) Verifizierung & Zugang
- Mindestens: **E-Mail-Bestätigung** (hast du schon via Double-Opt-in).
- Stufe 2 (empfohlen): **Selfie-/Foto-Check** oder Einladungs-/Bürginnen-System pro Kiez.
- **Altersbestätigung** über `lib/age` hinaus serverseitig festhalten.

## C) Melde- & Moderations-Flow (das fehlt technisch)
Aktuell: `ReportSheet` + `lib/safety`/`lib/moderation` existieren, aber Meldungen werden **nicht
gespeichert**. Nötig:
- Tabelle `reports` (wer, wen, warum, Kontext, Status) — Vorschlag in `04-daten-roadmap.md`.
- **Blockieren** (Tabelle `blocks`) → blockierte Nutzerinnen sehen sich nicht mehr.
- **Auto-Moderation** im Chat (`lib/moderation` serverseitig anwenden, nicht nur clientseitig — sonst
  umgehbar).
- **Review-Ansicht** für dich/Moderatorinnen (erstmal simpel: Supabase-Tabelle + ein Admin-Screen).

## D) Datenschutz trifft Safety
- **Standort grob** statt exakt anzeigen (Kiez/Umkreis, nicht GPS-Punkt) → `lib/geo` entsprechend runden.
- Profildaten sparsam (Datenminimierung).
- Klare **Löschung** auf Wunsch.

## E) Eskalation
- Notfall-Hinweis in der App (Polizei 110, Hilfetelefon Gewalt gegen Frauen: **116 016**).
- Interner Prozess, was bei einer schweren Meldung passiert (sperren, Daten sichern, ggf. Behörden).

---

### Priorität fürs MVP
1. Community-Richtlinien-Seite + Bestätigung im Onboarding **(schnell, von mir lieferbar)**
2. `reports`- & `blocks`-Tabellen + Speichern der Meldungen **(Lovable)**
3. Serverseitige Chat-Moderation **(Lovable)**
4. Verifizierung Stufe 2 **(später)**
