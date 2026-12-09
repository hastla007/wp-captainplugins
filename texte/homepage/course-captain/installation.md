---
url: /course-captain/installation/
seo_title: Course Captain installieren: ersten Kurs veröffentlichen
meta_description: Schritt für Schritt: Course Captain installieren, Lernbereich einrichten, ersten Kurs mit Lektion, Fragen und Quiz anlegen und den Lernfluss testen.
focus_keyphrase: Course Captain installieren
---

# Course Captain installieren und den ersten Kurs veröffentlichen

Diese Anleitung führt von der Installation bis zum ersten veröffentlichten Kurs mit Lektion, Fragen und Quiz. Planen Sie etwa 30 Minuten ein und testen Sie zuerst auf einer Staging-Website.

## Voraussetzungen

- WordPress 7.0 oder neuer
- PHP 8.5 oder neuer mit der PHP-Erweiterung intl
- MySQL 9.7 (LTS) oder MariaDB 12.3 (LTS) oder neuer
- Ein funktionierender E-Mail-Versand für Einladungen und Benachrichtigungen
- Optional: WooCommerce 11.2.2 oder neuer, wenn Sie Kurse mit Course Captain Pro verkaufen möchten, und Voucher Captain 1.1.0 oder neuer für Kursgutscheine

## 1. Plugin installieren

Laden Sie Course Captain über [Download-Quelle ergänzen] herunter oder installieren Sie es unter **Plugins → Installieren**. Aktivieren Sie das Plugin. Der Einrichtungsassistent startet automatisch und kann später unter **Course Captain → Einstellungen** erneut geöffnet werden.

> **Screenshot-Platzhalter 1 – Einrichtungsassistent:** Startseite des Assistenten mit Lernbereich-Adresse, Standardsprache und Registrierungseinstellung zeigen. Keine echten Website-Adressen oder Admin-Namen.

## 2. Lernbereich und Einschreibung festlegen

Wählen Sie die Adresse des Lernbereichs (standardmäßig `/lernen/`) und legen Sie fest, ob sich Besucher selbst registrieren dürfen. Bestimmen Sie die Standard-Einschreibung: kostenlose Selbstanmeldung oder nur manuelle Freigabe. Diese Vorgaben lassen sich je Kurs überschreiben.

## 3. Ersten Kurs anlegen

Öffnen Sie **Course Captain → Kurse → Neuer Kurs**. Vergeben Sie Titel, Beschreibung, Vorschaubild, Lernziele und Schwierigkeitsgrad. Legen Sie ein Modul an und fügen Sie eine Lektion mit Text und optional einem Video hinzu. Alternativ starten Sie unter **Course Captain → Kursvorlagen** aus einer neutralen Vorlage und ersetzen die Platzhaltertexte.

> **Screenshot-Platzhalter 2 – Kurs-Builder:** Kurs mit einem Modul und zwei Lektionen in der Drag-and-drop-Gliederung zeigen; neutralen Beispielkurs verwenden.

## 4. Fragen und Quiz hinzufügen

Legen Sie unter **Fragenbank** drei bis fünf Fragen an, zum Beispiel Single Choice und Wahr/Falsch. Erklärungstexte zu den Lösungen stehen mit Course Captain Pro zur Verfügung. Erstellen Sie unter **Quizzes & Prüfungen** ein Übungsquiz mit diesen Fragen und eine Bestehensgrenze. Die Regelvorschau zeigt, ob der Fragenpool ausreicht.

> **Screenshot-Platzhalter 3 – Fragenbank:** Fragenliste mit Typ, Thema, Schwierigkeitsgrad und Revisionsstand zeigen.

## 5. Veröffentlichen und testen

Führen Sie den Veröffentlichungscheck aus und veröffentlichen Sie den Kurs. Melden Sie sich mit einem Testkonto an, schreiben Sie sich ein, bearbeiten Sie die Lektion, trainieren Sie im Smarttrainer und legen Sie das Quiz ab. Prüfen Sie Fortschritt und Ergebnis unter **Mein Lernen** und in der Lernendenübersicht im Admin.

> **Screenshot-Platzhalter 4 – Mein Lernen:** Kurskachel mit Fortschritt und Fortsetzen-Schaltfläche aus Sicht eines Testkontos zeigen.

## 6. Kurs in Seiten einbinden

Platzieren Sie den Kurskatalog, einen Link zum Lernbereich oder die Nachweisprüfung mit den Gutenberg-Blöcken von Course Captain auf beliebigen Seiten. Für klassische Editoren stehen Shortcodes für den Lernbereich-Link, den Zugangsstatus und geschützte Inhalte bereit.

## Pro-Funktionen aktivieren

Installieren Sie Course Captain Pro zusätzlich zum Kern-Plugin und geben Sie den Lizenzschlüssel aus Ihrer Bestellbestätigung unter **Course Captain → Pro-Lizenz** ein. Für Kursverkauf aktivieren Sie WooCommerce und verbinden Produkte im Produktreiter **Kurse** mit Kursen. Mitgliedschaftspläne, Webhook-Schlüssel für Zahlungskonflikte und die Fristen der Gutscheineinlösung stellen Sie unter **Course Captain → Pro-Einstellungen** ein. Geben Sie jede Zugangsquelle anschließend unter **Course Captain → Systemstatus → Integrationen** frei.

## Vor dem Livegang

- Datenschutzerklärung um Lernkonten, Fortschritts- und Prüfungsdaten ergänzen.
- Aufbewahrungsfristen für Lerndaten in den Datenschutzeinstellungen festlegen.
- Einen vollständigen Lernfluss mit einem Testkonto auf Smartphone und Desktop durchspielen.
- Sicherung der Datenbank einrichten, bevor echte Lernende starten.

[Course Captain Features](/course-captain/features/) · [Kompatibilität](/course-captain/kompatibilitaet/) · [Häufige Fragen](/course-captain/faq/)
