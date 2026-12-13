---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The TripPay OpenAPI specs (`generateSDKsFromOpenAPISpecs.sh` and `openapitools.json`).
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Python 3.8+, generated with OpenAPI Generator; published to PyPI.

**Verify with:**
- The repo's CI script (`ci.sh`) and the package tests

**Constraints for this repository:**
- Generated code: fix the spec or the generator configuration, then regenerate; do not hand-edit generated modules.
- Keep Python 3.8 compatibility.
- Do not run `cd.sh`, `pypi-release.sh` or `github-release.sh`.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
