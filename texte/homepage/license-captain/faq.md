---
url: /license-captain/faq/
seo_title: License Captain FAQ – WordPress-Lizenzen und Updates
meta_description: Antworten zu License Captain: Lizenzserver für WooCommerce und Client für Ihre WordPress-Plugins.
focus_keyphrase: WordPress Lizenzmanager FAQ
---

# Fragen zu License Captain

## Was ist in License Captain enthalten?
Server und Client. Der Server läuft als Plugin in Ihrem WooCommerce-Shop, der Client wird in Ihre eigenen Plugins eingebunden. License Captain richtet sich an Unternehmen, die eigene Plugins oder Softwareprodukte lizenzieren und Updates bereitstellen möchten.

## Benötige ich WooCommerce?
Für den Server ja: WooCommerce dient als Shop für Lizenzprodukte und Bestellungen. Der Server setzt WooCommerce 11.2.2 oder neuer voraus. Die Websites Ihrer Kunden brauchen kein WooCommerce – dort läuft nur Ihr Plugin mit dem eingebundenen Client (WordPress 7.0+, PHP 8.5+).

## Wie wird eine Lizenz erstellt?
Nach erfolgreicher Zahlung erhält jede gekaufte Produkteinheit eine Lizenz mit dem im Produktplan festgelegten Abrechnungsintervall, Website-Limit und den Berechtigungen. Der Kauf setzt ein Kundenkonto voraus.

## Kann ich eine Website wechseln?
Ja. Kunden deaktivieren nicht mehr benötigte Websites im Kundenkonto und geben damit einen Platz frei; nach einem Domainumzug überträgt der Client die Aktivierung auf die neue Adresse. Das Limit zählt Live-Websites; in der Vorgabe ist je Live-Website eine Staging-Website frei, dazu kommen mindestens fünf lokale Entwicklungsinstallationen. Beide Zahlen stellen Sie global oder je Plan ein.

## Sind automatische Verlängerungen verfügbar?
Ja. Kunden können manuell mit jeder Shop-Zahlungsart verlängern oder im Checkout die automatische Verlängerung über das offizielle WooCommerce-Stripe-Gateway wählen. Vor jeder Abbuchung erhalten sie einen Hinweis. Eine automatische Verlängerung über PayPal wird nicht angeboten; PayPal-Kunden verlängern manuell.

## Wie erhalten meine Plugins Updates?
Sie laden Releases im Shop hoch oder registrieren eine HTTPS-Paketadresse mit Prüfsumme. Der Client in Ihrem Plugin fragt über die signierte API nach Updates und bindet sie in die normale WordPress-Updateanzeige ein; lizenzierte Installationen erhalten kurzlebige Einmal-Downloadlinks.

## Wie sieht ein Lizenzschlüssel aus?
Neue Schlüssel haben 34 Zeichen, zum Beispiel `WPLC-ABCDE-FGHJK-MNPQR-STVWX-YZ012`. Groß- und Kleinschreibung, Leerzeichen und fehlende Bindestriche spielen bei der Eingabe keine Rolle. Statt `WPLC` können Sie vor dem ersten Verkauf eigene vier Zeichen festlegen. Ältere Schlüssel mit 106 Zeichen bleiben gültig.

## Müssen meine Kunden ein zusätzliches Plugin installieren?
Nein. Der License-Captain-Client wird mit Ihrem Plugin ausgeliefert. Ihre Kunden geben ihren Lizenzschlüssel direkt in Ihrem Plugin ein.

## Kann ich Release-Notizen anzeigen?
Ja. Produkt-Changelogs können über den Shortcode `[wplc_changelog]` oder den Block „Änderungsprotokoll“ ausgegeben werden. Für Lizenzliste und Preistabelle gibt es ebenfalls Shortcode und Block.

## Funktioniert License Captain mit WooCommerce Subscriptions?
License Captain verlängert Lizenzen selbst. Produkte von WooCommerce Subscriptions lassen sich nicht als Lizenzprodukte zuordnen.

## Kann ich Lizenzereignisse an andere Systeme senden?
Ja. Unter **WooCommerce → Lizenz-Webhooks** richten Sie Endpunkte ein, die Ereignisse wie neue Lizenz, Statuswechsel, Planwechsel, Aktivierung oder veröffentlichtes Release als signierte HTTPS-Anfrage erhalten. Fehlgeschlagene Zustellungen werden wiederholt und protokolliert.

## Läuft der Server in einem Multisite-Netzwerk?
Ja, jede Website des Netzwerks ist dabei ein eigener, unabhängiger Lizenzserver mit eigenen Lizenzen, Releases und API-Endpunkten. Vorgesehen ist der Betrieb auf der einen Shop-Website.

## Kann ich Fristen und Regeln an mein Land und mein Geschäft anpassen?
Ja. Kulanzzeit, Wiederholungsversuche, Verlängerungsfenster, Aufbewahrungsfristen, Zustimmungstexte und die Regeln für Staging- und Entwicklungswebsites stellen Sie auf der Einstellungsseite ein. Länderprofile für Deutschland, Österreich, die Schweiz und die EU schlagen Werte vor, die Sie vor der Übernahme sehen und selbst prüfen; rechtlich verbindlich sind sie nicht. Ihre Einstellungen lassen sich als JSON-Datei exportieren und in einen anderen Shop übernehmen.

[Features ansehen](/license-captain/features/) · [Preise und Pläne](/license-captain/preise/) · [Support](/support/)
