---
id: research-direction/<slug>
type: research-direction
slug: <slug>
schema_version: 4.0               # the schema's current version; the schema refuses any other
title: "<Direction name>"
search_query: '"<words+of+a+phrase>"+<word>'
order: 1
status: active
origin:
  source: OpenAlex keyword
  keyword_ids: [<openalex-keyword-id>]
  keyword_names: ["<keyword as OpenAlex displays it>"]
  first_seen: <YYYY-MM-DD>
provenance:                       # only when a model wrote the text; omit for text a person wrote
  generated_by: { job: research-curation, run_id: <int> }
  review: { score: <0-10> }
  quotes:
    why_it_matters: ["<span of a source abstract for the first sentence>", "<span for the second>"]
tags: [research-direction]
updated: <YYYY-MM-DD>
sources: []
---

## Why It Matters

<One or two sentences on why the direction is worth following.>
