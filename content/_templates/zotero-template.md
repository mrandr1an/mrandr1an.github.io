---
title: "{{title | safe}}"
authors: {{authors}}
year: {{date | format("YYYY")}}
citekey: {{citekey}}
publication: "{{publicationTitle | safe}}"
zotero: "{{desktopURI}}"
tags: [literature-note]
status: unread
---

> [!info] Reference
> {{bibliography | safe}}

# Why
<!--- Reason to read the paper --->

# Summary
<!-- Claims, Evidence, Information --->

# Notes
<!-- Paper specific notes --->

# Thoughts

{% persist "annotations" %}
{% set newAnnots = annotations | filterby("date", "dateafter", lastImportDate) %}
{% if newAnnots.length > 0 %}

