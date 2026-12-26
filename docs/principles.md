# Verify Before Claim

The rule: a success signal is not evidence. After every step that changes something, verify fresh evidence of the end state before claiming the step worked — and before building the next step on it.

## The checks

1. **Existence.** The file, record or object is actually there, at the path claimed, after the step.
2. **Size and hash.** Size matches expectation; hash computed after the final save, in a separate command from the edit, and computed twice seconds apart with matching results. A hash from before the last edit verifies a version that no longer exists.
3. **Value, not just presence.** The cell holds the value, the field holds the text, the setting holds the choice. An empty container with the right name is a silent failure wearing a success costume.
4. **Structure after rebuilds.** After any re-save, rebuild or merge: last line, section structure, and anchors by identity — not just totals. Totals can match while the insides moved.
5. **Counts counted, not recalled.** Numbers, codes and citations are counted mechanically on the final artifact. Counting rules are stated: occurrences versus unique, case and diacritics handled explicitly, because a careless count manufactures absence.
6. **End state, not acceptance.** Queued, accepted and running are not done. Confirm the outcome the user cares about: delivered, published, charged, booked — in the system that owns that state.
7. **Read back what you wrote.** After writing through any tool or API, read the object back through an independent path and compare. The write response describes intent; the read-back describes reality.

## Claiming

- Claim only the part actually verified, and name the part not yet checked. "Uploaded and verified by re-download" is a claim; "uploaded" alone is a hope with a timestamp.
- A failed verification is reported as a failed step with the next action, not smoothed into partial success.
- When verification is impossible — no read path, no independent check — say so before proceeding, and let the user decide whether the unverified step is acceptable.
- Verification cost is spent where a silent failure would be expensive or invisible. Cheap, loud, reversible steps need less ceremony; the rule scales, it does not disappear.
