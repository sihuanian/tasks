# Object discovery evidence

Environment: http://127.0.0.1:8080/ierp
Read time (UTC): 2026-12-24T05:29:25.299236+00:00
Selected entry: chen

Candidate matches are evidence, not a selected reference or permission to create/modify.

| Command | Selector | Result | Evidence |
| --- | --- | --- | --- |
| getDevInfo |  | read | [response](001-getDevInfo.json) |
| queryFormsByApp | kdtest_build | read | [response](002-queryFormsByApp.json) |
| listUnits | kdtest_build | unavailable; not absence | [response](003-listUnits.json) |
| queryForms | 采购验收 | read | [response](004-queryForms.json) |
| searchBasedata | 采购验收 | read | [response](005-searchBasedata.json) |
