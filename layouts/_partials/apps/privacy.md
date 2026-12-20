{{- /* The privacy policy for one app, as Markdown. Context: dict "slug" "app" (a data/apps/ file). */ -}}
{{- $app := .app -}}
{{- $o := site.Params.apps -}}
_Last updated {{ $app.updated }}. [Deutsche Fassung weiter unten.](#de)_

## Privacy Policy {#en}

This policy explains what personal data {{ $app.name }} for {{ $app.platforms.en }} processes, why, and what your rights are.

### Who is responsible

{{ $o.owner }}, {{ $o.address }}. Email: [{{ $o.email }}](mailto:{{ $o.email }}). See also the [imprint](/imprint/).

### On your device

{{ $app.onDevice.en }}
{{ if $app.gameCenter }}
### Game Center

{{ with $app.gameCenterText }}{{ .en }}{{ else }}Online play, friends, achievements and leaderboards use Apple's Game Center. When you are signed in, Game Center gives the app your nickname and player ID, shows them to the players you meet, and carries the moves of online games between devices. Apple runs Game Center under its own [privacy policy](https://www.apple.com/legal/privacy/). The app uses this data only for the game you are playing; no server of mine stores it.{{ end }}
{{ end }}{{ if $app.purchases }}
### In-app purchases

Purchases are handled entirely by Apple. The app only learns which purchases your Apple Account owns; I never see your name or payment details. Apple's sales reports to me do not identify you.
{{ end }}{{ range $app.notes }}
### {{ .title.en }}

{{ .text.en }}
{{ end }}
### App Store statistics and crash reports

Apple gives developers download and usage statistics that do not identify you, and crash reports if you chose to share them with app developers (Settings, Privacy & Security, Analytics & Improvements).
{{ range $app.processors }}
### {{ .name }}

**What for.** {{ .purpose.en }}

**What is sent.** {{ .data.en }}

**When.** {{ .when.en }}

**Legal basis.** {{ .basis.en }}

**Storage and transfer.** {{ .retention.en }} Recipient: {{ .name }}, {{ .country.en }}. [Privacy policy of {{ .name }}]({{ .privacyUrl }}).
{{ end }}
### What {{ $app.name }} does not do

No tracking across apps or websites, no advertising, no analytics or advertising SDKs, and no sale of data.

### Your rights

Under the GDPR you have the right to access, rectification, erasure, restriction of processing, data portability and objection, and you can withdraw a consent at any time with effect for the future. As nothing is kept on servers of mine, deleting the app removes what it stored; for anything else, write to [{{ $o.email }}](mailto:{{ $o.email }}). You may also complain to a data protection authority, for example the Bavarian State Office for Data Protection Supervision (BayLDA), Promenade 18, 91522 Ansbach, Germany.

### Changes

When the app's handling of data changes, this page changes with it; the date at the top shows the latest version.

## Datenschutzerklärung {#de}

Diese Erklärung beschreibt, welche personenbezogenen Daten {{ $app.name }} für {{ $app.platforms.de }} verarbeitet, wozu, und welche Rechte du hast.

### Verantwortlich

{{ $o.owner }}, {{ $o.addressDe }}. E-Mail: [{{ $o.email }}](mailto:{{ $o.email }}). Siehe auch das [Impressum](/imprint/).

### Auf deinem Gerät

{{ $app.onDevice.de }}
{{ if $app.gameCenter }}
### Game Center

{{ with $app.gameCenterText }}{{ .de }}{{ else }}Online-Spiel, Freunde, Erfolge und Bestenlisten laufen über Apples Game Center. Wenn du angemeldet bist, übergibt Game Center der App deinen Spitznamen und deine Spieler-ID, zeigt sie den Leuten, mit denen du spielst, und überträgt die Züge von Online-Partien zwischen den Geräten. Apple betreibt Game Center nach seiner eigenen [Datenschutzrichtlinie](https://www.apple.com/de/legal/privacy/). Die App nutzt diese Daten nur für die laufende Partie; kein Server von mir speichert sie.{{ end }}
{{ end }}{{ if $app.purchases }}
### In-App-Käufe

Käufe wickelt vollständig Apple ab. Die App erfährt nur, welche Käufe zu deinem Apple-Konto gehören; deinen Namen oder deine Zahlungsdaten sehe ich nie. Apples Verkaufsberichte an mich lassen keinen Rückschluss auf dich zu.
{{ end }}{{ range $app.notes }}
### {{ .title.de }}

{{ .text.de }}
{{ end }}
### App-Store-Statistiken und Absturzberichte

Apple stellt Entwicklern Download- und Nutzungsstatistiken bereit, die dich nicht identifizieren, und Absturzberichte, wenn du deren Weitergabe an App-Entwickler erlaubt hast (Einstellungen, Datenschutz & Sicherheit, Analyse & Verbesserungen).
{{ range $app.processors }}
### {{ .name }}

**Wozu.** {{ .purpose.de }}

**Was gesendet wird.** {{ .data.de }}

**Wann.** {{ .when.de }}

**Rechtsgrundlage.** {{ .basis.de }}

**Speicherung und Übermittlung.** {{ .retention.de }} Empfänger: {{ .name }}, {{ .country.de }}. [Datenschutzerklärung von {{ .name }}]({{ .privacyUrl }}).
{{ end }}
### Was {{ $app.name }} nicht tut

Kein Tracking über Apps oder Websites hinweg, keine Werbung, keine Analyse- oder Werbe-SDKs und kein Verkauf von Daten.

### Deine Rechte

Nach der DSGVO hast du das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch, und du kannst eine Einwilligung jederzeit mit Wirkung für die Zukunft widerrufen. Da nichts auf Servern von mir gespeichert wird, entfernt das Löschen der App alles, was sie gespeichert hat; für alles andere schreib an [{{ $o.email }}](mailto:{{ $o.email }}). Du kannst dich außerdem bei einer Datenschutzaufsichtsbehörde beschweren, zum Beispiel beim Bayerischen Landesamt für Datenschutzaufsicht (BayLDA), Promenade 18, 91522 Ansbach.

### Änderungen

Wenn sich der Umgang der App mit Daten ändert, ändert sich diese Seite mit; das Datum oben zeigt die aktuelle Fassung.
