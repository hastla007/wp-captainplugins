---
url: /review-captain/installation/
seo_title: Review Captain installieren – Einrichtung und Plattformen
meta_description: Installieren Sie Review Captain in WordPress, richten Sie Ihre Quellen ein und veröffentlichen Sie ein Review-Widget mit nachvollziehbaren Herkunftsangaben.
focus_keyphrase: Review Captain installieren
---

# Review Captain installieren und einrichten

Richten Sie Review Captain in WordPress ein, wählen Sie Ihre Bewertungsquellen und veröffentlichen Sie eine passende Review-Ausgabe. Der Kern verwaltet lokale und manuell kuratierte Bewertungen. Review Captain Pro ergänzt Plattformverbindungen, automatisierte Synchronisierung und Bewertungsanfragen.

## Voraussetzungen

Review Captain wird als WordPress-Plugin installiert. Für externe Plattformverbindungen benötigen Sie je nach Quelle ein berechtigtes Unternehmens- oder Entwicklerkonto sowie die erforderlichen API-Freigaben. WooCommerce ist nur erforderlich, wenn Sie WooCommerce-Ereignisse für Bewertungsanfragen nutzen. Review Captain Pro setzt das aktive kostenlose Plugin Review Captain voraus. Es muss im Plugin-Ordner `review-captain` liegen; unter einem anderen Ordnernamen lässt WordPress das Add-on nicht aktivieren.

Review Captain setzt wie alle Captain-Plugins PHP 8.5 sowie MySQL 9.7 (LTS) oder MariaDB 12.3 (LTS) voraus. Die freigegebenen Mindestversionen von WordPress sowie die getestete WooCommerce-Version werden in den Produktmetadaten und Releasehinweisen des jeweiligen Releases ausgewiesen.

## Einrichtung in wenigen Schritten

1. Installieren und aktivieren Sie Review Captain über den WordPress-Plugin-Installer oder das freigegebene ZIP-Paket.
2. Öffnen Sie „Review Captain › Dashboard“ und folgen Sie der Erststart-Checkliste.
3. Legen Sie lokale Reviews und Erfahrungsberichte an oder hinterlegen Sie unter „Review Captain › Quellen & Profile“ die Links zu Ihren externen Profilen.
4. Prüfen Sie Quellenlabel, Originalbewertung, Datum und Direktlink.
5. Installieren Sie für Pro-Funktionen das Add-on Review Captain Pro, aktivieren Sie die Lizenz und verbinden Sie die unterstützten Profile und Apps über den jeweiligen offiziellen Anbieterweg.
6. Fügen Sie den Block „Bewertungen (Review Captain)“, den Shortcode `[review_captain v="1"]` oder das Elementor-Widget ein und wählen Sie Quelle und Layout.
7. Richten Sie für zuverlässige Hintergrundjobs einen System-Cron ein, der `wp review-captain jobs run` alle fünf Minuten ausführt.
8. Prüfen Sie die Darstellung auf Mobilgeräten sowie die Hinweise zu Datenschutz und eingebundenen Drittanbietern.

## Pro-Verbindungen und Synchronisierung

OAuth-Tokens und API-Zugangsdaten werden verschlüsselt und getrennt von Review-Inhalten verwaltet. Für Google Business Profile legen Sie ein eigenes Google-Cloud-Projekt an; eine Schritt-für-Schritt-Anleitung führt durch die Freischaltung. Der Einrichtungsdialog erklärt erforderliche Kontorechte, zeigt den Verbindungsstatus und ermöglicht erneutes Verbinden oder Widerrufen. Wenn eine native Verbindung für Ihr Konto nicht verfügbar ist, nutzen Sie das offizielle Widget, den Profil-Link oder die manuelle Auswahl.

## Bewertungsanfragen testen

Aktivieren Sie automatische Anfragen erst, nachdem Sie das bestätigte Erlebnisereignis, Empfänger, Versandberechtigung (bei WooCommerce die ausdrücklich gewählte Versandgrundlage), Verzögerung, Sprache, Opt-out und Ruhezeiten geprüft haben. Pro Erlebnis und Empfänger wird höchstens eine Anfrage geplant. Versenden Sie eine Testnachricht und vergewissern Sie sich, dass keine Zielgruppe nach Zufriedenheit unterschiedlich zu öffentlichen Plattformen weitergeleitet wird.

## Nach der Installation

Testen Sie Moderation, Export und Löschung einer lokalen Review. Prüfen Sie, dass externe Bewertungen mit Quelle und Originalskala ausgezeichnet sind und nicht als eigene Bewertungen erscheinen.

[Features](/review-captain/features/) · [Kompatibilität](/review-captain/kompatibilitaet/) · [Dokumentation](/dokumentation/review-captain/)
