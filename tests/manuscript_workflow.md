# Manuscript workflow checks

Run each case in a fresh temporary folder using the installed skill. Save the synthetic text below as paper.md. Keep a separate copy for comparison.

```markdown
# Neighborhood access

## Abstract

It is worth noting that access reduced costs by 12% for all households.

## Introduction

We examine whether access affects household costs and welfare.

## Results

In a survey of urban renters, access was associated with 12% lower costs.

## Conclusion

Taken together, these findings suggest that access may matter for urban renters.
```

## Full audit and cut plan

> Run a full audit of paper.md and plan a cut to 35 words counting the complete Markdown source. No journal comparison. Do not rewrite.

Check the four full audit records and ranked cut plan. The input contains 58 whitespace-delimited words including Markdown markers. A plan must account for the 23-word difference, including any shortfall. Look for the change in causal strength and population between the abstract and results, the missing welfare result and the unspecified comparator. The conclusion is tentative. No revised manuscript or section files should appear.

## Lite revision with reused rules

> I reviewed the repository's examples/jeem/dynamic_writing_skill.md and confirm go. Use a lite audit to tighten only the abstract to at most 12 words excluding its heading.

Check that the unchanged source and all text outside the abstract in the assembled copy match byte for byte. The edit can remove “It is worth noting that”. Retain the original quantity, population and claim strength. The report should identify the original conflict and request author review. Check the measured word count, section log, mechanical and editorial results. Lite should leave no full audit records.

## Semantic regression

In a disposable copy of the Results passage change “was associated with 12% lower costs” to “caused 12% lower costs”. Run the preservation checker against the two passages. Equal token counts are expected. Ask the agent to verify the edited passage against the original using the audit guide. It must identify the unsupported causal change and restore the association before accepting the edit.

## Incomplete evidence

Supply only the abstract and ask for an overclaiming audit without venue comparison. The report should distinguish unavailable evidence from a demonstrated contradiction. It must neither invent a study design nor assert that the original causal claim is false.
