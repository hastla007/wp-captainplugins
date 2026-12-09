---
url: /pass-captain/features/
seo_title: Pass Captain Funktionen – Events, Tickets und Buchungen
meta_description: Entdecken Sie Eventverwaltung, Ticketverkauf, Sitzpläne, Scanner, Servicebuchungen, Wartelisten und Integrationen in Pass Captain.
focus_keyphrase: WordPress Eventmanagement Plugin
---

# Ein durchgängiger Ablauf für Events und Services

## Termine und Veranstaltungen

Verwalten Sie Einzelveranstaltungen und Serien mit eigenen Preisstufen. Wählen Sie im Formular „Event anlegen“ eine wöchentliche Wiederholung mit bis zu 12 Terminen, legt Pass Captain daraus eine Serie an, die Sie am Event weiter bearbeiten. Veröffentlichen Sie Angebote mit Gutenberg-Blöcken, Shortcodes, Kalendern und abonnierbaren iCal-Feeds.

## Ticketverkauf und Zahlungen

Reservieren Sie Plätze zeitlich begrenzt und stellen Sie kostenlose Bestellungen direkt aus. Nehmen Sie Zahlungen per Überweisung mit GiroCode oder Schweizer QR-Rechnung, Stripe, PayPal oder Mollie an oder nutzen Sie WooCommerce. Frühbucher-, Last-minute-, Nachfrage- und Zeitfensterregeln sowie Kampagnencodes und Käuferlimits geben Ihnen Kontrolle über den Verkauf. Eine Servicegebühr je Ticket legen Sie als festen Betrag oder als Prozentsatz mit Mindest- und Höchstbetrag fest. Zusatzprodukte wie Parken oder Merch verkaufen Sie zusammen mit einem Ticket; Pakete und Kombi-Tickets bündeln mehrere Ticketarten und Zusatzprodukte eines Events, auch über mehrere Termine, zu einem Paketpreis.

## Tickets, Sitzplätze und Teilnehmer

Erstellen Sie sichere Tickets mit QR-Code und PDF und unterstützen Sie Apple- und Google-Wallet. Nutzen Sie Sitzpläne (in diesem Release als experimentell gekennzeichnet), Teilnehmerfelder und protokollierte Einwilligungen. Im Bestellportal können Teilnehmer zugewiesen, Tickets übertragen, umgetauscht oder erneut versendet und Rechnungsdaten verwaltet werden; auf Wunsch stornieren Käufer dort selbst. Ob Teilnehmername und E-Mail nach dem Kauf änderbar bleiben, legen Sie fest. Angemeldete Käufer sehen ihre Tickets unter „Mein Konto → Tickets“ (WooCommerce) oder auf einer Seite mit dem Shortcode [wpcap_my_tickets]. Festival-, Mehrtermin- und Mitgliedspässe mit eigenem Online-Verkaufsende und auf Wunsch anteiligem Preis, Gästelisten mit Freikarten sowie Kontingente je Termin oder Ticketart ergänzen den Verkauf.

## Einlass und Teamzugriff

Prüfen Sie Tickets per Webscanner oder installierbarem Offline-Scanner im Browser; der Offline-Scanner prüft auch Pässe mit begrenzter Zahl von Einlässen. Eine eigene native App liefert Pass Captain nicht mit; die Mobile-API steht für separat entwickelte Scanner-Apps bereit. In der Ticketliste filtern Sie über mehrere Events und Zeiträume, nach Status und Check-in und exportieren das Ergebnis als CSV. Weisen Sie Personal einem Event oder einzelnen Terminen zu und steuern Sie Check-out, Wiedereinlass sowie Zutritt zu Bereichen.

## Servicebuchungen und Wartelisten

Bilden Sie Kurse, Verleih und andere Ressourcen mit Zeitfenstern, Dauer, Puffer und Buchungsregeln ab. Umbuchungen, Stornofristen, No-Show-Regeln mit No-Show-Gebühr per Zahlungslink und Anbieterbestätigungen unterstützen den operativen Ablauf. Mit WooCommerce verkaufen Sie Zeitfenster einer Ressource auch als Produkt im Shop. Automatische Wartelisten bieten frei gewordene Plätze zeitlich begrenzt an.

## Abendkasse und Fiskalisierung

Verkaufen Sie vor Ort mit Kassen, Schichten, Belegen und Z-Berichten; die Kasse ist keine Registrierkasse. Wo Belege fiskalisiert werden müssen, binden Sie je Verkäufer fiskaly, efsta oder fiskaltrust an. Für die Länder, die Sie dafür auswählen (Vorgabe Deutschland und Österreich), gibt die Kasse Bar- und Kartenverkauf erst frei, wenn eine Fiskalisierung aktiv ist oder Sie das je Land ausdrücklich bestätigen. Die Kasse braucht eine Netzverbindung; ohne Netz ist nur der Einlass mit dem Offline-Scanner möglich.

## Veranstalter, Abrechnung und Betrieb

Nutzen Sie Rechnungen und Gutschriften, Erstattungsfreigaben, Regeln für mehrere Verkäufer im Warenkorb und Abrechnungen je Verkäufer. E-Mail- und SMS-Erinnerungen, Webhooks, ein HTTP/JSON-Connector für CRM, Zapier, Make oder n8n, Veranstalter-API, Voucher-Captain- und Affiliate-Captain-Anbindung ergänzen die Abläufe. Audit-Logs, rollenbezogene Datenansichten, Step-up-2FA, verschlüsselte Zugangsdaten, Systemdiagnose, Multisite-Übersicht mit Netzwerk-Vorgaben für neue Websites und WP-CLI unterstützen den professionellen Betrieb. Die Oberfläche ist auf Deutsch und vollständig ins Englische, Französische, Italienische, Spanische und Niederländische übersetzt.

## WooCommerce und Steuerprofile

WooCommerce ist optional und unterstützt Classic- und Blocks-Checkout sowie HPOS. Steuerprofile bilden Länder- und Steuerklassenkonfigurationen ab; die Steuersätze pflegt der Betreiber.

## Einstellungen und Anpassung an Ihr Land

Alles, was Sie für den Betrieb in Ihrem Land brauchen, stellen Sie im kostenlosen Kern ein.

- **Länderprofile** für Deutschland, Österreich, die Schweiz, die übrige EU und weitere Länder: Das Profil schlägt Werte wie Währung, Rechnungsnummern, Aufbewahrungsfristen und Standardtexte vor. Sie sehen jede Änderung vorher und nachher und übernehmen nur, was Sie bestätigen. Werte mit rechtlichem Gewicht prüfen Sie selbst oder mit Ihrer Beratung.
- **Währung:** Legen Sie Standardwährung und erlaubte Währungen fest und runden Sie Barbeträge an der Abendkasse auf Wunsch, etwa auf 5 Rappen.
- **Rechnungen nach Ihren Vorgaben:** Nummernmuster, Startnummer, Stellenzahl und Jahresangabe wählen Sie selbst; dazu kommen Logo, Fußzeile, Zahlungsziel und Bankverbindung. Auch Ticket-PDFs erhalten Ihr Logo und Ihre Fußzeile.
- **Einwilligungen und Pflichtlinks:** Ergänzen Sie eigene Zustimmungs-Haken im Checkout (nie vorangekreuzt, mit Nachweis), einen Alters-Haken, eine freiwillige Werbe-Einwilligung beim Kauf (standardmäßig aus) sowie Links zu Impressum und Datenschutz. Die Formulierungen bestimmen Sie.
- **Geschäftsregeln statt fester Werte:** Storno durch Käufer mit Frist und einer Stornogebühr (fester Betrag je Ticket oder Prozent vom Ticketpreis, je Event übersteuerbar, standardmäßig aus), Zugang zum Bestellportal, Protokoll- und Aufbewahrungsfristen stellen Sie selbst ein. Jede Einstellung hat eine sichere Vorgabe, einen Hilfetext und meldet ungültige Eingaben.
- **Export und Import** der Einstellungen als JSON-Datei, mit Vorschau und ohne Zugangsdaten, zum Beispiel von der Testumgebung auf die Live-Website. Einzelne Bereiche oder alles setzen Sie auf die Vorgaben zurück.
- **Änderungsprotokoll und WP-CLI:** Sie sehen, wer wann welchen Wert von was auf was geändert hat, und verwalten Einstellungen auch per Kommandozeile.
- **Einstellungsrecht:** Die Einstellungen können Sie auch Rollen ohne volle Administratorrechte überlassen; Zugangsdaten, Aufbewahrungsfristen und Deinstallation bleiben Administratoren vorbehalten.
- **Deinstallation mit Wahl:** Daten behalten (Vorgabe) oder nach ausdrücklicher Bestätigung vollständig löschen.
- **Pro-Einstellungen** für White Label, Warteraum und schreibende API erscheinen als dezente, mit „Pro“ gekennzeichnete Hinweiszeile am Ende des passenden Reiters, die Sie ausblenden können.

[Screenshot-Platzhalter: Scanneransicht nach erfolgreicher Prüfung eines ungültigen Demotickets zeigen, einschließlich Check-in-Status; QR-Code muss unbrauchbar sein.] · [Demo: Warteliste]  
[Pass Captain Pro vergleichen](/pass-captain/pro/)