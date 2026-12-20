{{- /* The support page for one app, as Markdown. Context: dict "slug" "app" (a data/apps/ file). */ -}}
{{- $app := .app -}}
{{- $o := site.Params.apps -}}
{{- $mail := printf "mailto:%s?subject=%s" $o.email (replace $app.name " " "%20") -}}
{{ $app.summary.en }}

{{ $app.platforms.en }}{{ with $app.appStore }} · [App Store]({{ . }}){{ end }} · [Privacy policy](/apps/{{ .slug }}/privacy/) · [Deutsch](#de)

## Support {#en}

Questions, problems or ideas: write to [{{ $o.email }}]({{ $mail }}). Mention your device and iOS version, and what you did just before the problem appeared.

## Questions and answers
{{ range $app.faq }}
### {{ .q.en }}

{{ .a.en }}
{{ end }}
## Hilfe auf Deutsch {#de}

{{ $app.summary.de }}

Fragen, Probleme oder Ideen: schreib an [{{ $o.email }}]({{ $mail }}). Nenne dabei dein Gerät, die iOS-Version und was du direkt vor dem Problem gemacht hast. [Datenschutzerklärung](/apps/{{ .slug }}/privacy/#de).

## Fragen und Antworten
{{ range $app.faq }}
### {{ .q.de }}

{{ .a.de }}
{{ end }}
