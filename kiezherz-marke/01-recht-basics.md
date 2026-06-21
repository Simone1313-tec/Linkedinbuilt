# Kiezherz — Recht-Basics (Schritt 1)

> ⚖️ **Wichtig:** Das hier sind **Entwürfe/Vorlagen** und **keine Rechtsberatung**. Gerade bei einer App
> für Frauen, die Standort, Alter und persönliche Daten verarbeitet, sollte ein:e Anwält:in (Schwerpunkt
> IT-/Datenschutzrecht) **vor dem Launch** drüberschauen. Diese Datei bringt dich aber zu 80 % dahin.

## Warum jetzt schon?
Du sammelst über die Warteliste bereits **E-Mail-Adressen** (Tabelle `waitlist` + Resend-Mail).
Damit greift die DSGVO **ab sofort** — Impressum und Datenschutzerklärung müssen auf der Warteliste-Seite
verlinkt sein, bevor du breiter bewirbst.

---

## 1. Impressum (§ 5 DDG / früher TMG)
Pflichtangaben:
- Vollständiger Name (bei Einzelperson) bzw. Firmenname + Rechtsform
- Anschrift (ladungsfähig — Postfach reicht **nicht**; ggf. Anbieter für „Impressum-Adresse" nutzen)
- E-Mail **und** zweiter schneller Kontaktweg (z. B. Telefon oder Kontaktformular)
- ggf. USt-IdNr., Handelsregister, Vertretungsberechtigte

**To-do:** Seite `/impressum` anlegen, im Footer der Warteliste verlinken.

## 2. Datenschutzerklärung (DSGVO)
Muss mindestens abdecken, was deine App **real** tut:
- **Warteliste:** E-Mail-Adresse, Stadt/Kiez (für Zähler), Double-Opt-in-Token → Zweck: Anmeldung & Info.
  Rechtsgrundlage: Einwilligung (Art. 6 (1) a). Speicherdauer + Widerruf nennen.
- **Auftragsverarbeiter:** **Supabase** (Hosting/DB) und **Resend** (E-Mail-Versand) → AV-Verträge (DPA) abschließen
  und nennen. Prüfen, in welcher Region Supabase läuft (EU-Region wählen!).
- **Lovable** als Hosting der App ebenfalls erwähnen.
- Später (wenn Profile in die DB wandern): Alter, Standort/Geo, Chat-Inhalte, Profilbilder ergänzen.
- Betroffenenrechte (Auskunft, Löschung, Widerruf), Kontakt für Datenschutz.

**To-do:** Seite `/datenschutz` anlegen + verlinken. Bei Profil-/Chat-Launch **erweitern**.

## 3. AGB / Nutzungsbedingungen
Für die App selbst (sobald Nutzer:innen Treffen erstellen/chatten):
- Wer darf teilnehmen (z. B. ab 18, Frauen) → **Zugangsregeln klar definieren**.
- Verhaltensregeln + Verweis auf die Community-Richtlinien (siehe `03-safety-konzept.md`).
- Haftung (du bist Plattform, nicht Veranstalter der Treffen → Haftungsausschluss für Offline-Treffen!).
- Kündigung/Löschung des Accounts.

## 4. Cookie-/Consent-Hinweis
- Nutzt du nur **technisch notwendige** Speicherung (localStorage fürs Profil, Auth)? Dann ggf. **kein**
  Cookie-Banner nötig. Sobald **Analytics/Tracking** dazukommt → Consent-Banner Pflicht.

---

## Konkrete nächste Klicks
1. Rechtsform klären (erstmal als Einzelperson/Kleinunternehmerin starten ist ok).
2. EU-Region bei Supabase sicherstellen.
3. AV-Verträge (DPA) bei Supabase & Resend aktivieren.
4. `/impressum` + `/datenschutz` als Routen anlegen (Lovable-Prompt liegt in `04-daten-roadmap.md`).
5. Im Warteliste-Footer beide verlinken.
