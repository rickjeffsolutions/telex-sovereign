# CHANGELOG

All notable changes to TelexCore Sovereign are documented here. Dates are approximate — I don't always tag immediately.

---

## [2.4.1] — 2026-05-28

- Hotfix for nostro reconciliation loop that was hanging indefinitely on malformed MT202 COV messages with truncated field 58A (#1337). This was embarrassingly bad, sorry.
- Tightened FATF grey-list diff logic so incremental updates don't require a full re-index of the correspondent relationship graph
- Minor fixes

---

## [2.4.0] — 2026-04-09

- Reworked the telex-to-SWIFT field mapper to handle the BIC ambiguity cases that kept breaking on a handful of Central Asian correspondent banks (#892). The old regex approach was never going to hold up
- Added configurable exposure thresholds per correspondent relationship tier — compliance teams can now set hard limits without editing the config file directly
- Surfacing nostro/vostro chain breaks now includes a confidence score, which should cut down on the false positives that were driving everyone crazy on the Dakar deployment
- Performance improvements

---

## [2.3.2] — 2026-01-17

- Fixed a subtle off-by-one in the MT103 sequence parser that caused reconciliation mismatches when message batches crossed midnight UTC (#441). Only showed up under real transaction volumes, which is why it took so long to catch
- Correspondent limit breach alerts now correctly aggregate across sub-accounts instead of evaluating each account in isolation — this was producing badly misleading exposure numbers
- Patched the legacy telex stripping logic for non-ASCII header bytes that some older nodes in the CFA franc zone are still sending through

---

## [2.3.0] — 2025-09-03

- Initial support for ingesting raw telex streams alongside SWIFT MT — the two pipelines run independently for now and I'll unify them properly in 2.5.x when I have time
- FATF grey-list exposure mapping is now live with automated refresh on published update cycles; previous versions required a manual reload which nobody was actually doing
- Broke out the reconciliation chain visualizer into its own panel so compliance officers don't have to dig through the raw audit log to find broken links
- Misc internal refactoring and dependency updates