# Bifurcate Systems organization governance

This repository owns the public organization profile, baseline security
contact, and reviewed organization ruleset declarations. Repository-specific
code and Helm packages live in `bifurcate`.

The live enterprise organization was seeded with these active rulesets from
the RE8CH landing-zone declarations on 2026-09-22:

- `Protected default branch` (ID `23829911`): signed commits, PRs, no deletion
  or force push for product repositories. The declaration in `rulesets/` is the
  target state after the policy reviewer rollout: zero human approvals and an
  App-owned required `re8ch-policy-reviewer` check (integration `4973967`).
- `NO DELETE` (ID `23829922`): prevent repository deletion.

Ruleset changes must be reviewed here and then applied by an organization
owner **only after** the App installation and the `service-backend` reviewer
workflow have been verified. GitHub does not count App reviews as human
approvals; the App check is the enforceable gate. The governance repository is
excluded from this rule during the one-owner bootstrap and is not in the App's
repository selection.
