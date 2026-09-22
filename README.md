# Bifurcate Systems organization governance

This repository owns the public organization profile, baseline security
contact, and reviewed organization ruleset declarations. Repository-specific
code and Helm packages live in `bifurcate`.

The live enterprise organization has the following active rulesets, seeded from
the RE8CH landing-zone declarations on 2026-09-22:

- `Protected default branch` (ID `23829911`): signed commits, PRs, code-owner
  review, no deletion or force push for product repositories.
- `NO DELETE` (ID `23829922`): prevent repository deletion.

Ruleset changes must be reviewed here and then applied by an organization
owner. The governance repository itself is currently excluded from the
protected-default rule; that bootstrap exception must be removed when a second
organization reviewer is enrolled, to avoid a one-owner self-review deadlock.
