# SAP per Bildschirmsteuerung bedienen (getestet 2026-12-03)

## Zugriff
- `request_access` mit `["SAP Logon"]`. Liegt ein Windows-Overlay vorne (z. B. „Klick-und-Los“ = `clicktodo.exe`), Zugriff dafür anfordern und mit **Esc** schließen.
- GUI Scripting ist im Schulsystem serverseitig gesperrt (Skript sieht 0 Sitzungen) → immer Bildschirmsteuerung.

## Anmelden (getestet 2026-12-03)
- `scripts/sap_login.ps1` → Sicherheitsabfrage „SAP-GUI-Sicherheit“ (zeigt Verbindungsstring und Mandant) → Nutzer klickt „Zulassen“ → Fenster „SAP-GUI-Verknüpfung – Anmeldung (…)“ mit Benutzername vorausgefüllt → Nutzer tippt Passwort.
- Neue Fenster öffnen oft im Hintergrund: per Win32 `SetForegroundWindow` über den Fenstertitel nach vorne holen.

## Navigation
- Kommandofeld oben links (Dropdown neben dem SAP-Logo-Balken). Transaktion immer mit `/n` + TAC starten, Enter.
- Screenshots mit `scale: 0.6` reichen meist; Koordinaten gelten im vollen Rahmen (wird mitgeliefert).
- Mehrere vorhersehbare Schritte in `computer_batch` bündeln (Feld klicken → tippen → nächstes Feld), am Ende Screenshot.

## FB50 (Sachkontenbeleg)
- Kopf: Belegdatum, Referenz (interne Belegnr.), Belegkopftext. Buchungskreis in der Titelzeile prüfen.
- Tabelle: Sachkonto tippen; **S/H ist ein Dropdown** (klicken → Soll/Haben wählen); Betrag; in Zeile 2 `*` übernimmt den Betrag.
- Enter → Ampel. Gelbe Warnung „Sachkonto … ist steuerrelevant“ = Warnung, nicht Fehler; kommt beim Simulieren erneut → Enter.
- **Simulieren** → Belegübersicht (BS 40 Soll / 50 Haben) → hier anhalten und Freigabe holen → **Buchen** (unten rechts) → Statusleiste „Beleg 1000000xx wurde im Buchungskreis ATxx gebucht“.

- Mit Steuer: Steuerkennzeichen in die schmale Spalte rechts von „Betrag Hauswährung“; Registerkarte **Detail → Steuer rechnen** ist vorbelegt (✓). Simulation zeigt die Steuerzeile 250000 automatisch.
- Suchdialog im Kompaktjournal behält den letzten Suchbegriff → Feld vorher mit Strg+A leeren.

## FBCJ Kassenbuch (getestet 2026-12-09, L 4.1–4.3)
- Beim Öffnen steht oft ein alter Anzeigezeitraum → **„Heute“** klicken. Anfangssaldo vorher notieren (Doppelbuchung/Kassenstand prüfen).
- Register **Einnahmen bar** / **Ausgaben bar**. Geschäftsvorfall: Feld klicken → **F4 → Enter** → Liste mit Sachkonto und Steuerkennzeichen → Doppelklick.
- Spalte **Referenz** liegt weit rechts: horizontalen Scrollbalken der Tabelle ziehen (Mausrad scrollt nicht), danach wieder zurück für „Split“.
- Mehrere Zeilen eintragen, dann **Buchen** (bucht das ganze Register) oder erst **Sichern** (Status △) und dann Buchen (Status grün). Belegnummer = Kassenbelegnummer.
- **Splitbuchung:** erster Vorfall + Gesamtbetrag → Split-Symbol → Zeilen mit Bruttobeträgen, Differenz 0,00 → „Übernehmen“ → Buchen. Zeile zeigt dann „*“.
- **Storno:** Zeile markieren → Menü **Bearbeiten → Löschen Eintrag** (Umsch+F2) → „Beleg stornieren?“ Ja → Stornogrund **01** → Zeile und Gegenzeile ✗.
- **Kassenjournal:** „Drucken Journal“ → Strg+P → LOCL / Sofort → Microsoft Print to PDF.
- Merke: Lehrbeispiele verändern den echten Kassenstand des Schülers → vorher sagen und fragen.

## Prüfen
- FB03 schlägt den letzten Beleg vor → Enter → Erfassungssicht.
- Vor neuen Buchungen: S_ALR_87012289 (Buchungskreis, Jahr, F8) → Lupe → nach Konto/Betrag/Referenz suchen, damit nichts doppelt gebucht wird.

## Allgemein (getestet 2026-12-09)
- **Esc nie im SAP-Hauptfenster** drücken (= Abbrechen, Eingaben weg). Popups über ihr X oder ✓ schließen.
- Unbekannter Transaktionscode: `/nSEARCH_SAP_MENU` → Menütext (z. B. „Zahlungseingang“) → Liste mit TAC und Menüpfad.
- Statusleiste liegt manchmal unter dem sichtbaren Bereich → Belegnummer mit FB03 (schlägt letzten Beleg vor) holen.
- Buchen in Erfassungsmasken auch mit **Strg+S**.

## Kreditoren (getestet 2026-12-09, Kap. 5)
- **Kreditorenverzeichnis** S_ALR_87012086: Buchungskreis, F8; in der Liste mit Lupe nach Namen suchen (Dubletten-Check).
- **BP Lieferant anlegen:** „Organisation“ → GP-Rolle Dropdown → Buchstaben tippen springt in der Liste → „Kreditor – Sicht: FI“ → „Anlegen“ bestätigen.
  - Anschrift: Name, Suchbegriff, Straße/Hausnr., PLZ/Ort, Land; **Sprache ist Pflicht** (Dropdown mit der Maus wählen, Tippen übernimmt nicht).
  - Kommunikation: Telefon ohne Ländervorwahl + Nebenstelle; Länderfeld vorher mit Strg+A leeren (sonst „DAT“).
  - Identifikation: Rechtsform F4 (02 GmbH); Steuernummern Typ F4 → **AT0** Österreich USt-Id, Nummer ATU….
  - Zahlungsverkehr: IBAN-Symbol → **IBAN blockweise je 4 Zeichen tippen** (Einfügen in einem Stück verstümmelt) → Enter → Bank/BIC kommen automatisch → Enter.
  - Button **Buchungskreis** → Buchungskreis → Lieferant: Kontoführung Abstimmkonto 330000 · Zahlungsverkehr Zahlungsbedingung F4 (Lupe im Popup zum Suchen; 0017 = 10 T 3 %/30 T 2 %/60 T netto) · Korrespondenz Mahnverfahren 0001, Sachb. b. Kreditor, Telefon.
  - Strg+S → GP-Nummer und **Lieferantennummer (33xxxx)** notieren; gebucht wird mit der Lieferantennummer.
- **BP ändern:** Symbol „Anzeigen ↔ Ändern“ (Brille/Stift, ca. 4. Symbol rechts von „Gruppe“) → ändern → Strg+S. **Änderungshistorie:** Menü Zusätze → Änderungshistorie → Für diesen Partner → Feld ankreuzen → ✓.
- **FB60 Rechnung / FB65 Gutschrift:** Kreditor, Rechnungsdatum, Referenz, Bruttobetrag, Steuer rechnen ✓, Steuerkennzeichen-Dropdown (V2) → Position Sachkonto, Betrag `*`, Steuerkennzeichen V2 → Simulieren (Kreditor BS 31 bzw. 21) → Strg+S.
- **F-53 Zahlungsausgang:** Beleg-/Buchungsdatum, Referenz, Ausgleichstext, Bank-Konto 280000, Betrag, OP-Konto = Lieferant → **OP bearbeiten**. Skonto prüft SAP selbst. Teilbetrag: Reiter **Restposten**, Restbetrag **mit Minus** („215,82-“) eintragen, bis „Nicht zugeordnet 0,00“ → Buchen.
- **Barzahlung an Lieferanten:** FBCJ Ausgaben bar → Geschäftsvorfall „Kreditorenzahlung“ (Hauptbuch 330000 kommt automatisch), Spalte Lieferant, Text, Quitt.Empfänger, Referenz → Buchen. Danach **F-44**: Konto = Lieferant → OP bearbeiten → beide Posten, nicht zugeordnet 0,00 → Buchen (Ausgleichsbeleg 1000000xx).
- **F-52 Zahlungseingang** (Gutschrift kommt auf die Bank): wie F-53.
- **FBL1N Einzelposten:** Kreditorenkonto, „Alle Posten“, F8 → grün = ausgeglichen; PDF über Strg+P.

## Debitoren (getestet 2026-12-09, Kap. 6)
- **Debitorenverzeichnis** S_ALR_87012179 (Buchungskreis, F8, Lupe → Name).
- **BP Kunde anlegen:** wie Lieferant, Rolle **„Debitor – Sicht: FI“**. Sprache + Telefon/Fax/E-Mail im Block „Kommunikation“ der Anschrift. Identifikation: Steuernummer AT0; **Branche ist Pflicht** (Tabelle Branche, z. B. 91 Handel). Buchungskreis → Debitor: Kontoführung **Abstimmkonto 200000** · Zahlungsverkehr Zahlungsbedingung · Korrespondenz Mahnverfahren 0001 → Strg+S → GP-Nr.; **Debitorennummer** im Buchungskreisbild (Feld „Debitor“, 200xxx).
- **FB70 Ausgangsrechnung:** wie FB60, Felder eine Zeile tiefer (Vorgang oben). Steuerkennzeichen-Dropdown: A0 0 %, A1 10 %, **A2 20 %**, A3 13 %, **A5 0 % EU-Ware, A6 EU-Dienstleistung, A7 EU-Lohnveredelung, A9 Export Drittland**. Position Erlöskonto (400000) Haben, `*`, A2 → Simulieren (Debitor BS 01, Erlös 50, **USt auf 350000**) → Buchen.
- **F-28 Zahlungseingang:** wie F-53 (Belegart DZ, Kontoart D): Bank 280000, Betrag, Konto = Debitor → OP bearbeiten → Buchen. Skonto/Teilzahlung/Restposten wie bei F-53.
- **FBL5N:** Debitorenkonto + **Buchungskreis eintragen** (sonst leer), „Alle Posten“, F8.
- Noch nicht im System getestet: FB75 Gutschrift (analog FB65), F-31 Auszahlung an Kunden (analog F-53), F150 Mahnlauf (immer nur Vorschlag erzeugen und zeigen, Druck erst nach Freigabe).

## Anlagen (getestet 2026-12-09, Kap. 7)
- **AS01:** Anlagenklasse (A400 EDV/Büromaschinen, A410 BGA, A420 PKW, A430 LKW, A500 GWG, A300 Maschinen, A210 Gebäude), Buchungskreis, Anzahl gleichartiger Anlagen → „Stammdaten“ → Allgemein: Bezeichnung, Inventarnummer · Herkunft: Lieferant, „neu gekauft“ · Bewertung kontrollieren (LINR, Nutzungsdauer) → Sichern → Anlagennummer (z. B. 4000-0).
- **F-90 Kauf gegen Kreditor:** Kopf (Belegdatum, **Belegart AN**, Referenz, Kopftext) → ganz unten „Erste Belegposition“: BS **31** + Lieferant → Enter → Betrag brutto, Steuer rechnen → nächste Position BS **70**, Konto `Anlage-Unternr.` (4000-0), **BWA 100** → Enter → Betrag `*`, Steuerkennz. V2 → Menü Beleg → Simulieren → Buchen.
- **Sperre im Schulsystem (2026-12-09):** Meldung **AA347** „Buchen auf Anlagen … Geschäftsjahr 2026 nicht möglich – kein Saldovortrag“. Das ist eine Systemeinstellung (Jahreswechsel Anlagenbuchhaltung) → **nicht selbst ändern**, Nutzer bitten, die Lehrkraft zu fragen; Buchung abbrechen (Abbrechen → „Daten gehen verloren“ → Ja).

## Berichte (getestet 2026-12-09, Kap. 8)
- **S_ALR_87012357 Umsatzsteuer-Voranmeldung:** Buchungskreis, Jahr, Buchungsdatum von–bis, F8 → Vorsteuer/Ausgangssteuer je Kennzeichen. „Zahllast-Buchung“ nicht ankreuzen (würde buchen).
- **S_ALR_87012400 Zusammenfassende Meldung** und **S_ALR_87012284 Bilanz/GuV** (Kontenplan AT00, Buchungskreis) öffnen sich unter diesen Codes.
- **FOTV** (elektronische Übermittlung) nie ausführen.

## PDF aus einer Liste (Kompaktjournal, Kassenjournal …)
1. Liste eingrenzen (z. B. Belegnummer) und mit F8 anzeigen.
2. **Strg+P** → „ALV-Liste drucken“: Ausgabegerät **LOCL**, Ausgabezeitpunkt **Sofort** → ✓ (Info „Aufbereitung auf X_65_200“ mit ✓ bestätigen, dann nochmal ✓).
3. Windows-Druckdialog: **Microsoft Print to PDF** → OK.
4. Speichern-Dialog: im Feld Dateiname den **vollen Pfad** eintippen → Speichern.
5. Kontrolle: Datei existiert, `pdftotext` (Git: `C:\Program Files\Git\clangarm64\bin\pdftotext.exe`) zeigt Belegnummer und Beträge.

Für Belege aus Vertrieb (VA23, VA03, VL02N, VF03): „Ausgeben“/Nachricht → Druckansicht → Microsoft Print to PDF (siehe vertrieb.md).
