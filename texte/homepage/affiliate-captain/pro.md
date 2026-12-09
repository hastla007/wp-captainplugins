---
url: /affiliate-captain/pro/
seo_title: Affiliate Captain Pro – API, Webhooks und PayPal-Auszahlung
meta_description: Erweitern Sie Affiliate Captain mit signierten Webhooks, REST-API, White-Label-Partnerportal und automatischen PayPal-Auszahlungen.
focus_keyphrase: Affiliate Plugin Pro
---

# Ihr Partnerprogramm, verbunden mit Ihren Prozessen

Affiliate Captain Pro erweitert die Partnerverwaltung um Integrationen und Auszahlungen für wachsende Programme, Plattformen und Unternehmen mit individuellen Abläufen.

## Automatisieren Sie mit Webhooks

Signierte Webhooks (HMAC-SHA256) übermitteln Ereignisse zu Partnern, Provisionen und Auszahlungen an bis zu 20 HTTPS-Endpunkte. Fehlgeschlagene Zustellungen werden automatisch wiederholt und protokolliert. Die Ereignisse enthalten nur Kennungen und Status, keine Namen, E-Mail-Adressen oder Bankdaten. Einrichtung unter **Affiliate Captain → Webhooks**.

## Binden Sie eigene Abläufe über die API an

Die erweiterte REST-API unter `/wp-json/affiliate-captain-pro/v1` liest und pflegt Partner und Provisionen und liest Auszahlungen. Zugriff haben nur angemeldete WordPress-Benutzer mit der passenden Affiliate-Captain-Berechtigung, etwa über ein Anwendungspasswort; wiederholte Buchungsanfragen werden über einen Idempotency-Key erkannt.

## Zeigen Sie Ihr eigenes Branding

Mit dem White-Label-Partnerportal präsentieren Sie Programm und Materialien unter Ihrer Marke: eigenes Logo, Farben, Kopf- und Fußtext und Tab-Beschriftungen im Partnerbereich sowie eigener Absendername und eigene Texte in den E-Mails an Partner. Die Gutschrift-PDFs bleiben unverändert.

## PayPal-Auszahlungen automatisieren

Führen Sie PayPal-Auszahlungen über die PayPal-Schnittstelle direkt aus dem Partnerprogramm aus – per Knopf, beim Erstellen einer Auszahlung oder einmal täglich. Der Status wird bei PayPal abgefragt; ein Sandbox-Modus erleichtert den Test. Die Auszahlungen ergänzen Ihre bestehenden Auszahlungsläufe.

## Partner mit einer Bestenliste motivieren

Ein zusätzlicher Reiter im Partnerbereich zeigt eine Rangliste nach Provisionsbetrag oder Anzahl der Vermittlungen, für diesen Monat, die letzten 30 Tage, dieses Jahr oder gesamt. Gezählt werden in der Vorgabe freigegebene und ausgezahlte Provisionen. Andere Partner erscheinen anonym als „Partner #Rang“; ein Name steht nur dort, wo der Partner selbst eingewilligt hat, und Werte anderer Partner zeigen Sie nur, wenn Sie das einschalten. Meilenstein-E-Mails, etwa zur ersten freigegebenen Provision, sind optional und ab Werk aus. Einrichtung unter **Affiliate Captain → Bestenliste**.

## Team-Provisionen für Sub-Partner

Partner, die weitere Partner werben, erhalten auf Wunsch einen Anteil an deren Provisionen – auf bis zu fünf Stufen, mit einem eigenen Prozentsatz je Stufe. Die Team-Provision wird bei der Freigabe der ursprünglichen Provision gebucht; Erstattungen, Stornos und Ablehnungen werden automatisch korrigiert. Partner sehen ihr Team im Reiter „Mein Team“ und ihre Team-Provisionen mit Stufe und Bezug in der Provisionsübersicht. Die Funktion ist ab Werk aus; Stufen und Sätze legen Sie unter **Affiliate Captain → Sub-Partner** fest.

## Mehrere Partnerprogramme führen

Führen Sie mehrere Partnerprogramme mit eigenem Provisionssatz, eigener Haltefrist, Cookie-Laufzeit, Mindestauszahlung, Attributionsmodell und Bedingungsseite. Berichte lassen sich nach Programm filtern, und Partner sehen ihren Programmnamen.

## Pro-Einstellungen dort, wo Sie sie suchen

Die Einstellungen für automatische PayPal-Auszahlungen, White Label und Webhooks erscheinen im passenden Bereich der Affiliate-Captain-Einstellungen. Für Webhooks legen Sie fest, nach wie vielen fehlgeschlagenen Ereignissen ein Endpunkt abgeschaltet wird, wie lange Ereignisse für einen pausierten Endpunkt warten und wie lange das Protokoll aufbewahrt wird; die Aufbewahrungsfristen der Team-Provisionen und des Programm-Änderungsprotokolls stellen Sie ebenfalls ein. Die Pro-Einstellungen sind in Export, Import und WP-CLI des Kerns eingebunden, sodass Sie Ihre gesamte Konfiguration in einem Schritt übertragen. Logo und Absender auf Gutschriften und in E-Mails sind bereits im kostenlosen Kern enthalten; Pro ergänzt die Gestaltung von Partnerportal und E-Mail-Vorlagen.

## Jahrespläne

| Plan | Live-Websites | Preis pro Jahr |
|---|---:|---:|
| Single | 1 | 229 € |
| Business | 5 | 399 € |
| Agency | 25 | 699 € |

Alle Pläne enthalten den vollständigen Pro-Umfang.

**[Affiliate Captain Pro auswählen]([Checkout-URL])** · [Kostenlosen Kern starten]([Download-URL])

[Screenshot-Platzhalter: Zeigen Sie das Partnerportal mit angepasstem Firmenlogo, Farben und Navigation; verwenden Sie eine neutrale Demomarke und Testdaten.] · [Demo: Webhook und Auszahlung]

**Voraussetzungen:** Affiliate Captain als Kern-Plugin; die kombinierte Installation mit Affiliate Captain Pro benötigt WordPress 7.0+ und PHP 8.5+. Den Lizenzschlüssel aktivieren Sie auf der Lizenzseite im Menü **Affiliate Captain**. WooCommerce ist optional. [Kompatibilität](/kompatibilitaet/).
