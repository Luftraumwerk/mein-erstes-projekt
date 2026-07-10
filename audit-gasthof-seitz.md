# Website-Audit: gasthof-seitz.de

**Objekt:** Brauerei-Gasthof Seitz / Thuisbrunner Elch-Bräu, Thuisbrunn 11, 91322 Gräfenberg
**Geprüft am:** 10.07.2026
**Basis:** vom Betreiber bereitgestellter Live-Text von Impressum + Datenschutzerklärung
**Prüfumfang:** Aktualität, Rechtskonformität, Impressum, Datenschutz, AGB

> **Hinweis:** Keine Rechtsberatung i. S. d. RDG. Für verbindliche Aussagen –
> insbesondere bei einer bereits eingegangenen Abmahnung – bitte einen auf
> IT-/Wettbewerbsrecht spezialisierten Anwalt hinzuziehen.

---

## Gesamtbewertung

**Die Seite ist NICHT auf dem aktuellen Stand.** Bestätigte, teils abmahnrelevante
Mängel im Impressum und – gravierend – eine **komplett veraltete, nicht
DSGVO-konforme Datenschutzerklärung (Stand vor Mai 2018)**.

---

## 1. Impressum – bestätigte Mängel

| Nr. | Befund | Rechtsgrundlage | Risiko |
|---|---|---|---|
| 1 | 🔴 **E-Mail-Adresse fehlt vollständig** (nur Telefon/Fax) | § 5 Abs. 1 Nr. 2 DDG – elektronische Kontaktaufnahme zwingend | hoch |
| 2 | 🔴 **Keine USt-IdNr.** (sofern vorhanden = Pflicht) | § 5 Abs. 1 Nr. 6 DDG | mittel |
| 3 | 🔴 **Veraltete Verweise „§ 7 TMG / §§ 8–10 TMG"** | TMG seit 14.05.2024 durch **DDG** ersetzt | gering–mittel |
| 4 | 🟠 **Aufsichtsbehörde fehlt** (Gaststätte = erlaubnispflichtig) → Landratsamt Forchheim | § 5 Abs. 1 Nr. 3 DDG | mittel |
| 5 | 🟠 **Betreiber-/Rechtsform unklar**: „Georg Kugler" vs. „Georg und Bianca Kugler" (GbR?) | § 5 DDG | mittel |
| — | ✅ Kein OS-Plattform-Link – korrekt (Plattform zum 20.07.2025 abgeschaltet) | — | — |
| — | 🟡 Empfohlen: Hinweis nach § 36 VSBG (bei ≤10 MA nicht Pflicht) | § 36 VSBG | gering |

Vorhanden und korrekt: Name, ladungsfähige Anschrift, Telefon, Disclaimer-Texte,
Urheberrechtshinweis.

---

## 2. Datenschutzerklärung – gravierend veraltet (Prä-DSGVO)

Die Erklärung entspricht dem Stand **vor dem 25.05.2018** und ist **nicht
DSGVO-konform**. Fehlend bzw. fehlerhaft:

- ❌ **Keine Rechtsgrundlagen** (kein Verweis auf Art. 6 DSGVO)
- ❌ **Kein Verantwortlicher** mit Kontaktdaten nach Art. 13 DSGVO
- ❌ **Keine Betroffenenrechte** (Auskunft, Berichtigung, Löschung, Einschränkung,
  Datenübertragbarkeit, Widerspruch, **Beschwerderecht bei der Aufsichtsbehörde**)
- ❌ **Keine Angaben** zu Speicherdauer, Server-Logfiles, Hosting/Auftragsverarbeitung,
  Kontakt-/Reservierungsformular
- 🔴 **Google Analytics** mit veralteter **Opt-out-Logik (Browser-Plugin)** statt
  **aktiver Einwilligung** (§ 25 TDDDG / Consent-Banner-Pflicht seit 2021)
- 🔴 **Drittlandübermittlung USA** nicht adressiert (Data Privacy Framework);
  „Google Inc., Mountain View" überholt (für EU: Google Ireland Ltd.)

**→ Empfehlung: vollständige Neufassung erforderlich.** Vor der Neufassung klären,
welche Dienste tatsächlich eingebunden sind (Analytics aktiv? Google Maps?
Google Fonts extern? Hoster? Kontaktformular?).

---

## 3. Abmahnrisiko (konkret)

| Punkt | Risiko |
|---|---|
| Google Analytics ohne Einwilligung/Consent-Banner | 🔴 hoch (inkl. Schadensersatz Art. 82 DSGVO möglich) |
| Fehlende E-Mail im Impressum | 🔴 hoch |
| Veraltete Datenschutzerklärung insgesamt | 🔴 hoch |
| Fehlende USt-IdNr. / Aufsichtsbehörde | 🟠 mittel |
| TMG-statt-DDG-Verweise | 🟡 gering |

Abmahnberechtigt sind u. a. Mitbewerber (UWG), Wettbewerbs-/Verbraucherverbände;
im Datenschutz zusätzlich Betroffene.

---

## 4. AGB

**Kein Mangel.** AGB sind für einen Gasthof nicht verpflichtend. Erst bei
Online-Shop (Bier-/Whisky-Versand) oder verbindlicher Online-Buchung würden
AGB, Widerrufsbelehrung, Button-Lösung, Grundpreis-/Altersangaben nötig.

---

## 5. Aktualität (Inhalt)

- ⚠️ Veralteter Betriebsurlaub-Hinweis „25.08.–11.09.2025" (falls noch live).
- 🟡 Alte `/impressum.php`-URL per 301 auf `/impressum` weiterleiten.
- Empfehlung: pflegbarer, datierter „Aktuelles"-Bereich für zeitgebundene Hinweise.

---

## 6. Priorisierte Maßnahmen

**🔴 Sofort:**
1. Datenschutzerklärung DSGVO-konform **neu schreiben**.
2. Google Analytics: entweder entfernen **oder** rechtskonformes **Consent-Banner**
   (§ 25 TDDDG) + korrekte DS-Beschreibung + Anonymisierung + AV-Vertrag.
3. **E-Mail-Adresse** ins Impressum aufnehmen.

**🟠 Zeitnah:**
4. **USt-IdNr.** ergänzen (falls vorhanden).
5. TMG-Verweise → **DDG**.
6. **Aufsichtsbehörde** (Landratsamt Forchheim) ergänzen; Rechtsform/Betreiber klären.

**🟡 Optional:**
7. § 36 VSBG-Hinweis, 301-Redirect alte URL, „Aktuelles"-Bereich.

---

## Anhang A: Korrigierter Impressum-Entwurf (Platzhalter in ⟨…⟩ ausfüllen)

```
Impressum

Angaben gemäß § 5 DDG

⟨Rechtsform/Betreiber, z. B.:⟩
Gasthof Seitz – Thuisbrunner Elch-Bräu
Georg Kugler ⟨und Bianca Kugler, falls GbR⟩
Thuisbrunn 11
91322 Gräfenberg

Kontakt
Telefon/Fax: 0 91 97 / 2 21
E-Mail: ⟨z. B. info@gasthof-seitz.de⟩

Umsatzsteuer-Identifikationsnummer gemäß § 27a UStG:
⟨DE… – falls vorhanden; sonst diese Zeile streichen⟩

Zuständige Aufsichtsbehörde (Gaststättenerlaubnis):
Landratsamt Forchheim, Am Streckerplatz 3, 91301 Forchheim

Verbraucherstreitbeilegung
Wir sind nicht bereit und nicht verpflichtet, an Streitbeilegungsverfahren
vor einer Verbraucherschlichtungsstelle teilzunehmen.

Gestaltung: Kreativbüro Schneider · Technische Umsetzung: Die Vindicators

Haftung für Inhalte
Als Diensteanbieter sind wir gemäß § 7 Abs. 1 DDG für eigene Inhalte auf diesen
Seiten nach den allgemeinen Gesetzen verantwortlich. Nach §§ 8 bis 10 DDG sind
wir als Diensteanbieter jedoch nicht verpflichtet, übermittelte oder gespeicherte
fremde Informationen zu überwachen … (restlicher Text unverändert, nur „TMG" → „DDG")
```

*(Haftung für Links + Urheberrecht können unverändert übernommen werden.)*

---

*Erstellt im Rahmen des Audit-Auftrags. Keine Rechtsberatung i. S. d. RDG.*
