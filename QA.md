# Verification record

Verified locally on 17 October 2026 using Node.js 26.7.0, Python 3.12 and the connected Brave browser.

## Automated behavior checks

Command: `node test/models.test.mjs`

Result: **16 tests passed, 0 failed**. See `test/models.test.mjs` for the complete assertions. The suite checks contact/request identity, replay behavior, conflicts, source boundaries, validation, state isolation, disabled rules, explicit notification attempts and per-reference evidence.

The initial command `node --test test/models.test.mjs` could not start its child process in the restricted local environment (`spawn EPERM`). Running the same `node:test` suite directly in the current process succeeded. `npm test` uses the successful command. This was an environment launch restriction, not a failed assertion.

Command: `node examples/walkthrough.mjs`

Observed: one contact, two enquiries, one replay; the disabled rule and enable-only stages both have zero attempts; retry creates one simulated message ID; mailbox evidence appears only after explicit inspection. This console walkthrough executed successfully.

## Browser verification

Served this folder on loopback port 8767 and exercised the actual controls:

| Scenario | Observed result |
|---|---|
| Process first request, second request, then retry | 1 contact, 2 enquiries, 1 replay |
| Change content under the second reference | Explicit conflict; original rows unchanged |
| Submit form with rule disabled | Stored record, no send attempt, mailbox unchecked |
| Enable rule without retry | No attempt or delivery evidence added |
| Retry notification | `SIM-MSG-001`, simulated provider acceptance, mailbox unchecked |
| Inspect mailbox | Simulated Enquiries folder shown |
| Retry again | Existing simulated message retained; no second attempt |
| Submit a different reference with rule disabled | No inherited send, provider or mailbox evidence |
| Reset lab | No active record; initial empty state restored |

Desktop rendering was visually inspected in the original pass. Screenshots and UI readbacks stay outside this public package. A full-page screenshot attempt timed out; a normal viewport capture succeeded.

### Cloud responsive check, 10 December 2026

Ran the same 16 model tests and console walkthrough on Node.js 24.22.3. Served a Git archive of the lab on loopback, then exercised both workflows with Chromium keyboard controls at 320, 390, 760, 761, 768, 820, 900, 901 and 1280 CSS pixels. The browser checks observed only local GET requests for the lab files.

Before the layout fix, the CRM sample expanded the viewport at 320 pixels. A valid reference of 64 uppercase `W` characters extended both lab pages past the screen edge. To reproduce the corrected case in either lab, submit that reference and check that the full saved reference wraps while the table, form controls and evidence panel fit the viewport. The sample and long-reference results fit at all nine widths.

The checks covered CRM replay and conflict without changing existing rows, the disabled and enable-only notification states, explicit simulated acceptance with the mailbox still unchecked, separate mailbox inspection, repeated retry preserving its message ID, a clean second reference, reset, and reload. Eight automated axe scans across four widths found no violations in the exercised states. Assistive technology, other browsers and real integrations remain outside this check.

### Enlarged text, 12 December 2026

At 320 CSS pixels, doubling the form lab heading from 30 to 60 pixels widened the page to 338 pixels in Chromium and Firefox. Allowing the heading to wrap kept the page at 320 pixels.

To check reflow, submit a 64-character reference in each lab at the nine widths above. Check the default size, a 200% root font size, then a separate pass doubling each element’s original computed font size. The last pass includes headings sized in pixels. All 108 combinations fit the viewport in Chromium and Firefox.

## Verification scope

The tests and browser checks establish behavior of the supplied local simulation. They do not validate production reliability, delivery, concurrency, accessibility conformance, security or business outcomes. See `docs/limitations.md` before adapting the code.
