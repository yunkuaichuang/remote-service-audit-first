---
name: remote-service-audit-first
description: Audit first for remote service diagnosis
---

# Audit first for remote service diagnosis

## Prove the field exists in this version

- Ask for a screenshot or a live panel view of the exact screen before you tell the user to click a field or fill a value.

- Read the screenshot for the field name and the control type before you name the field in an instruction.

- Say the field does not exist in this version when the screenshot shows no such field, and name the control that actually sets the value instead.

- Retract the earlier instruction in one sentence when a later screenshot contradicts it, and give only the corrected instruction.

## State the route before you judge a value

- Name the full route first, including direct access or proxied access, the transport, and the entry port.

- Judge a port, a transport setting, a certificate, and a hostname only against that named route.

- Restate the route when the route changes, because a value that is correct on one route can be wrong on another.

- List every route-dependent value that must change together before you ask the user to test, so a late disclosure does not force a second round.

## Change one variable and test it

- Change exactly one variable between tests, and name that variable before the test.

- Record the result of that single test before you propose the next change.

- Stop the guess chain after two failed changes on the same symptom and switch to a full chain trace.

- Ask for the evidence that would separate the remaining hypotheses instead of offering another single guess.

## Prove logging before you read absence as proof

- Prove that logging captures the event type before you treat an empty log as proof that traffic never arrived.

- Find one recent logged event of the same kind, such as a failed connection attempt, and cite its time and kind.

- Treat a panel error as a panel result only, and check the service itself with a separate live check before you call the service down.

- Treat an ordinary request to a protocol endpoint as an ordinary request, and do not read its error as proof about a protocol upgrade that the request never attempted.


## Alternatives for better results

- Offer a bounded next evidence step, such as one screenshot or one log window, when the current evidence cannot separate two hypotheses.

- Split a multi-value change into one route change and one test, so each result points to exactly one cause.
