# Questions about the vision rider epic

Read `retro/original-epic.md`, then write the questions you would ask the product owner before anyone builds. Write
one question per numbered line, ending with a question mark. Write at least four of your own before you ask
Copilot for more.

1. Who reviews the configuration, and who can approve it?
2. Who decides whether Fabrikam Vision Services is the only administrator, or could another vendor be used if an account manager requests it?
3. Who approves the vision rider request form before account managers can use it, and what's the approval threshold?
4. If a group's effective date is before Fabrikam's weekly eligibility file deadline, do we delay go-live or send a manual file?
5. What's the window between when configuration is marked "complete" and when it must be tested, before the July 1 go-live date?
6. When does the account manager's "go-live notification" go out—on the effective date, before it, or after the first claim is paid?
7. What systems (claims, eligibility, billing, member portal) need to know about the rider, and who owns the integration work for each?
8. Do Fabrikam Vision Services receive anything besides the weekly eligibility file (e.g., plan changes, member terminations, claims disputes)?
9. Beyond UAT sign-off and the first groups going live, what metrics or outcomes must we see to call the rider a success?
10. Does a "defect is logged and fixed before go-live" mean all defects found in testing, or only critical defects affecting payment?
11. If Fabrikam Vision Services rejects the eligibility file format or cannot ingest it weekly, what's the rollback plan for groups already go-live?