{{- $section := path.Base (replace .File.Dir "\\" "/") -}}
{{- $number := .File.ContentBaseName -}}
{{- $series := slice "callums-column" "sallys-diary" "dialogues" "the-quiet-revolt" "library" -}}
{{- if not (in $series $section) -}}
  {{- errorf "Use a series folder under posts, e.g. posts/sallys-diary/00015.ja.md" -}}
{{- end -}}
{{- if not (findRE "^[0-9]{5}$" $number) -}}
  {{- errorf "Use a five-digit article number, e.g. 00015.ja.md" -}}
{{- end -}}
---
title: '{{ if in .File.LogicalName ".en." }}Working title{{ else }}仮題{{ end }}'
date: {{ .Date }}
slug: '{{ $section }}-{{ $number }}'
draft: true
categories: ['{{ $section }}']
image: ''
---
