# WEIHNACHTSWICHTEL – Testbogen

Digitaler Fragebogen für Spieltester:innen. Die Seite läuft auf GitHub Pages, Anmeldung und Antworten liegen in Supabase.

## Dateien

- `index.html` – die komplette Website (Design, Fragen, Anmeldung, Abschicken)
- `supabase.sql` – Tabelle, Zugriffsregeln und Auswertungs-Ansicht für Supabase

## Einrichtung

### 1. Supabase

1. Neues Projekt auf supabase.com anlegen (Region z. B. Frankfurt).
2. **SQL Editor** öffnen, den Inhalt von `supabase.sql` einfügen und ausführen.
3. **Authentication → Sign In / Providers → Email:** „Confirm email“ ausschalten.
   Sonst muss jede Person erst eine Bestätigungsmail anklicken, und der eingebaute Mailversand von Supabase schafft nur wenige Mails pro Stunde.
4. Oben im Projekt auf **Connect** klicken (oder **Project Settings → Data API**): dort stehen die Projekt-URL (ohne `/rest/v1`) und der **Publishable Key** (`sb_publishable_…`).
   Alternativ geht auch der ältere **anon key**. Niemals den Secret- oder service_role-Key in die Website schreiben.

### 2. Website anpassen

In `index.html` nach `SUPABASE_URL` suchen und die zwei Zeilen ausfüllen:

```js
const SUPABASE_URL="https://DEIN-PROJEKT.supabase.co";
const SUPABASE_KEY="DEIN_PUBLISHABLE_KEY";
```

### 3. GitHub Pages

1. Neues Repository anlegen, `index.html` hochladen (die anderen Dateien dürfen mit rein).
2. **Settings → Pages:** Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Nach ein, zwei Minuten ist die Seite unter `https://DEINNAME.github.io/REPO/` erreichbar.
4. In Supabase unter **Authentication → URL Configuration** diese Adresse als **Site URL** eintragen.

### 4. Testen

Selbst ein Konto anlegen, einen Bogen ausfüllen und in Supabase im **Table Editor → boegen** nachsehen, ob er angekommen ist.

## Auswerten

### In der Website (empfohlen)

1. Auf der Website ein eigenes Konto anlegen.
2. In Supabase im **SQL Editor** ausführen (E-Mail anpassen):
   ```sql
   insert into public.admins (user_id) select id from auth.users where email = 'deine@email.de';
   ```
3. Website neu laden und anmelden: Oben erscheint der Button **Auswertung** mit Durchschnittswerten, Partien, Wichteln, Freitext-Antworten und **CSV herunterladen**.

### Im Supabase-Dashboard

Im **SQL Editor**:

```sql
select * from public.auswertung order by gesendet;
```

Ergebnis über **Export → CSV** herunterladen und im Chat bei Claude hochladen.

## Gut zu wissen

- Jede Person kann nur ihre eigenen Bögen anlegen und lesen. Du siehst im Dashboard alle.
- Bewertungen stehen als Zahl 1–5 (Anzahl Geschenke) in der Tabelle.
- Passwort vergessen ist noch nicht eingebaut. Im Notfall kannst du in Supabase unter **Authentication → Users** ein Konto löschen, dann legt die Person ein neues an.
