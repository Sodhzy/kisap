# Vertrieb (SD) – vollständige Auftragsabwicklung

Werte aus `config.json` → `stammdaten_vertrieb` und `verkaeufergruppe` einsetzen. Was in der Angabe steht, hat Vorrang.

1. **Artikel** mit MM01 nach der Vorlage aus der Angabe anlegen, Name mit eigener Nummer.
2. **MB52** Bestand prüfen. Zu wenig → **MIGO** Wareneingang / Sonstige, Werk und Lagerort aus config, buchen, MB52 erneut.
3. **VA21** Angebot: Art AG, Verkaufsorganisation, Vertriebsweg, Sparte, Verkaufsbüro aus config, Verkäufergruppe = `verkaeufergruppe`. Auftraggeber = Warenempfänger = eigener Kunde (`kundennummer`). Kundenreferenz + Datum, Gültigkeit, Wunschlieferdatum. Material, Menge, Preis. Konditionen (€-Symbol): Aktion bzw. Kundenrabatt laut Angabe (z. B. KA00 Aktion %, K0xx Kundenrabatt). Sichern, Nummer notieren. **VA23** → Ausgeben → PDF `Angebot_<KURZ>_.pdf`.
4. **VA01** Terminauftrag TA → **„Anlegen mit Bezug“** auf die Angebotsnummer, Kundenreferenz nochmal. **VA03** → Auftragsbestätigung `Auftragsbestätigung_<KURZ>_.pdf`.
5. **VL01N** Lieferung: Versandstelle aus config, Selektionsdatum = Wunschlieferdatum, Kommissioniermenge, sichern. **VL02N** → Warenausgang buchen → Lieferschein `Lieferschein_<KURZ>_.pdf`.
6. **VF01** Faktura → sichern → Rechnung `Rechnung_<KURZ>_.pdf`.

Nur die Schritte, die die Angabe verlangt (z. B. nicht von selbst fakturieren).

Kontrollrechnung (Beispiel): 20 × 249,99 = 4.999,80 − 10 % Aktion = 4.499,82 netto + 20 % USt 899,96 = 5.399,78.
Typische Nummernkreise: Angebot 2000xxxx, Auftrag dreistellig, Lieferung 8000xxxx, Rechnung 9000xxxx.
