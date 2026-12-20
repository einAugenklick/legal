# DATENSCHUTZERKLÄRUNG

**Verantwortlicher:** Björn Gorsler (**Blaulicht Schmiede**)  
**Stand:** 20. Dezember 2026

Diese Erklärung gibt Ihnen einen Überblick darüber, wie wir Ihre personenbezogenen Daten im Rahmen unserer Applikationen (**GearSafe**, **OpsWater**, **Druckpunkt** und **AI Collector**) verarbeiten.

---

## 1. VERANTWORTLICHER
* **Anbieter:** Björn Gorsler
* **Anschrift:** Güntersberger Straße 59a, 06493 Harzgerode
* **E-Mail:** bjoerngorsler@googlemail.com
* **Impressum:** https://einaugenklick.github.io/legal/impressum.md

---

## 2. ÜBERSICHT DER VERARBEITUNG
Wir verarbeiten Daten, um unsere Dienste sicher und nutzerfreundlich bereitzustellen.

**Arten der verarbeiteten Daten:**
* **Kontaktdaten:** (z. B. E-Mail-Adressen bei Diensten mit Nutzerkonto oder bei Anfragen)
* **Inhaltsdaten:** (z. B. Ihre Eingaben in der App sowie im *AI Collector* freiwillig aufgenommene Fotos von Hydrantenschildern samt Maßangaben)
* **Nutzungsdaten:** (z. B. Zugriffszeiten, Synchronisationszeitpunkte)
* **Meta- & Protokolldaten:** (z. B. IP-Adressen, frei wählbare Geräte-Kennung / Alias, technische Fehlerprotokolle bei manuellem Log-Versand)

**Kategorien betroffener Personen:**
* Nutzer unserer Apps und Online-Dienste (Einsatzkräfte, Helfer, Administratoren).
* Kommunikationspartner (bei Support- oder Kontaktanfragen).

---

## 3. MASSGEBLICHE RECHTSGRUNDLAGEN
Die Verarbeitung erfolgt auf Basis der **DSGVO** sowie ergänzend des **BDSG** (Deutschland).
* **Vertragserfüllung / Bereitstellung der App-Funktionen:** Art. 6 Abs. 1 lit. b DSGVO (z. B. Speicherung und auf Nutzerwunsch ausgelöste Übertragung von Datensätzen).
* **Einwilligung:** Art. 6 Abs. 1 lit. a DSGVO (z. B. Erteilung der Kamera-Systemberechtigung auf dem Endgerät sowie freiwilliges Einsenden von Trainingsdaten oder Diagnose-Logs).
* **Berechtigte Interessen:** Art. 6 Abs. 1 lit. f DSGVO (Gewährleistung der Systemsicherheit, Missbrauchs- und Spam-Abwehr durch Rate-Limiting sowie Weiterentwicklung der KI-gestützten Schildererkennung für Feuerwehr-Hilfsmittel).

---

## 4. SICHERHEITSMASSNAHMEN
Wir setzen moderne technische und organisatorische Maßnahmen (TOM) ein, um Ihre Daten zu schützen:
* **Verschlüsselung:** Alle Verbindungen (insbesondere Uploads) sind per **TLS/SSL (HTTPS)** gesichert.
* **Zugangskontrolle & Isolation:** Uploads im *AI Collector* erfolgen über ein isoliertes Sicherheits-Gateway mit Dateityp- und Inhaltsprüfung in einen zugriffsgeschützten Ablagebereich (File-Drop-Prinzip ohne öffentlichen Lesezugriff).
* **Datenschutz durch Technik:** Standardmäßig datenschutzfreundliche Voreinstellungen (z. B. automatische Bildverkleinerung vor Speicherung und Verzicht auf Werbe- oder Tracking-SDKs).

---

## 5. ÜBERMITTLUNG UND DATENTRANSFERS
Daten werden nur an Dritte übermittelt, wenn dies gesetzlich erlaubt ist oder ein technischer Dienstleister (Webhoster) als Auftragsverarbeiter gemäß Art. 28 DSGVO eingesetzt wird.
* **Serverstandort Deutschland (EU):** Der Upload-Endpunkt (`aicollector-upload.de`) und der zugehörige Cloud-Speicher für den *AI Collector* werden bei der **STRATO AG** ( Otto-Ostrowski-Straße 7, 10249 Berlin, Deutschland) auf Servern in Deutschland betrieben.
* **Bereitstellung dieser Rechtstexte (GitHub Pages):** Beim Aufruf unserer verlinkten Rechtstexte über `einaugenklick.github.io` werden technisch bedingt Verbindungsdaten (z. B. IP-Adresse) an GitHub Inc. übermittelt. Sofern dabei Daten in die USA übertragen werden, stützen wir uns auf das **EU-US Data Privacy Framework (DPF)** sowie Standardvertragsklauseln der EU-Kommission.

---

## 6. DATENSPEICHERUNG UND LÖSCHUNG
Wir löschen Daten, sobald sie für den Verarbeitungszweck nicht mehr erforderlich sind, sofern keine gesetzlichen Aufbewahrungspflichten entgegenstehen.

**Geltende Speicherfristen:**
* **10 Jahre:** Buchungsunterlagen und kaufmännische Aufzeichnungen (sofern anfallend).
* **6 Jahre:** Sonstige Geschäftsunterlagen.
* **Bis zu 30 Tage:** Server-Logfiles des Webhosters (danach Löschung oder Anonymisierung).
* **1 Stunde:** Kryptografisch gehashte IP-Zeitstempel des Upload-Rate-Limiters auf `aicollector-upload.de`.
* **Lokale App-Daten (AI Collector):** Verbleiben auf Ihrem Smartphone, bis Sie diese manuell löschen, die App deinstallieren oder einen erfolgreichen Cloud-Sync durchführen (nach erfolgreichem Upload wird das lokale Trainingsarchiv auf dem Gerät automatisch geleert).

---

## 7. IHRE RECHTE ALS NUTZER
Sie haben gegenüber uns folgende Rechte hinsichtlich Ihrer personenbezogenen Daten:
* **Auskunft** (Art. 15 DSGVO): Welche Daten speichern wir über Sie?
* **Berichtigung** (Art. 16 DSGVO): Korrektur unrichtiger Daten.
* **Löschung** (Art. 17 DSGVO): Recht auf „Vergessenwerden" (sofern eine Zuordnung über Ihren gewählten Geräte-Alias oder Zeitpunkt möglich ist).
* **Einschränkung & Datenübertragbarkeit** (Art. 18, 20 DSGVO).
* **Widerspruch & Widerruf** (Art. 21, Art. 7 Abs. 3 DSGVO): Erteilte Einwilligungen (z. B. Kamera-Zugriff in den Systemeinstellungen) können jederzeit mit Wirkung für die Zukunft widerrufen werden.
* **Beschwerde** (Art. 77 DSGVO): Recht zur Beschwerde bei einer Datenschutz-Aufsichtsbehörde.

---

## 8. DIENSTE UND INFRASTRUKTUR
* **Webhosting & Cloud-Speicher:** Bereitstellung der Online-Dienste und Speichersysteme auf gemieteten Servern in Deutschland (u. a. STRATO AG).
* **Logfiles:** Automatische Erfassung technisch notwendiger Zugriffsdaten durch den Webhoster zur Gefahrenabwehr (DDoS- und Missbrauchsschutz).
* **E-Mail:** Versand und Empfang bei Kontaktaufnahme per E-Mail.

---

## 9. BESONDERE HINWEISE ZUR APP „AI COLLECTOR“
Die App **AI Collector** dient ausschließlich der freiwilligen Erfassung von Trainingsdaten (Fotos von Hydrantenschildern samt Maßangaben) für das Training einer lokalen Bilderkennungs-KI im Rahmen des Projekts *OpsWater*.

* **Kein Nutzerkonto & kein Tracking:** Die App erfordert keine Registrierung und enthält keinerlei Analyse-, Werbe- oder Tracking-Dienste.
* **Kamera-Berechtigung (`CAMERA`):** Die App benötigt Zugriff auf die Gerätekamera ausschließlich zum Aufnehmen von Hydrantenschildern durch den Nutzer. Es findet keine Hintergrund-Aufzeichnung statt.
* **Lokale Bildverarbeitung & Datenminimierung:** Aufgenommene Fotos werden direkt auf dem Smartphone auf eine Kantenlänge von maximal 640 Pixeln herunterskaliert und als neue JPEG-Datei kodiert. Es werden durch die App **keine GPS-Standortdaten** abgefragt oder in den Trainings-JSON-Dateien gespeichert. Nutzer sind angehalten, ausschließlich Hydrantenschilder und keine Personen, Gesichter oder Kfz-Kennzeichen aufzunehmen.
* **Frei wählbare Geräte-Kennung (`device_id`):** Zur Unterscheidung von Einsendungen wird ein frei wählbarer Gerätename/Alias samt Zeitstempel im Dateinamen und Datensatz gespeichert. Sie können hierfür ein beliebiges Pseudonym ohne Klarnamen verwenden.
* **Freiwilliger Cloud-Sync & Missbrauchsschutz:** Erst wenn Sie aktiv die Funktion „Cloud-Sync" auslösen, werden die lokalen Bild- und JSON-Dateien als ZIP-Archiv per HTTPS an `https://aicollector-upload.de/` übertragen. Zum Schutz vor automatisiertem Spam speichert das Gateway für ein Zeitfenster von 60 Minuten lediglich einen nicht rückrechenbaren **SHA-256-Hash** Ihrer IP-Adresse (max. 12 Uploads pro Stunde).
* **Optionaler Diagnose-Log-Upload:** Nur wenn Sie im Fehlerfall manuell den Log-Versand auslösen, wird ein technisches App-Protokoll (`LOG_*.txt`) zur Fehlerbehebung an unseren Server übermittelt.

---

## 10. BEGRIFFSDEFINITIONEN
* **Personenbezogene Daten:** Alle Informationen, die sich auf eine identifizierte oder identifizierbare natürliche Person beziehen (z. B. Name, E-Mail, IP-Adresse).
* **Verarbeitung:** Jeder Vorgang im Zusammenhang mit personenbezogenen Daten (Erheben, Speichern, Übermitteln, Löschen).
* **SHA-256-Hash:** Ein kryptografischer Einweg-Prüfwert, aus dem die ursprüngliche IP-Adresse nicht direkt im Klartext abgelesen werden kann.

---

**Quelle:** Basisstruktur erstellt mit dem Datenschutz-Generator von **Dr. Thomas Schwenke**, ergänzt um projektspezifische Angaben für die Apps der Blaulicht Schmiede.
