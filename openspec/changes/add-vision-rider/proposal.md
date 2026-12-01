## Why
<!-- What went wrong with the 2025 epic, and what this change prevents next time. -->

The 2025 vision rider epic left critical decisions unmade before work began: who approves requests and configuration changes, what systems must integrate, when eligibility data must flow relative to effective dates, and what contingencies apply if Fabrikam cannot ingest the weekly file. The phrase "work like our dental rider" masked unstated assumptions. Testing criteria, success metrics, and rollback procedures were either missing or vague. This ambiguity created rework when configuration analysts, eligibility analysts, claims system owners, and Fabrikam discovered gaps mid-implementation. The seven-week deadline and July 1 effective date left no slack.

## What Changes
<!-- One short bullet per rule this change adds. -->

- Identify all decision-makers (who approves requests, configuration, go-live) and their authorities before the product owner schedules work.
- Map every system that touches the rider (claims, eligibility, billing, member portal, vendor systems) and name the owner accountable for each integration.
- Define the sequencing dependency: when must configuration complete, when must testing finish, and how much buffer precedes the effective date deadline.
- Replace vague success criteria ("UAT signed off") with measurable outcomes: test coverage, defect thresholds, claim payment rates, and eligibility file acceptance rate.
- Document the contingency for each integration failure: what happens if Fabrikam rejects the file, if a system cannot go-live on time, or if testing finds critical defects after the cutoff date.
- Validate that the vision rider can "work like our dental rider" by auditing the dental setup and confirming the vision benefit structure, vendor contract, and system integrations match it.