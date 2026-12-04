## ADDED Requirements

### Requirement: Setup lead time
A vision rider MUST take effect on the first day of a month at least 30 calendar
days after its configuration is approved, unless the product owner and
underwriting approve an exception.

#### Scenario: Short-notice start needs approval
- **GIVEN** a configuration approved on 2025-06-10
- **WHEN** the group asks to start on 2025-07-01
- **THEN** the setup is held until the product owner and underwriting approve the exception

### Requirement: Configuration review and approval
A vision rider configuration MUST be reviewed and approved by a second configuration analyst who did not author the original configuration.

#### Scenario: Configuration passes peer review
- **GIVEN** a configuration analyst has built a vision rider configuration
- **WHEN** a second configuration analyst reviews it
- **THEN** the second analyst approves or rejects the configuration

#### Scenario: Original analyst cannot approve their own work
- **GIVEN** a configuration analyst has built a vision rider configuration
- **WHEN** the same analyst attempts to approve their own configuration
- **THEN** the system rejects the approval and requires a second analyst


### Requirement: Dependent coverage eligibility
Dependents MUST be covered under a vision rider when the employer group extends dependent coverage on its medical plan, using the same age limit as that medical plan.

#### Scenario: Dependents eligible under medical plan
- **GIVEN** a group's medical plan covers dependents up to age 26
- **WHEN** the vision rider configuration is set up for that group
- **THEN** dependents are eligible for the vision rider up to age 26

#### Scenario: Medical plan excludes dependents
- **GIVEN** a group's medical plan does not cover dependents
- **WHEN** the vision rider configuration is set up for that group
- **THEN** dependents are not eligible for the vision rider


### Requirement: Waiting period carve-out
An employee on a waiting period for medical coverage SHALL become eligible for the vision rider on the same date their medical coverage starts.

#### Scenario: Rider eligibility aligns with medical start
- **GIVEN** an employee is in a 90-day waiting period for the group's medical plan
- **WHEN** the waiting period ends and medical coverage begins
- **THEN** the employee becomes eligible for the vision rider on that same date

#### Scenario: Rider starts before medical coverage begins
- **GIVEN** a vision rider becomes active on 2025-07-01
- **WHEN** an employee is not yet eligible for the group's medical plan on 2025-07-01
- **THEN** the employee does not receive the vision rider until their medical coverage starts


### Requirement: Pre-go-live acceptance criteria
Before a vision rider goes live, Fabrikam Vision Services MUST accept a synthetic test eligibility file, and all eight standard test claims MUST pay according to the benefit grid.

#### Scenario: Fabrikam accepts test file and claims pay correctly
- **GIVEN** a vision rider configuration is complete and tested
- **WHEN** a synthetic test eligibility file is sent to Fabrikam Vision Services
- **THEN** Fabrikam accepts the file and all eight standard test claims pay as defined in the benefit grid

#### Scenario: Fabrikam rejects the eligibility file format
- **GIVEN** a vision rider configuration is complete
- **WHEN** a synthetic test eligibility file is sent to Fabrikam Vision Services
- **THEN** Fabrikam rejects the file and the go-live is blocked until the file format is corrected and resubmitted


### Requirement: Cancelled request termination
When a group's coverage ends before go-live, the vision rider request MUST be cancelled and Fabrikam Vision Services MUST be notified to drop the group.

#### Scenario: Medical coverage ends before go-live
- **GIVEN** a vision rider is scheduled to go live on 2025-08-01
- **WHEN** the employer group cancels its medical plan on 2025-07-15
- **THEN** the vision rider request is cancelled and Fabrikam Vision Services is instructed to drop the group

#### Scenario: Cancellation after go-live
- **GIVEN** a vision rider has been active for a group since 2025-07-01
- **WHEN** the employer group cancels its medical plan on 2025-09-01
- **THEN** the vision rider terminates on the same date and Fabrikam Vision Services is instructed to drop the group


### Requirement: Non-prorated allowances and frequency limits
When a vision rider starts mid-year, allowances and frequency limits SHALL NOT be prorated; they start fresh on the rider's effective date.

#### Scenario: Mid-year start with annual allowances
- **GIVEN** a group starts its vision rider on 2025-10-01 (mid-year)
- **WHEN** an eligible member submits a claim on 2025-10-15
- **THEN** the full annual allowance applies, not a prorated allowance from October 1 to December 31

#### Scenario: Frequency limit resets at rider start
- **GIVEN** a rider effective date is 2025-10-01
- **WHEN** a member has used their exam frequency limit on the medical plan earlier in 2025
- **THEN** the vision rider frequency limits reset, and the member can use a full year of benefits starting 2025-10-01


### Requirement: Eligibility file format for Fabrikam Vision Services
The weekly eligibility file sent to Fabrikam Vision Services MUST conform to Fabrikam's published file specification, including all required data fields (member ID, effective date, dependent indicator, and coverage termination date when applicable) in the format and encoding Fabrikam specifies.

#### Scenario: Eligibility file meets Fabrikam format requirements
- **GIVEN** Fabrikam Vision Services publishes a file format specification
- **WHEN** an eligibility analyst prepares the weekly eligibility file for vision rider members
- **THEN** the file includes all required fields and conforms to Fabrikam's format specification

#### Scenario: Eligibility file is rejected due to format mismatch
- **GIVEN** Fabrikam Vision Services receives an eligibility file that does not conform to their published specification
- **WHEN** Fabrikam attempts to process the file
- **THEN** Fabrikam rejects the file and notifies the team of the format error