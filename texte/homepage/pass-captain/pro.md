---
url: /pass-captain/pro/
seo_title: Pass Captain Pro: E-Rechnung und Kartenterminal
meta_description: Erweitern Sie Pass Captain mit E-Rechnungen, Kartenterminals, White Label, virtuellem Warteraum und schreibender API.
focus_keyphrase: WordPress Ticket Plugin Pro
---

# Mehr Kontrolle für professionelle Ticket- und Serviceabläufe

Pass Captain Pro ergänzt den kostenlosen Kern für Veranstaltungsorte, Veranstalter und Agenturen mit höheren Anforderungen an Abrechnung, Einlass und Markenauftritt.

## E-Rechnungen für Geschäftskunden

Erstellen Sie E-Rechnungen nach EN 16931 als XRechnung (UBL oder CII) oder als ZUGFeRD-PDF für Rechnungen, Korrekturen und Veranstalterabrechnungen von Pass Captain. Die E-Rechnung hängt an der Ticketmail und steht im Bestellportal zum Download bereit.

## Kartenzahlung vor Ort

Verbinden Sie Kartenlesegeräte von Stripe Terminal oder SumUp mit der Abendkasse von Pass Captain, mit Status, Abbruch und Erstattung. So laufen Online- und Vor-Ort-Verkauf im selben Eventbetrieb.

## Ihr Markenauftritt

Mit White Label ersetzen Sie Namen und Logo von Pass Captain durch Ihre eigenen, etwa auf Ticketseite, Bestellportal und Scanner, und passen Menütitel, Menüsymbol und Absendernamen der Mails an. Bei hoher Nachfrage lässt ein virtueller Warteraum Käufer der gewählten Events in fester Reihenfolge und im eingestellten Tempo in den Checkout (Warteseite per Shortcode [pass_captain_waiting_room]).

## API für eigene Abläufe

Die schreibende REST-API nutzt die API-Schlüssel von Pass Captain mit eigenen Schreibrechten: Bestellungen anlegen und unbezahlte Bestellungen stornieren, Tickets stornieren oder neu ausstellen sowie Check-ins erfassen und zurücknehmen, jeweils auf ein Event begrenzt. Bestellungen über die API durchlaufen dieselben Prüfungen wie der Checkout von Pass Captain.

## Pro-Einstellungen am gewohnten Ort

Mit aktiver Lizenz und Pass Captain ab Version 1.7.0 stehen die wichtigsten Pro-Einstellungen auf dem passenden Reiter der Pass-Captain-Einstellungen und ersetzen dort die graue Pro-Hinweiszeile. Weitere Angaben pflegen Sie auf der Seite der jeweiligen Funktion im Menü **Pass Captain**.

- **White Label** (Reiter „Allgemein“): Produktname, Menütitel und Absendername der Kundenmails. Logo und Menüsymbol legen Sie auf der Seite der Funktion fest; dort blenden Sie den Hinweis auf Pass Captain auch in der Scanner-App, auf der Ticketseite und im Fuß des Ticket-PDFs aus.
- **Warteraum** (Reiter „Allgemein“): Einschalten, Einlasstempo, Zugangsdauer, Nachfrist für begonnene Bestellungen und ein Limit neuer Plätze je Adresse. Events, Warteseite und Text pflegen Sie auf der Seite der Funktion; auf Wunsch schaltet sich der Warteraum zum Verkaufsstart automatisch ein.
- **Schreibende API** (Reiter „Erweitert“): wie viele Tage ein Check-in über die API zurückgenommen werden kann; so lange bleibt auch das Check-in-Protokoll erhalten. Ein Minutenlimit für Protokolleinträge stellen Sie auf der Seite der Funktion ein.
- **E-Rechnung** (Reiter „Rechnungen“): Aufbewahrungsdauer von 1 bis 30 Jahren (Vorgabe 10) und automatisches Löschen nach Ablauf, standardmäßig aus; die für Sie geltende Frist prüfen Sie. Format, Zustellung als XML oder PDF, Käuferreferenz, elektronische Adresse, Bankdaten und Zahlungsbedingungen stehen auf der Seite der Funktion.
- **Kartenterminal:** Anbieter, Zugangsdaten, Zeitlimit und die Zuordnung der Lesegeräte zu Ihren Kassen stellen Sie auf der Seite der Funktion ein.

## Jahrespläne

| Plan | Live-Websites | Preis pro Jahr |
|---|---:|---:|
| Single | 1 | 169 € |
| Business | 5 | 299 € |
| Agency | 25 | 549 € |

Alle Pläne enthalten den vollständigen Pass-Captain-Pro-Umfang.

**[Pass Captain Pro auswählen]([Checkout-URL])** · [Kostenlosen Kern starten]([Download-URL])

[Screenshot-Platzhalter: Ticket mit neutralem Branding sowie Beispielansicht für White Label zeigen; QR-Code, Bestellnummer und Teilnehmerdaten unbrauchbar machen.] · [Demo: E-Rechnung und Kartenterminal]

**Voraussetzungen:** Pass Captain ab Version 1.6.0 als Kern-Plugin, installiert im Ordner `pass-captain`; die Pro-Einstellungen auf der Einstellungsseite von Pass Captain setzen Version 1.7.0 voraus. Pass Captain Pro benötigt wie der Kern WordPress 7.0+ und PHP 8.5+; WooCommerce bleibt optional. Den Lizenzschlüssel aus Ihrem Kundenkonto aktivieren Sie auf der Lizenzseite des Add-ons im Menü **Pass Captain**. [Kompatibilität](/kompatibilitaet/).
