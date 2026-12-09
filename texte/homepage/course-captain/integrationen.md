---
url: /course-captain/integrationen/
seo_title: Course Captain Integrationen: WooCommerce und Captain Suite
meta_description: So verbindet sich Course Captain mit WooCommerce, Mitgliedschaften, Voucher, Pass, Form, Review, Affiliate und Workflow Captain – mit klaren Zuständigkeiten.
focus_keyphrase: Course Captain Integrationen
---

# Course Captain Integrationen

Course Captain funktioniert eigenständig. Integrationen sind optional und folgen einer klaren Regel: Jedes Plugin bleibt für seine eigenen Daten zuständig. Course Captain verwaltet Kurse, Zugänge, Fortschritt und Nachweise; die anderen Plugins liefern Kauf, Gutschein, Termin oder Formular und übergeben nur bestätigte Ereignisse.

## WooCommerce

Mit Course Captain Pro verbinden Sie WooCommerce-Produkte und -Variationen im Produktreiter **Kurse** mit Kursen, Zugriffsdauer und Erstattungsregel; Gruppenprodukte enthalten Plätze je Artikel. Nach bestätigter Zahlung wird der Kurszugang freigeschaltet. Erstattung, Storno oder ein verlorener Zahlungskonflikt entziehen genau diesen gekauften Zugang, ein offener Konflikt pausiert ihn; manuelle oder anderweitig bestehende Freigaben bleiben gültig. Zahlungskonflikte kommen per Webhook (PayPal oder allgemein) oder als manuelle Meldung an der Bestellung. Kurskäufe brauchen ein Kundenkonto; Gastbestellungen schalten erst nach Zuordnung eines Kontos frei. Lernende sehen ihre Kurse in **Mein Lernen**.

## Voucher Captain

Kursgutscheine verkaufen und einlösen, mit Course Captain Pro und Voucher Captain 1.1.0 oder neuer: Voucher Captain verwaltet Code und Guthaben und bestätigt die Einlösung, Course Captain vergibt danach den Kurszugang. Lernende lösen Codes im Lernbereich unter **Code einlösen** ein, nicht im WooCommerce-Warenkorb. Ein Gutschein kann für einen Kurs oder für die Kurse eines Shop-Produkts gelten; wird er storniert, endet nur dieser Zugang.

## Mitgliedschafts-Plugins

Mit Course Captain Pro wird eine Mitgliedschaft zur Zugangsquelle: Sie verbinden die Pläne unter **Course Captain → Pro-Einstellungen** mit Kursen. Der Zugang folgt dem Status der Mitgliedschaft – aktiv, pausiert, zum Laufzeitende gekündigt, abgelaufen oder erstattet. Bei einem Planwechsel wandert der Zugang ohne Lücke für Kurse, die beide Pläne enthalten. Je Mitgliedschafts-Plugin liest eine kleine Anbindung nur dessen dokumentierte Schnittstelle.

## Pass Captain

Live-Trainings, Workshops und Präsenztermine ergänzen den Online-Kurs. Pass Captain verwaltet Buchung, Ticket und Check-in; Course Captain kann aus einem gültigen Ticket einen Kurs- oder Kohortenzugang ableiten; Storno oder Erstattung des Tickets beenden nur diesen Zugang. Ein Check-in zählt nicht automatisch als Kursabschluss.

## Form Captain

Anmeldeformulare, Kursbewerbungen, Feedbackbögen und Tutoraufgaben. Form Captain verwaltet die Einsendung, Course Captain vergibt Zugänge nach einer geprüften Übergabe.

## Review Captain

Nach bestätigtem Kursabschluss kann Review Captain fair um eine Kursbewertung bitten. Bewertung, Moderation und Veröffentlichung bleiben in Review Captain.

## Affiliate Captain

Partner werben Kursteilnehmer: Affiliate Captain ordnet Kursverkäufe Partnern zu und berechnet Provisionen nach bestätigter Bestellung. Course Captain speichert keine Provisionen.

## Workflow Captain

Ereignisse wie Einschreibung, Lektionsabschluss, bestandene Prüfung, Kursabschluss, beendeter Zugang oder ausgestellter Nachweis lösen Workflows aus – etwa Hinweise, Erinnerungen oder Folgeaktionen. Workflow Captain orchestriert, Course Captain bleibt für Status und Ergebnisse zuständig.

## Technischer Integrationsstatus

Alle Integrationen nutzen öffentliche, versionierte Schnittstellen und vermeiden doppelte Verarbeitung desselben Kaufs oder Ereignisses. Eine Verbindung steht zur Verfügung, sobald beide Plugins den passenden Vertrag in kompatibler Version bereitstellen; der aktuelle Stand steht in der [Kompatibilitätsmatrix](/kompatibilitaet/). Daten tauscht eine Zugangsquelle erst aus, wenn Sie sie unter **Course Captain → Systemstatus → Integrationen** freigegeben haben. Fällt ein verbundenes Plugin aus, bleiben bestehende Kurszugänge erhalten.

[Screenshot-Platzhalter: Integrationsseite im Admin mit erkannten Plugins, Verbindungsstatus und letzter Synchronisierung zeigen; nur Testdaten verwenden.]

[Course Captain Pro](/course-captain/pro/) · [Kompatibilität](/course-captain/kompatibilitaet/) · [Alle Integrationen der Captain Suite](/integrationen/)
