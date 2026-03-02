# Security and Trust Model

This page is the operator-facing guide to what Ethernity verification means in practice.

## Three Guarantees to Separate

When you recover data, treat these as distinct:

1. Integrity: was data changed or corrupted?
2. Consistency: do all artifacts belong to the same backup set?
3. Identity: is this from the signer/source you expected?

Ethernity is strong on integrity and consistency. Identity assurance depends on your trust and custody
controls.

## What "Verified" Means

"Verified" means cryptographic and structural checks passed for the input set you provided.

It does not automatically mean your external trust policy is satisfied.

## Practical Trust Modes

### Self-contained trust (default)

- Verification is rooted in the artifact set itself.
- Strong against corruption and mixed-set errors.
- Suitable for many operator environments with controlled custody.

### Externally anchored trust (high assurance)

- Verification is paired with an out-of-band trust anchor.
- Stronger against full artifact-set substitution.
- Requires stricter policy and operational discipline.

## Operator Baseline Controls

- Run periodic recovery drills.
- Keep independent backup paths.
- Keep artifact classes in separate custody paths.
- Treat rescue/bypass paths as incident-only controls.

If you are unsure where to start, use self-contained trust with disciplined custody and drills, then add
external trust anchors when policy requires stronger identity guarantees.

## Related

- [[Recovery Incident Runbook]]
- [[Threat Model]]
- [[Recovery Workflow]]
- [[Glossary and Trust Terms]]
- [[Troubleshooting]]
