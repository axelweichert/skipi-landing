# Changelog – Skipi Landing Page

## [1.3.91] – 2026-12-08 (OWL-2755)
- Downloads: Skipi für Mac 1.0.5 und für Windows 1.0.3, App-Symbol „Sk“ im Adobe-Stil.

## [1.3.90] – 2026-12-08 (OWL-2755)
- Downloads: Skipi für Mac 1.0.4 und für Windows 1.0.2, App-Symbol „Sk“ ohne Rahmen.

## [1.3.89] – 2026-12-08 (OWL-2759)
- Mac-Download: Die Dateien `Skipi-mac.dmg` und `.zip` sind jetzt wirklich die von Skipi für Mac 1.0.3 (1.3.88 hatte nur die Versionsanzeige geändert, ausgeliefert wurde weiter 1.0.2). Größenangabe 0,9 MB.

## [1.3.88] – 2026-12-07 (OWL-2755)
- Downloads: Skipi für Mac 1.0.3 und für Windows 1.0.1 mit neuem App-Symbol „Sk“.

## [1.3.87] – 2026-12-07 (OWL-2709)
- Mac-Download auf Skipi für Mac 1.0.2 (notarisierte DMG) aktualisiert; Anzeige „Version 1.0.2 · 1,3 MB“ statt „1.0.0“. FAQ, llms.txt und llms-full.txt verlinken die DMG statt der Zip-Datei.

## [1.3.86] – 2026-12-07 (OWL-2709)
- Datenschutzerklärung: Referenzbilder, Personenbilder und Backups liegen jetzt in R2 mit EU-Bindung (Skipi 2.4.62), nicht mehr in Nordamerika.

## [1.3.85] – 2026-12-06 (OWL-2709)
- „Warum Skipi“ (alle 6 Sprachen): kein Vergleich mit anderen Tools mehr; neu „Skipi erkennt neben der Startnummer auch Fahrzeugoptik und Gesichter.“
- „Über uns“ (alle 6 Sprachen): „proprietär“ gestrichen, die KI-Systeme bauen auf KI-Diensten führender Cloud-Anbieter auf; „Daten bleiben in Europa“ ersetzt durch „Verarbeitung nach DSGVO“ (R2-Ablagen liegen laut Cloudflare in Nordamerika, Google Vision und KI-Anbieter teils in den USA).
- Workflow: „Z. B. 30 Minuten statt 4–6 Stunden“, Zeiten mit „ca.“ als Beispiel gekennzeichnet (alle 6 Sprachen).
- Backup-Zubuchoption, FAQ, Schema.org, llms.txt/llms-full.txt: keine Aussage „in der EU“ bzw. „nutzergetrennt“ mehr; Bildgrößen richtig (Startnummer max. 1.600 px, Bildanalyse im Browser bis 4.096 px).
- Datenschutzerklärung an den Betrieb angepasst: Gesichtserkennung mit AWS Rekognition (IndexFaces, SearchFacesByImage, DetectFaces) als biometrische Daten nach Art. 9 DSGVO, gemeinsame Collections skipi-drivers und skipi-persons, Region, Löschung; alle KI-Dienste mit Sitz (Google Vision global, Vertex AI europe-west1, Claude, Inkling 2 Small über Cloudflare AI Gateway); Speicherorte D1/R2; Anmeldung mit Kennwort, Microsoft, TOTP und Passkey statt Magic Link; Adobe Fonts, Google Fonts, Cloudflare Stream; Cookies; Stand 6. Dezember 2026.

## [1.3.84] – 2026-12-06 (OWL-2733)
- Datenschutz: Abschnitt 6 nennt jetzt auch Claude (Anthropic) und weitere KI-Modelle über Cloudflare. Neu ist ein Hinweis nach der KI-Verordnung, dass erkannte Startnummern und Zuordnungen KI-Ergebnisse sind. Stand Dezember 2026.

## [1.3.83] – 2026-12-02 (OWL-2676)
- „Für macOS laden“ liefert jetzt die notarisierte DMG (Skipi-mac.dmg) statt der Zip-Datei. Hinweistext in allen sechs Sprachen angepasst. Die Zip-Datei bleibt erreichbar.

## [1.3.82] – 2026-12-01 (OWL-2676)
- Skipi für Mac 1.0.1 zum Download: signiert und von Apple notarisiert. Der Hinweis „Rechtsklick → Öffnen“ entfällt in allen sechs Sprachen.

## [1.3.81] – 2026-11-18 (OWL-2559)
- Kontaktformular gegen Werbung geschützt: Cloudflare Turnstile (lädt erst beim Öffnen des Kontaktfensters), Inhaltsprüfung, nur noch Aufrufe von der eigenen Seite, Angaben werden in der Mail maskiert. Datenschutzerklärung ergänzt.

## [1.3.80] – 2026-11-15
- Tarife: Unlimited 6.000 Token/Monat (statt 7.500), Agency 14.000 Token/Monat (statt 20.000), Preise unverändert (OWL-2466)
- Korrektur: Agency stand auf Französisch, Italienisch, Spanisch und Portugiesisch mit 50.000 Token

## [1.3.79] – 2026-11-14
- Skipi für Mac 1.0.0 (Versionsnummer gleichgezogen mit Windows und Linux)

## [1.3.78] – 2026-11-14
- Skipi für Linux zum Download (Linux-App 1.0.0, /download/Skipi-linux.tar.gz aus R2 „skipi-downloads“)
- Bereich „Apps“: dritte Karte Linux; Texte auf Browser, Mac, Windows **und** Linux umgestellt (alle 6 Sprachen, FAQ, Schema.org, llms.txt)

## [1.3.77] – 2026-11-14
- Skipi für Windows zum Download (Windows-App 1.0.0, /download/Skipi-windows.zip aus R2 „skipi-downloads“, weil größer als 25 MiB)
- Bereich „Apps“: Mac und Windows nebeneinander; Menüpunkt „Apps“; Texte auf Browser, Mac **und** Windows umgestellt (Hero, „Browser oder App“, Cloud Native, Abschlussaufruf, FAQ, Meta-Beschreibung, Schema.org, llms.txt/llms-full.txt, alle 6 Sprachen)
- Fehlendes `</p>` im Mac-Hinweis ergänzt

## [1.3.76] – 2026-11-13
- Neuer Bereich „Skipi für Mac“ mit Download (Mac-App 0.6.3, /download/Skipi-mac.zip), Menüpunkt „Mac-App“, in allen 6 Sprachen
- workers.dev und Vorschau-Adressen dauerhaft aus (OWL-2360), Prüfung vor jedem Deploy
- Texte auf Browser **und** Mac-App umgestellt: Hero, „Browser oder Mac-App“, Cloud-Native-Bereich, Abschlussaufruf, FAQ „Muss ich eine Software installieren?“, Meta-Beschreibung, Schema.org, llms.txt/llms-full.txt (alle 6 Sprachen)
- Datenschutz-Angabe präzisiert: Vorschaubilder für die KI im Browser max. 800 px, in der Mac-App max. 1.600 px

## [1.3.75] – 2026-04-21
- PowerUp-Token-Pakete erhöht (ehrliche Marge):
  - 5 €/500 → 9 €/500
  - 12 €/1.500 → 19 €/1.200
  - 35 €/5.000 → 49 €/3.000
  - NEU: 99 €/6.500
- Preise nun konsistent mit monatlichen Abo-Plänen (gleicher €/Token)

## [1.3.74] – 2026-04-21
- i18n: „Warum Skipi" Übersetzungen für FR, IT, ES, PT ergänzt

## [1.3.73] – 2026-04-21
- Preise und Token-Pakete aktualisiert (nach Marktanalyse):
  - Advanced: 1.200 Token (statt 2.000)
  - Premier: 49 € / 3.000 Token (statt 39 € / 6.000)
  - Unlimited: 99 € / 7.500 Token (statt 89 € / 15.000)
  - Agency: 249 € / 20.000 Token (statt 199 € / 50.000)
  - Essentials 9 € / 500 Token unverändert
- Schema.org JSON-LD Offers synchron
- FAQ-Richtwert aktualisiert (DTM-Wochenende ca. 3.000–4.000 Token)
- FAQ-Preisübersicht aktualisiert
- i18n DE + EN: neue Beträge
- NEU: „Warum Skipi" Vergleichs-Box unter Pricing — hebt visuellen Fahrzeug-Match und Gesichtserkennung hervor

## [1.3.39] – 2026-04-18
- NEU: Über-uns-Sektion mit Foto von Axel Weichert, vollständiger Biografie und Links zu weichert.at + 100octane.de
- Nav: „Über uns" Link in alle 6 Sprachen ergänzt
- i18n: about.* Keys (label, h2, p1–p4, footer, location) in DE/EN/FR/IT/ES/PT

## [1.3.38] – 2026-04-18
- BUGFIX: Pricing-Sektion war nur auf Deutsch – data-i18n-Attribute fehlten komplett bei Advanced, Premier, Unlimited Feature-Listen und gesamtem Agency-Banner
- i18n: Agency-Banner vollständig übersetzt (Tagline, 6 Features, CTA) in DE/EN/FR/IT/ES/PT
- i18n: Neue Keys agency.tagline, agency.f1–f3, agency.f5–f6, agency.cta in allen 6 Sprachen

## [1.3.37] – 2026-04-18
- BUGFIX: Sprachschalter defekt – unescapter Apostroph in französischer Übersetzung (l'une) hat den gesamten i18n-Block zum Absturz gebracht

## [1.3.36] – 2026-04-18
- PowerUp-Sektion: Titel „Mehr Token benötigt?" → „PowerUps gefällig?" (alle 6 Sprachen)
- PowerUp-Sektion: Neues zweispaltiges Layout — Token-Pakete links, Backup Add-on rechts
- Backup Add-on: 5 €/Monat, Checkbox „Zum Plan hinzufügen", orangefarbener Rahmen bei Aktivierung
- Backup Add-on: Bei Aktivierung erhalten alle Plan-Buttons automatisch &addon=backup in der URL
- i18n: Neue Keys pu.token_title, pu.backup_title, pu.backup_desc, pu.backup_hint, pu.backup_add, pu.backup_selected in allen 6 Sprachen

## [1.3.24] – 2026-04-18
- FIX: Security-Sektion: Orange statt Blau als Akzentfarbe, nur 2 Stat-Karten (400+ TBps + &lt;2ms Latenz), 330+ und 13.000+ entfernt

## [1.3.22] – 2026-04-17
- i18n: Vollständige Übersetzung aller 6 Sprachen (DE/EN/FR/IT/ES/PT)
- i18n: 118 übersetzte Elemente auf der gesamten Seite
- i18n: Dropdown-Bug behoben

## [1.3.21] – 2026-04-17
- SEO: AggregateRating 4.9/5 Schema hinzugefügt
- SEO: Sitemap-Datum aktualisiert
- SEO: FAQ-Schema von 5 auf 9 Fragen erweitert
- GEO: llms-full.txt angelegt (vollständige Produktbeschreibung)
- i18n: Sprachauswahl DE/EN/FR/IT/ES/PT mit Flaggen-Dropdown
- i18n: Erkennt automatisch Browsersprache, speichert Auswahl

## [1.3.20] – 2026-04-17
- GEO: llms.txt angelegt (ChatGPT, Claude, Perplexity)
- robots.txt: AI-Crawler explizit erlaubt + llms.txt Referenz

## [1.3.19] – 2026-04-17
- EU-Infrastruktur → Cloudflare EU-Infrastruktur

## [1.3.18] – 2026-04-17
- Tech-Stack anonymisiert: Google Vision/Vertex AI → OptiMatch AI / SuperMatch AI

## [1.3.17] – 2026-04-17
- Light Mode Logo: zurück zu filter invert+hue-rotate

## [1.3.16] – 2026-04-17
- BUGFIX: Light Mode Logo – dunkler Hintergrund statt blauer Filter (CI erhalten)

## [1.3.15] – 2026-04-17
- Light Mode: skipi-Logo in schwarz dargestellt (CSS filter invert+hue-rotate)

## [1.3.14] – 2026-04-17
- NEU: Dark/Light Mode Toggle in der Navigation

## [1.3.13] – 2026-04-17
- UI: Premier-Karte pulsiert als ganzes Feld (orange Glow-Animation)

## [1.3.12] – 2026-04-17
- BUGFIX: Empfohlen-Badge pulsiert jetzt sichtbar (scale+color statt box-shadow)

## [1.3.11] – 2026-04-17
- UI: Alle Serien-Tags orange (nicht nur ausgewählte)
- UI: Empfohlen-Badge pulsiert orange

## [1.3.10] – 2026-04-17
- Pricing: Agency-Banner ebenfalls anklickbar und auswählbar

## [1.3.9] – 2026-04-17
- Pricing: Karten sind anklickbar – Klick markiert Plan mit orangem Rahmen und ändert Button auf orange

## [1.3.8] – 2026-04-17
- Pricing: Agency als Enterprise-Banner unter den 4 Standard-Karten

## [1.3.7] – 2026-04-17
- Pricing: Agency-Plan (199€, 50.000 Token, 20 Seats) ergänzt

## [1.3.6] – 2026-04-16
- Pricing Buttons mit ?plan= Parameter (Checkout-Flow)

## [1.3.5] – 2026-04-16
- Footer: Impressum, Datenschutz (DSGVO/TDDDG-konform)

## [1.3.4] – 2026-04-16
- OG-Bild hinzugefügt (1200x630px)
- Serien: Markennamen zurück (WEC/NLS/GTWC/DTM), orange Tags, Deutsche Bergmeisterschaft ergänzt

## [1.3.3] – 2026-04-16
- Markenrecht: ADAC/WEC/NLS/GTWC/DTM durch neutrale Begriffe ersetzt

## [1.3.2] – 2026-04-16
- Pricing: KI-OCR in allen Plänen, Vertex AI ab Premier, Premium Support Unlimited

## [1.3.1] – 2026-04-16
- Responsive: Tablet (900px) + Mobile (600px), Pricing 4→1 Spalte, Footer, FAQ

## [1.3.0] – 2026-04-16
- SEO: Meta/OG/Twitter/Schema.org, GEO: FAQ-Sektion mit JSON-LD, robots.txt, sitemap.xml

## [1.2.0] – 2026-04-16
- Pricing: echte Pläne (Essentials/Advanced/Premier/Unlimited), Tryout Banner, PowerUp Sektion

## [1.1.6] – 2026-04-16
- Hero: Logo-Höhe auf 240px

## [1.1.0] – 2026-04-16
- Logo: skipi-logo-dark.svg in Nav, Hero und Footer
- Font: Century Gothic, Gewichte 400/900

## [1.3.41] – 2026-04-18
- NEU: Kontaktformular-Modal (Name, E-Mail, Nachricht) mit Resend-Versand an axel@weichert.at
- Worker: /api/contact POST-Endpoint
- i18n: contact.* Keys in DE/EN/FR/IT/ES/PT
- BUGFIX: stat-num Farbe (#fff → var(--text0)) – Zahlen im Light Mode jetzt schwarz statt weiß

## [1.3.48] – 2026-04-19
- Workflow-Sektion: "Event" → eigene Begriffe (Rennen fotografieren, Rennwochenende etc.) in 6 Sprachen
- "Import Lightroom" → "Import ins Bildarchiv" in 6 Sprachen
- "Manuelles Tagging" → "Manuelles Verschlagworten" in 6 Sprachen
- Zeiten: 8–12 Std → 6–10 Std (manuell gesamt), 6–10 Std → 4–6 Std (Tagging-Schritt)
- stat.hours + wf.h2 angepasst in allen 6 Sprachen

## [1.3.50] – 2026-04-19
- NEU: Cloud Native Feature-Card nach Workflow-Sektion
- USP: Keine App, kein Upload, 100 Fotos in unter 2 Minuten, Browser-basiert
- i18n: cn.* Keys in DE/EN/FR/IT/ES/PT

## [1.3.53] – 2026-04-19
- NEU: Cloud Native Sektion nach Workflow – section-label (orange), h2, Untertitel, 5 Feature-Boxen
- Feature-Boxen im gleichen Stil wie Infrastruktur/Security-Kacheln (BSI C5, DSGVO etc.)
- USPs: Keine Installation, Kein Upload, 100 Fotos unter 2 Min, Mac/Win/Linux, Auto-Updates
- i18n: cn.* Keys (label, h2, sub, f1t/d–f5t/d) in DE/EN/FR/IT/ES/PT

## [1.3.52] – 2026-04-19
- Cloud Native: Nur section-label + h2 + Untertitel (ohne Boxen)

## [1.3.51] – 2026-04-19
- Cloud Native: feature-card wide Layout (wird durch v1.3.52 überschrieben)

## [1.3.50] – 2026-04-19
- NEU: Cloud Native Feature-Card nach Workflow-Sektion (erste Version)

## [1.3.49] – 2026-04-19
- Workflow: Import-Bezeichnung → "Import Lightroom / Photo Mechanic / Luminar" in 6 Sprachen

## [1.3.48] – 2026-04-19
- Workflow-Sektion: "Event" → eigene Begriffe (Rennen fotografieren etc.) in 6 Sprachen
- "Import Lightroom" → eigene Bezeichnung in 6 Sprachen
- "Manuelles Tagging" → "Manuelles Verschlagworten" in 6 Sprachen
- Zeiten: 8–12 Std → 6–10 Std (manuell), 6–10 Std → 4–6 Std (Tagging), stat.hours + wf.h2 angepasst

## [1.3.55] – 2026-04-19
- BUGFIX: h2 em – kein Kursiv, gleiche Größe/Gewicht wie Headline (font-style:normal, font-size:inherit)
- CTA: "Bereit für deinen ersten Event mit Skipi?" → "Bereit für dein erstes Rennwochenende mit Skipi?" in 6 Sprachen

## [1.3.56] – 2026-04-19
- BUGFIX: Security-Sektion h2 Inline-Style entfernt – Schriftgröße/Gewicht jetzt identisch mit allen anderen Überschriften

## [1.3.57] – 2026-04-19
- BUGFIX: h1 Safari – line-height 1.0 → 1.05 verhindert Ineinanderlaufen der Zeilen
- h1 -webkit-font-smoothing: antialiased für konsistenteres Safari-Rendering

## [1.3.61] – 2026-04-19
- Century Gothic als Self-Hosted Web-Font eingebunden (centurygothic.ttf + centurygothic_bold.ttf)
- @font-face für Regular (400) und Bold/Black (700-900)
- Font-Stack zurück auf Century Gothic als primärer Font
- Nunito Sans bleibt als Fallback

## [1.3.62] – 2026-04-19
- Font: Adobe Fonts (Typekit) statt Self-Hosting – pvm2dym.css
- Font-Stack: "century-gothic" (Adobe) als primär
- TTF-Dateien aus Repo entfernt – lizenzkonform

## [1.3.65] – 2026-04-19
- NEU: Video-Sektion nach Workflow – Cloudflare Stream Embed
- Label "Kinderleicht", Headline, Subtext, 3 Bullets, Video im Rahmen
- i18n: demo.* Keys in DE/EN/FR/IT/ES/PT

## [1.3.67] – 2026-04-19
- BUGFIX: Demo-Sektion Bullets auf Mobile via .demo-bullets CSS-Klasse korrekt gestapelt
- CHANGELOG nachgepflegt für v1.3.65+66

## [1.3.71] – 2026-04-20
- SEO/GEO: llms.txt aktualisiert – neue Feature-Namen, ADAC GT4, Backup, Demo-URL
- SEO: Schema.org Agency-Plan ergänzt, softwareVersion auf 1.6.188, neue featureList-Einträge
- SEO: Sitemap lastmod auf 2026-04-20 aktualisiert
