---
url: /workflow-captain/faq/
seo_title: Workflow Captain FAQ – WordPress-Automatisierung und Pro
meta_description: Antworten zu Workflow Captain Free und Pro, WooCommerce, Captain-Integrationen, Webhooks, Lizenz, Preisen und Systemanforderungen.
focus_keyphrase: Workflow Captain FAQ
---

# Häufige Fragen zu Workflow Captain

## Was macht Workflow Captain?

Workflow Captain verbindet WordPress- und WooCommerce-Ereignisse sowie Zeitpläne mit Bedingungen, Wartezeiten und Aktionen. Pro ergänzt Captain-Suite-Provider, Webhooks und n8n, eigene Connectoren, netzwerkweite Multisite-Workflows, erweiterte Logik und längere Protokolle.

## Ist Workflow Captain kostenlos?

Ja. Der Kern ist kostenlos und enthält unbegrenzte Workflows und Ausführungen für WordPress und WooCommerce. Workflow Captain Pro ist ein separates, kostenpflichtiges Add-on mit Suite-Integrationen und erweiterten Funktionen.

## Muss WooCommerce installiert sein?

Nein. Workflows mit WordPress-Auslösern und Zeitplänen lassen sich ohne WooCommerce nutzen. Für die WooCommerce-Auslöser (Bestellung angelegt, bezahlt, Statuswechsel, erstattet, storniert) wird WooCommerce 11.2.2 oder neuer benötigt. „Bestellung bezahlt“ löst bei Überweisung, Scheck und Nachnahme nie aus; verwenden Sie dafür den Statuswechsel auf „In Bearbeitung“.

## Welche Captain-Plugins kann ich verbinden?

Pro enthält Provider für Voucher Captain, Pass Captain, Affiliate Captain, Form Captain und Review Captain. Das jeweilige Plugin muss installiert sein und einen kompatiblen Providervertrag bereitstellen; zusätzlich braucht jede Automation mit einem Captain-Plugin eine gültige Lizenz von dessen Pro-Add-on (zum Beispiel Pass Captain Pro).

## Läuft die Automatisierung in einer externen Cloud?

Nein. Workflows und deren Ausführung liegen auf Ihrer WordPress-Website. Ein externer Dienst wird nur genutzt, wenn Sie ausdrücklich einen Webhook oder einen separaten Connector einrichten.

## Welche Pro-Pläne gibt es?

Single kostet 129 € pro Jahr für 1 Live-Website, Business 229 € für 5 und Agency 399 € für 25. Alle Pläne enthalten denselben Pro-Funktionsumfang; sie unterscheiden sich bei Site-Limit und Supportstufe.

## Enthält Pro Task-Credits oder Ausführungslimits?

Nein. Es gibt keine Task-Credits oder monatlichen Run-Limits. Technische Queue-Schutzgrenzen können Jobs verzögern oder verständlich ablehnen, verursachen aber keine zusätzlichen Kosten.

## Was passiert bei Lizenzablauf?

Die Pro-Funktionen werden angehalten; betroffene Automationen pausieren. Workflows, Versionen, Protokolle und gespeicherte Ereignisse bleiben lesbar, nichts wird gelöscht. Ereignisse der Captain-Plugins werden in dieser Zeit nicht erfasst und später nicht nachgeholt; geplante Schritte laufen nicht. Nach der Verlängerung geben Sie pausierte Läufe nach einer Vorschau einzeln oder gesammelt frei. Workflows, die nur Auslöser und Aktionen des kostenlosen Kerns nutzen, laufen weiter.

## Kann ich beliebigen PHP-Code oder jede App verbinden?

Nein. Freier PHP-/SQL-Code, willkürliche HTTP-Ziele und eine breite native App-Bibliothek gehören nicht zum V1-Umfang. Eigene Systeme können mit Pro über versionierte Connectoren, signierte Webhooks oder n8n angebunden werden. Bis Workflow Captain Pro erscheint, laufen eigene Connectoren auch im kostenlosen Kern.

## Kann ich Workflow Captain an mein Land und meine Abläufe anpassen?

Ja, im kostenlosen Kern. Länderprofile für Deutschland, Österreich, die Schweiz, die EU allgemein und andere Länder schlagen Werte für Ruhezeit, Sendetage, Tagesgrenze je Kunde, Aufbewahrungsfristen und Zeitzone vor; Sie sehen Vorher und Nachher und bestätigen jede Änderung. Der Einrichtungsassistent unter **Workflow Captain → Einrichtung** führt durch Länderprofil, Absender und Fußzeile. Danach passen Sie alles selbst an und übertragen die Einstellungen per Export und Import auf weitere Websites. Die Vorschläge ersetzen keine Rechtsberatung.

## Welche Voraussetzungen gelten?

Workflow Captain setzt WordPress 7.0+ und PHP 8.5+ voraus; empfohlen sind MySQL 9.7 oder MariaDB 12.3. WooCommerce ist optional und wird ab Version 11.2.2 unterstützt. Die Mindeststände der einzelnen Suite-Provider stehen in der [Kompatibilitätsübersicht](/workflow-captain/kompatibilitaet/).

[Installation](/workflow-captain/installation/) · [Features](/workflow-captain/features/) · [Preise](/preise/) · [Support](/support/)
