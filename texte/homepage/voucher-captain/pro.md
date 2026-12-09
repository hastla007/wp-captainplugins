---
url: /voucher-captain/pro/
seo_title: Voucher Captain Pro – Firmenkunden, Wallet, SMS, White Label
meta_description: Erweitern Sie Voucher Captain mit Firmenbestellungen per CSV, Apple- und Google-Wallet-Pässen, SMS-Zustellung und White Label.
focus_keyphrase: WooCommerce Gutschein Pro
---

# Gutscheinaktionen für Ihr ganzes Unternehmen – zentral gesteuert

Voucher Captain Pro richtet sich an Unternehmen mit mehreren Standorten, hohem Gutscheinvolumen oder kanalübergreifendem Versand. Nutzen Sie die kostenlose Basis und ergänzen Sie Funktionen für größere Kampagnen.

## Firmenbestellungen mit Empfängerliste

Unter **Gutscheine → Firmenbestellungen** erfassen Sie die Firma, wählen ein Gutscheinprodukt oder eine Gutscheinart, eine PDF-Vorlage und eine Absenderzeile („Im Namen von {Firma}“) und laden die Empfängerliste als CSV hoch (Name, E-Mail, Betrag, Nachricht; bis zu 500 Empfänger je Liste). Spalten für Vor- und Nachname werden zum Namen zusammengeführt. Eine Vorschau zeigt alle Fehler, bevor ein Gutschein entsteht; unbekannte Spalten, überzählige Zellen oder ein vermutlich getrennter Betrag wie „25,50“ werden gemeldet statt still berichtigt. Laden Sie dieselbe Liste erneut hoch, warnt Voucher Captain Pro vor einer doppelten Ausstellung. Nach Ihrer Bestätigung stellt Voucher Captain je Zeile einen Gutschein aus und versendet ihn, bei großen Listen im Hintergrund. Die Übersicht zeigt den Status jeder Zeile, wiederholt fehlgeschlagene Zeilen ohne Doppelausstellung und exportiert die Gutscheine als CSV.

## Gutscheine im Apple- und Google-Wallet

Kundinnen und Kunden fügen ihren Gutschein aus der Gutschein-E-Mail, dem Kundenkonto oder den Bestellseiten zu Apple Wallet oder Google Wallet hinzu. Der Pass zeigt Code, Restwert und Ablaufdatum und wird aktualisiert, wenn sich diese ändern. Sie verwenden dafür Ihr eigenes Apple-Pass-Type-Zertifikat und/oder Ihren Google-Wallet-Aussteller.

## Zustellung per SMS

Nach dem Versand der Gutschein-E-Mail – auch zum gewählten Zustelldatum – erhält der Empfänger den Gutschein-Link zusätzlich per SMS. Als Anbieter stehen seven.io, Twilio und MessageBird zur Verfügung. Die Telefonnummer stammt aus einem Gutscheinfeld oder, mit Einwilligung im klassischen oder im Block-Checkout, aus der Rechnungstelefonnummer.

## White Label

Ersetzen Sie Produktname, Logo, Menütitel, Menüsymbol und den Absendernamen der Gutschein-E-Mails durch Ihre eigene Marke.

## Einstellungen für die Pro-Funktionen

- **SMS:** Anbieter, Absender, Nachrichtentext, Standardland, Länge der Nachricht, Telefonfeld und Einwilligung im Checkout; dazu die Aufbewahrung der SMS-Zustelldaten und des SMS-Protokolls sowie die Zahl der Test-SMS je Stunde.
- **Wallet:** Farben, Logo und Barcode-Art der Pässe sowie die Aufbewahrungsdauer der registrierten Geräte.
- **Firmenbestellungen:** Höchstbetrag je Gutschein, Zeilenzahl je Liste, Aufbewahrung der Empfängerlisten sowie Trennzeichen und Zeichensatz der CSV-Dateien.

Die Pro-Einstellungen sind in Export und Import, Zurücksetzen, Änderungsprotokoll und WP-CLI des Kern-Plugins eingebunden; Zugangsdaten und Zertifikate werden nicht exportiert. Mit aktiver Lizenz ersetzen die Einstellung oder ein Link zur Einstellungsseite der Funktion den Hinweis im Kern-Plugin; ohne Lizenz bleibt der Hinweis stehen.

## Pläne

Alle Voucher-Captain-Pro-Funktionen sind in jedem Plan enthalten. Sie wählen nach den Live-Websites: Single für 1, Business für 5 oder Agency für 25 Websites.

| Plan | Preis pro Jahr |
|---|---:|
| Single · 1 Website | 129 € |
| Business · 5 Websites | 229 € |
| Agency · 25 Websites | 399 € |

**[Voucher Captain Pro auswählen]([Checkout-URL])** · [Alle Captain-Pro-Pläne](/preise/) · [Voucher Captain kostenlos herunterladen]([Download-URL])

[Screenshot-Platzhalter: Upload einer anonymisierten CSV-Liste mit Empfängerfeldern und erfolgreicher Vorschau der erzeugten Gutscheine zeigen.] · [Demo: Wallet-Pass und SMS-Zustellung]

**Voraussetzungen:** Voucher Captain ab 1.2.0 als Kern-Plugin, installiert im Plugin-Ordner `voucher-captain`; die Pro-Einstellungen im Einstellungsbereich des Kerns erscheinen ab Voucher Captain 1.3.0; die kombinierte Installation mit dem Pro-Add-on benötigt WordPress 7.0+, PHP 8.5+ und WooCommerce 11.2.2+. [Kompatibilität](/kompatibilitaet/).
