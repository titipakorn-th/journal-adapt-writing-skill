# Whole-manuscript verification

Reread the assembled revision against the original and audit. For multi-file LaTeX, follow the original inclusion order with revised fragments substituted in context. For partial revisions, inspect boundaries and related unchanged passages without editing outside scope. Identify inaccessible sections, tables, figures and sources explicitly.

Write OUT/verification_report.md in both modes. Include mode, files, scope, limitations and the following results.

## Mechanical checks

List each command run, inputs, result and differences. Include section preservation checks and repeat on the assembled file when available. Verify untouched spans byte-for-byte against the working source, including preamble and unrevised sections. For converted inputs state the comparison baseline. For multi-file projects check fragment mappings and unchanged surrounding text. Record manual substitutes separately. Mark skipped checks with reasons. A matching token inventory cannot establish meaning, attribution or order.

## Editorial checks

| Check | Status | Locations or claim IDs | Evidence and action |
|---|---|---|---|

Use verified, issue, unverified or not applicable for each check. Cite passages or table cells for judgments.

- Match title, abstract, introduction promises, research questions and conclusions to results or proofs. Check that the discussion retains limits and competing interpretations.
- Compare original and revised claims in both directions using the ledger. Check quantities against accessible tables and figures, including groups, units, signs, baselines and uncertainty. Check citation attachment and cross-reference targets.
- Check first definitions, acronyms, names, notation, paragraph transitions and chapter links across boundaries.
- Compare the revision with reviewed journal or program rules. Explain conflicts and justified deviations. With generic rules only, mark journal fit unverified.
- Include length results when requested.

## Disposition

Fix edit-induced problems within scope, rerun affected section checks, update logs, reassemble and repeat global checks. If a safe repair is unclear, restore the original passage. Keep pre-existing issues separate from editing errors. List unresolved author questions with locations, evidence and possible corrections. Report any explicitly authorized exceptions. Never claim a clean pass for failed or unavailable checks.

Before delivery, reopen the saved report and summary. Verify that paths, command names, counts and findings survived formatting and match the actual checks. When writing Markdown through a shell, use a quoted heredoc to keep backticks and manuscript text literal.
