# Fachwissen SAP FI + SD (Schulbuch „ERP mit SAP S/4HANA – Modul Finanzbuchhaltung“ + eigene Abgaben)

Eigene Zusammenfassung (keine Buchtexte). Persönliche Daten und frühere Abgaben des Nutzers: `Claude SAP-Wissen.md` im Abgabeordner.
Gilt für das Schulsystem „Global Bike“ (Österreich, Kontenplan AT00). Andere Systeme: Konten und Codes mit F4/FS00 prüfen.

## Grundregeln
- Belegarten: SA Sachkonto, KR/KG/KZ Kreditor Rechnung/Gutschrift/Zahlung, DR/DG/DZ Debitor, AN Anlage netto, AB allgemein (Kasse, Storno).
- BS 40 Soll / 50 Haben (Sachkonto). Bruttobetrag + „Steuer rechnen“.
- Steuerkennzeichen: **V2** 20 % VSt, **V1** 10 % VSt, **V0** keine VSt (PKW), **A2** 20 % USt.
- Storno nur ohne ausgeglichene Posten (sonst erst FBRA); Grund 01. Belege nicht ändern → stornieren und neu buchen.
- Kontonummern ohne führende 0 eingeben (62000 statt 062000).

## Transaktionen
| Bereich | TACs |
| --- | --- |
| Hauptbuch | FB50, FB08, FB03, FB02, FS00, S_ALR_87012333 (Sachkontenliste, Kontenplan AT00), FAGLB03, FAGLL03, **S_ALR_87012289** Kompaktjournal |
| Kasse | FBCJ (Kassenbuch 0001, Konto 270001), Register Einnahmen/Ausgaben, Tab statt Enter, Splitbuchung, Storno Grund 01, Quittung, Kassenjournal |
| Kreditoren | BP (Rolle Kreditor – Sicht FI, Abstimmkonto 330000, Mahnverfahren 0001), FB60, F-53, F-44, FB65, FK10N, FBL1N |
| Debitoren | BP (Rolle Debitor), FB70 (A2), F-28, F-32, FB75, F-31, FBRA, FD10N, FBL5N, FD11, F150 |
| Anlagen | AS01/02/03/06, F-90, AB08, AW01N, AFAB (immer Testlauf zuerst) |
| Berichte | UVA, FOTV (**nie ohne ausdrückliche Freigabe senden**), ZM, Bilanz/GuV |
| Material | MM01 (mit Vorlage), MB52, MIGO (Sonstige, W000/L003) |
| Vertrieb | VA21/22/23, VA01/02/03, VL01N/VL02N, VF01/VF03 – Ablauf in vertrieb.md |

## Konten (Schul-Kontenplan; ermittelt im Buchungskreis des Erstellers – bei anderen Buchungskreisen mit FS00/Sachkontenliste kurz gegenprüfen)
200000 Ford. L+L · 270001 Kassa · 280000 UniCredit · 280050 Raiffeisen · 281000 Bank (Miete) · 287000 Barverkehr Banken · 319000 Verb. Debitkarte · 330000 Verb. L+L · 400000 HW-Erlöse · 500000 HW-Einsatz · 534000 Verpackung · 545000 Reinigung · 732000 Kfz-Aufwand PKW · 733000 LKW-Betrieb · 740000 Miete · 763000 Fachliteratur · 765000 Werbung/Repräsentation.

## Typische Fehler
- Auftrag ohne Bezug → Rabatt/Lagerort fehlen. Lagerort fehlt → VL02N Reiter Kommissionierung: L003 + Kommiss.Menge.
- PKW-Treibstoff 732000 (Abgabe: V0; Buch L 3.1: ohne Kennzeichen → fragen). LKW-Treibstoff 733000 mit V2.
- PDF nach Belegänderung neu ausgeben.

## Getestete Lehrbeispiele
| Beispiel | Datum | Ergebnis |
| --- | --- | --- |
| FB50 ohne Steuer (Treibstoff PKW, 732000 an 319000) | 2026-12-03 | erfolgreich, PDF-Ablage ok |
| FB50 mit V2 (Werbematerial 120,00 brutto, vollautomatisch) | 2026-12-03 | 765000 100,00 + 250000 Vorsteuer 20,00 an 319000 120,00, PDF-Ablage ok |
| Vertrieb VA21 → VA01 → VL01N/VL02N → VF01 | 2026-11/12 | erfolgreich (mit Anleitung) |
| FBCJ: Bankauszahlung in Kassa, HW-Erlöse A2, Bankeinzahlung, Splitbuchung V2, Storno, Kassenjournal-PDF | 2026-12-09 | erfolgreich, Steuer 843,97 bzw. 37,23 wie Buch |
| Kreditoren: Verzeichnis, BP Lieferant anlegen/ändern/Historie, FB60 (V2), F-53 Teilzahlung mit Restposten, FBCJ Kreditorenzahlung + F-44 Ausgleich, FB65 Gutschrift, F-52 Zahlungseingang, FBL1N + PDF | 2026-12-09 | erfolgreich, Saldo Lieferant am Ende 0,00 |

| Debitoren: Verzeichnis, BP Kunde anlegen, FB70 (A2), F-28 Zahlungseingang, FBL5N | 2026-12-09 | erfolgreich, USt-Konto 350000 bestätigt |
| Anlagen: AS01 anlegen ✅, F-90 Kauf ⛔ (AA347: kein Saldovortrag 2026 in AA) | 2026-12-09 | Anlegen ok, Buchen im Schulsystem gesperrt |
| Berichte: UVA S_ALR_87012357 (Ausgangssteuer 959,13), ZM S_ALR_87012400, Bilanz S_ALR_87012284 | 2026-12-09 | Codes bestätigt, UVA ausgeführt |

Bestätigte Codes: S_ALR_87012357 UVA · S_ALR_87012400 ZM · S_ALR_87012284 Bilanz/GuV · S_ALR_87012086 Kreditorenverzeichnis · S_ALR_87012179 Debitorenverzeichnis · **F-52** Kreditoren → Buchung → Sonstige → Zahlungseingang · F-28 Debitoren Zahlungseingang · Zahlungsbedingung 0017 = 10 T 3 % / 30 T 2 % / 60 T netto, 0001 = sofort ohne Abzug.

Kassen-Geschäftsvorfälle (Global Bike AT): Einnahmen – Bankausz. BA in Kassa 280000, Bankauszahlung in Kassa 287000, HW-Erlöse 400000 A2, Provisionserträge 482000 A2, Debitorenzahlung, Kreditorengutschriftzahlung. Ausgaben – Bankeinzahlung von Kassa 287000, Büromaterial 760000 V2, Handelswareneinkauf 500000 V2, KFZ-Aufwand 732000 V0, LKW-Betriebsaufwand 733000 V2, Paketgebühren 731100 V0 / 731000 V2, Parkgebühren 732600, Portogebühren 738500 V0, Reinigungsmaterial 545000 V2, Verpackungsmaterial 534000 V2, Werbung/Repräsentation 765000 V2 (10 %: V1, 13 %: V3), Sonstige Schadensfälle 781900.

Bestätigt: **250000 = Forderungen aus Vorsteuer** (SAP bucht die Steuerzeile bei V2 automatisch dorthin). Steuerkennzeichen-Spalte in FB50 = schmale Spalte „S…“ rechts neben „Betrag Hauswährung“.
