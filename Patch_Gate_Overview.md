# PATCH-GATE


PATCH-GATE is a research framework with a working Python implementation that helps reviewers decide which checks to run on AI-generated code changes. A patch is a set of edits that shows which lines are added, removed, or changed. For example, a patch can fix a login bug and pass the existing tests while leaving a password written directly in the source code.
## Research Contribution

PATCH-GATE combines three steps so reviewers can trace what was checked, what changed, and where the evidence is incomplete.

1. **Select additional security checks.** PATCH-GATE uses the size of the change and the presence of security-sensitive code to decide when to run an additional security scan on an affected Python file.
2. **Compare findings before and after the patch.** It distinguishes newly reported warnings from warnings that were already present, including those that moved to different lines.
3. **Record gaps in verification.** It shows which checks ran, which were skipped and why, and which failed. This lets reviewers see where further checking may be needed.

## Research evaluation

The study compared adaptive checking with full static checking on 60 production Python patch subsets from two public SWE-bench Verified runs. Adaptive checking reduced the sum of per-patch median checking times by **30.5%** in the Gemini/mini cohort and **36.1%** in the Agentless/GPT-4o cohort. It retained all three newly reported diagnostics observed under full checking across the two cohorts and two distinct tasks.

## Conference acceptance

The PATCH-GATE paper was accepted at the [International Conference on Secure Quantum Intelligence & Trusted Systems (IC-SQITS 2026)](https://www.ic-sqits.net/), scheduled for December 10–11, 2026, at the University of Texas at San Antonio in San Antonio, Texas, United States. Publication in the conference proceedings is expected in February 2027.

## Software archive

PATCH-GATE version `v1.0.0` is archived on Zenodo. [DOI 10.5281/zenodo.24621477](https://doi.org/10.5281/zenodo.24621477)

[View the source code and experiment materials on GitHub](https://github.com/himanshupathak1986/patch-gate-framework).
