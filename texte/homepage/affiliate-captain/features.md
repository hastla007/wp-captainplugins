---
url: /affiliate-captain/features/
seo_title: Affiliate Captain Funktionen – Partner, Provisionen und SEPA
meta_description: Verwalten Sie Bewerbungen, Referral-Links, Provisionsregeln, Refund-Korrekturen, Partnerportal und Auszahlungsläufe.
focus_keyphrase: WooCommerce Affiliate Plugin Funktionen
---

# Ein transparentes Partnerprogramm in WordPress

## Partner gewinnen und organisieren

Nehmen Sie Bewerbungen mit Double-Opt-in und versionierter Annahme der Teilnahmebedingungen entgegen, prüfen Sie Partner und ordnen Sie sie Gruppen mit eigenen Bedingungen und Antragsfeldern zu. Stellen Sie Partnercodes, eindeutige Referral-Links und Partner-Landingpages bereit; Partner können Wunschcodes beantragen, und Partnercodes lassen sich mit WooCommerce-Gutscheinen verknüpfen. Bestehende Partner importieren Sie per CSV, auch aus Exporten von AffiliateWP und SliceWP.

## Regeln für Provisionen festlegen

Steuern Sie Provisionen nach Partner, Gruppe, Produkt, Kategorie, Tag oder SKU – als Prozentsatz, Festbetrag pro Stück oder Ausschluss. Je Regel legen Sie bei Bedarf eine Höchstprovision je Bestellposition, einen Mindestbetrag der Position und einen Gültigkeitszeitraum fest. Monatliche Bonusstufen und optionale Lifetime-Provisionen für Folgekäufe geworbener Kunden ergänzen das Modell. Haltefristen mit automatischer Freigabe unterstützen Ihren Freigabeprozess; spätere Regeländerungen verändern bereits gebuchte Provisionen nicht.

## Empfehlungen nachvollziehen

Partnercodes an der Kasse funktionieren ohne Cookie; ein Affiliate-Cookie wird nur mit Marketing-Einwilligung gesetzt. Attribution mit festen Prioritäten, Schutz vor Self-Referrals und Kampagnenkennzeichnung ordnen Empfehlungen Ihrem Partnerprogramm zu. Konfigurierbare Betrugsregeln markieren auffällige Provisionen zur Prüfung. Berichte nach Partner, Inhalt und Kampagne mit CSV-Export sowie monatliche Zusammenfassungen per E-Mail helfen bei der laufenden Kontrolle.

## Rückerstattungen korrekt abbilden

Positionsgenaue Korrekturen berücksichtigen Teil- und Vollerstattungen, Stornos und Chargebacks, ohne doppelt zu buchen. War die Provision einer Position durch die Höchstprovision der Regel begrenzt, wird sie nach einer Teilerstattung auf den verbleibenden Betrag neu berechnet und erneut begrenzt. Wurde bereits ausgezahlt, wird die Korrektur im nächsten Lauf verrechnet. Das Provisionsledger und ein hash-verkettetes Partnerkonto halten Gutschriften und Änderungen nachvollziehbar fest.

## Auszahlungen vorbereiten

Erstellen Sie Auszahlungsläufe mit Mindestbetrag oder lassen Sie Partner die Auszahlung beantragen. Mindestauszahlungen legen Sie zusätzlich je Währung und je Zahlart fest (es gilt der höhere Wert), eine Höchstauszahlung je Partner und Währung ist optional. Exportieren Sie SEPA-XML für Euro-Zahlungen, eine Überweisungsliste (CSV) für andere Währungen – auch für Konten ohne IBAN, etwa mit Kontonummer und Routing Number oder Sort Code – oder eine Datei für den PayPal-Sammelupload in Ihrem PayPal-Konto. Zu jeder Auszahlung entsteht ein PDF-Beleg mit Steuerstatus-Snapshot – auf Wunsch als Gutschrift mit lückenloser Nummer, Storno- und Korrekturgutschriften sowie E-Rechnung im Format EN 16931 (CII), auf Wunsch zusätzlich als ZUGFeRD/Factur-X-PDF (PDF/A-3) mit eingebetteter XML. Die USt-IdNr.-Prüfung über VIES lässt sich optional zuschalten.

## Partnerportal und Materialien

Partner greifen auf Links, Codes, Kampagnen, QR-Codes und Werbemittel zu. Das Portal zeigt ihre relevanten Programmdaten, ohne Kundendaten offenzulegen.

## Einstellungen und Anpassung an Ihr Land

Alle folgenden Einstellungen sind im kostenlosen Kern enthalten.

- **Länderprofile** für Deutschland, Österreich, die Schweiz, die übrige EU und weitere Länder: Das Profil schlägt Werte wie Steuersatz, Aufbewahrungsfrist, Belegtexte und Werbekennzeichnung vor. Sie sehen jede Änderung vorher und nachher und übernehmen nur, was Sie bestätigen. Werte mit rechtlichem Gewicht sind gekennzeichnet und von Ihnen oder Ihrer Beratung zu prüfen.
- **Provisionsbasis nach Ihren Regeln:** Berechnen Sie Provisionen netto oder brutto und entscheiden Sie, ob Versand und Gebühren zählen. Bestehende Programme rechnen unverändert weiter.
- **Steuer und Gutschriften:** Steuersatz, Hinweistexte auf der Gutschrift, Grenzen für Kleinunternehmer, ein optionaler Steuerabzug je Partner, Mindest-Aufbewahrung je Land sowie Aufbau und Startnummer der Belegnummern stellen Sie selbst ein.
- **Ihr Auftritt auf Belegen:** Logo und Fußzeile auf der Gutschrift, Logo und Absender in den E-Mails an Partner.
- **Texte und Sprache:** E-Mail-Vorlagen, Werbekennzeichnung und Belegtexte je Sprache, Belegsprache je Partner, Zustimmungstexte, zusätzliche Pflicht-Kästchen und ein Mindestalter im Bewerbungsformular. Die deutsche Oberfläche gibt es in der Du- und der Sie-Fassung.
- **Geschäftsregeln statt fester Werte:** Wartezeit für neue Bankdaten, Grenzen für Wunschcodes, Zeitfenster der Betrugsregeln, Erinnerungs- und Mahnfristen. Jede Einstellung hat eine sichere Vorgabe und eine Hilfe am Feld. Provisionen geben Sie auf Wunsch nur von Hand frei; eine Erinnerung meldet Ihnen den nächsten Auszahlungstermin. Werbemittel, Partner-Landingpages, Monatsstufen, QR-Codes und Rundmails schalten Sie unter **Einstellungen → Programm** einzeln ab; vorhandene Daten bleiben erhalten.
- **Export, Import und Zurücksetzen:** Übertragen Sie Ihre Einstellungen als JSON-Datei, mit Vorschau und ohne Zugangsdaten, etwa von der Testumgebung auf die Live-Website. Auf Wunsch gehören Partnergruppen, Provisionsregeln, Stufenpläne und E-Mail-Vorlagen dazu; der Import zeigt je Bereich, was neu, geändert oder abgelehnt ist, und löscht nichts. Einzelne Bereiche oder alles setzen Sie auf die Vorgaben zurück.
- **Änderungsprotokoll und Rechte:** Sie sehen, wer wann welchen Wert von alt auf neu geändert hat. Welche Rollen Programm, Partner und Auszahlungen verwalten dürfen, legen Sie selbst fest.
- **Für Agenturen:** Ein Einrichtungsassistent (**Affiliate Captain → Einrichtungsassistent**) führt durch Länderprofil, Firmendaten, Provision, Seiten, Einwilligung und eine Testbestellung; per WP-CLI lesen, setzen, exportieren und importieren Sie Einstellungen.
- **Deinstallation mit Wahl:** Daten behalten (Vorgabe) oder beim Löschen des Plugins vollständig entfernen.

## Eigenständig oder mit WooCommerce

Affiliate Captain funktioniert eigenständig. WooCommerce ist optional (HPOS, Classic- und Blocks-Checkout). Pass Captain, Voucher Captain und Form Captain sowie eigene Verkaufsquellen binden sich über einen versionierten Vertrag mit dokumentierten Schnittstellen und eine REST-API an. Multisite, WPML/Polylang und WP-CLI werden unterstützt.

[Screenshot-Platzhalter: Zeigen Sie den Regel-Editor mit einer Beispielregel nach Produkt und Partnergruppe, einschließlich Provisionssatz und Gültigkeitsbedingung; Namen und IDs anonymisieren.] · [Demo: SEPA-Auszahlung]  
[Affiliate Captain Pro ansehen](/affiliate-captain/pro/)