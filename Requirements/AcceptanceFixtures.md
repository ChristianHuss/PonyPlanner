# PonyPlanner Acceptance Fixtures

- **Status:** Approved with lean execution model by user/TSVS on 2027-01-01
- **Date:** 2027-01-01
- **Expected usage:** 20–30 registered users on one IONOS VPS
- **Purpose:** Stable, synthetic acceptance data and expected outcomes for Stage 0 and subsequent implementation stages
- **Sources:** [SystemRequirements.md](SystemRequirements.md), [StakeholderRequirements.md](StakeholderRequirements.md), and [Stage0Baseline.md](../Architecture/Stage0Baseline.md)

## 1. Conventions

- All identities, ponies, dates, and email addresses are synthetic. Email addresses use the reserved `.invalid` domain; no real personal data is used.
- Age is evaluated on the test execution date in `Europe/Berlin`. “One day under 18” means the 18th birthday is tomorrow; “exactly 18” means the 18th birthday is today.
- Every denied request shall leave persistent state unchanged and shall produce an audit event where required.
- Plan dates use local club dates; timestamps are stored in UTC; week and boundary calculations use `Europe/Berlin`.
- Fixture IDs are stable and shall be reused in automated tests and acceptance evidence.

### Lean execution model

| Evidence | Lean execution |
| --- | --- |
| Automated CI | Automate critical domain and security rules, especially roles, age and parent boundaries, plan derivation, availability, substitution concurrency, authorization, and deletion cleanup. |
| Release smoke tests | Cover login, week plan, substitute sign-up/cancellation, Sunday plan, user/pony administration, F-CONTENT-03 print reporting, and one representative deletion flow. |
| Operational checks | Execute F-DEL-11 and F-OPS-01 before go-live and after significant infrastructure changes. Use a lightweight VPS smoke test for F-OPS-02 with 20–30 expected users. |
| Accessibility | Check semantic HTML, labels, keyboard operation, contrast, zoom/reflow, and one basic screen-reader pass on a current desktop and mobile browser. No formal WCAG certification or native device lab is planned; legal obligations still require review before production. |
| Fixture use | All 64 fixture IDs remain available for traceability. Select fixtures risk-based for each release rather than manually executing every fixture every time. |

## 2. Synthetic identities

| ID | Identity | Attributes and purpose |
| --- | --- | --- |
| U-ADMIN | Adult administrator | Full user, pony, and plan administration |
| U-REGISTERED | Adult registered user | No additional role; read and explicitly permitted planning access |
| U-RIDER-A | Adult approved rider | Riding and planning permissions; no oversight property required |
| U-RIDER-Y | Youth approved rider | Under 18 and linked to at least one parent |
| U-CARE | Adult care partner | Rider-equivalent planning permissions; formally not permitted to sit on a pony |
| U-TRAINER | Adult trainer | Training sign-up, cancellation, and reporting |
| U-OVERSIGHT | Adult rider with oversight property | Eligible for youth-rider supervision sign-up |
| U-PARENT-1 | Adult parent | Verified email and DSGVO consent; linked children vary by fixture |
| U-PARENT-2 | Adult parent | Second parent for remaining-parent and notification cases |
| U-PARENT-3 | Adult parent | Third parent for the four-parent boundary |
| U-PARENT-4 | Adult parent | Fourth parent for the four-parent boundary |
| U-PARENT-5 | Adult parent | Fifth prospective parent for the rejection boundary |
| U-HORSE | Adult horse expert | Current instructions, service plans, and checklists |
| U-18 | User exactly 18 on the test date | Adult and deletion-retention boundary |
| U-17 | User one day under 18 on the test date | Youth and deletion/casher boundary |

## 3. Role and permission fixtures

| ID | Scenario | Expected result | Source |
| --- | --- | --- | --- |
| F-ROLE-01 | U-REGISTERED attempts to create a user. | Deny server-side; no user is created. | SR-1.1, UC 1.1 |
| F-ROLE-02 | U-ADMIN creates two users with the same username. | The first succeeds; the duplicate is rejected. | SR-1.1 |
| F-ROLE-03 | An unapproved user receives a riding assignment. | Reject the assignment until rider approval is present. | SR-G-04 |
| F-ROLE-04 | U-CARE performs the rider planning, service, substitute, and Sunday use cases. | Permit the same administrative planning actions as a rider while preserving the formal prohibition on sitting on a pony. | SR-G-05, SR-C-01, SR-C-02 |
| F-ROLE-05 | Assign oversight as a standalone property and in combination with parent, trainer, rider, and care partner. | Reject standalone oversight; accept each permitted combination; reject oversight with admin alone. | SR-G-07, SR-1.3 |
| F-ROLE-06 | U-OVERSIGHT and U-RIDER-A attempt oversight sign-up; U-RIDER-A receives a normal riding assignment. | Only U-OVERSIGHT may sign up for supervision; U-RIDER-A needs no oversight property for normal riding. | SR-G-07, SR-5.1 |
| F-ROLE-07 | U-TRAINER announces and cancels training and generates a monthly report; U-REGISTERED attempts the same actions. | Permit the trainer workflows; deny the registered user without side effects. | SR-4.1, SR-4.2, SR-4.3 |
| F-ROLE-08 | U-HORSE edits current content; U-REGISTERED attempts to edit and then read it. | Permit horse-expert editing; deny registered-user editing; permit registered-user reading. | SR-7.1, SR-7.2, SR-7.3, SR-2.2, SR-2.3 |
| F-ROLE-09 | U-PARENT-1 signs up a linked and an unlinked child as substitute. | Permit the linked child; deny the unlinked child. Cancellation follows the same link check. | SR-6.3, SR-6.4 |
| F-ROLE-10 | U-REGISTERED requests unrelated personal data, plan name entries, and public access without authentication. | Hide unrelated personal data; allow registered-user plan name entries; deny unauthenticated application data. Linked parents and admins retain their permitted access. | SR-G-11, SR-G-12 |
| F-ROLE-11 | U-REGISTERED views and edits a valid holiday plan. | Allow both actions under the explicit holiday-plan rule and audit the edit. | SR-2.5 |

## 4. Age and parent-link fixtures

| ID | Scenario | Expected result | Source |
| --- | --- | --- | --- |
| F-AGE-01 | Evaluate U-17 for youth rules and account deletion. | Treat U-17 as under 18. | SR-G-06, SR-1.2 |
| F-AGE-02 | Evaluate U-18 for youth rules and account deletion. | Treat U-18 as 18 or older; retain the child data where required. | SR-1.2, SR-6.6 |
| F-AGE-03 | U-17 attempts to become Sunday casher. | Reject because the casher must be at least 18. | SR-6.1 |
| F-AGE-04 | U-18 attempts to become Sunday casher. | Permit if the position is otherwise available. | SR-6.1 |
| F-PARENT-01 | Create or modify a youth with zero linked parents. | Reject atomically. | SR-G-06, SR-1.1, SR-1.3 |
| F-PARENT-02 | Link one parent to a youth. | Accept. | SR-G-06 |
| F-PARENT-03 | Link U-PARENT-1 through U-PARENT-4 to one youth. | Accept exactly four parents. | SR-G-06 |
| F-PARENT-04 | Add U-PARENT-5 as a fifth parent. | Reject the complete modification; retain the original four links. | SR-G-06 |
| F-PARENT-05 | Remove or unlink the last remaining parent from a youth. | Reject unless the applicable deletion workflow lawfully handles the account and child together. | SR-G-06, SR-1.2, SR-6.6 |
| F-PARENT-06 | Onboard a parent without a valid verified email or without DSGVO consent. | Require both verification and consent before completing parent onboarding. | SR-6.5 |

## 5. Pony, availability, and plan fixtures

| ID | Scenario | Expected result | Source |
| --- | --- | --- | --- |
| F-PONY-01 | Create two ponies with the same name. | Reject the duplicate name. | SR-1.4 |
| F-PONY-02 | Configure active weekdays and two-group permission independently for each day. | Persist each day's settings independently. | SR-1.6 |
| F-PONY-03 | Assign a pony on a day when it is not in service. | Reject the assignment. | SR-1.7 |
| F-PONY-04 | Assign a second group without permission and then with per-day permission. | Reject the first case; accept separate assignments in the second case. | SR-1.6, SR-1.7 |
| F-PONY-05 | Delete a pony with linked assignments and pony-specific instructions; cancel once and confirm once. | List all linked data and require confirmation; cancellation changes nothing; confirmation follows the approved deletion flow. | SR-1.5 |
| F-PLAN-01 | Define the default timetable. | Cover Monday to Sunday with pony, service, lesson, and oversight line items. | SR-1.7, SR-1.7.1, SR-1.7.2, SR-1.7.3, UC 1.7 |
| F-PLAN-02 | Inspect Frühdienst, Mittagsdienst, and Spätdienst. | Provide all three service line items without fixed start or end times. | SR-1.7.1, SR-3.4 |
| F-PLAN-03 | Define a morning lesson and valid afternoon lessons with one or two groups and up to two times. | Reject the morning lesson; accept valid afternoon lessons only when every time has start, end, and trainer. | SR-1.7.2, SR-4.1 |
| F-PLAN-04 | Schedule training on an unavailable pony day or beyond the permitted group setting. | Reject the training plan. | SR-4.1.1 |
| F-PLAN-05 | Sign up a second free-riding supervision time on one day or sign up without the oversight property. | Reject both cases; allow one valid supervision time with start and end for an authorized user. | SR-1.7.3, SR-5.1 |
| F-PLAN-06 | Cancel an existing oversight sign-up. | Remove the sign-up and return the slot to vacant. | SR-5.2, SR-G-08 |
| F-PLAN-07 | Derive an individual week from the default and add a current-week override. | Show the default-derived plan and clearly mark the individual override. | SR-G-09, SR-2.1, SR-2.1.1 |
| F-PLAN-08 | Initiate a valid holiday plan. | Derive it from the default, remove all default assignments, initialize every slot as vacant, and override the normal plan for the full validity period. | SR-1.8, SR-G-09 |
| F-PLAN-09 | Read plans immediately before, at the start, during, at the end, and immediately after a holiday period. | Apply the holiday plan only within its inclusive configured validity and use Europe/Berlin boundaries. | SR-1.8, SR-G-09 |
| F-PLAN-10 | Inspect old week/holiday plans and old instructions/service plans/checklists. | Retain week/holiday history except deletion cleanup; expose no historical instruction, service-plan, or checklist data. | SR-G-13, SR-G-14 |

## 6. Substitution, Sunday, and content fixtures

| ID | Scenario | Expected result | Source |
| --- | --- | --- | --- |
| F-SUB-01 | The assigned rider marks an own assignment as vacant. | Set vacant without a separate approval state and show the request to registered users. | SR-3.1, SR-G-08 |
| F-SUB-02 | A permitted parent or admin marks an assigned slot as vacant. | Apply the same vacant transition without a separate approval state. | SR-3.1.1, SR-G-08 |
| F-SUB-03 | A rider or care partner signs up for a vacant slot. | Set substituted without approval; enforce riding-slot eligibility and the care-partner formal restriction. | SR-3.2, SR-3.2.1, SR-C-01, SR-C-02 |
| F-SUB-04 | Admin or a linked parent signs up and later cancels a child's substitute assignment. | Transition vacant → substituted → vacant with role and parent-link checks. | SR-1.9, SR-1.10, SR-6.3, SR-6.4 |
| F-SUB-05 | Perform every supported substitute sign-up and cancellation actor flow. | Notify the originally assigned rider after every successful action. | SR-G-08.1 |
| F-SUB-06 | Two users concurrently sign up for one vacant slot. | Commit at most one active substitute assignment; return a current-plan conflict for the loser. | SR-G-08, SR-3.2 |
| F-SUB-07 | Retry a sign-up or cancellation with the same idempotency key. | Return the original result without duplicate assignments or notification events. | SR-G-08, SR-G-08.1 |
| F-SUB-08 | A rider and a care partner sign up for each service. | Permit all three services without introducing fixed times. | SR-3.4, SR-C-01 |
| F-SUN-01 | Open the Sunday plan. | Show the rolling next three months grouped by month with Date, Rider 1, Rider 2, Casher, and Remarks. | SR-2.4, UC 2.4 |
| F-SUN-02 | Attempt to assign two names to one Sunday position and inspect an empty position. | Reject double assignment and mark the empty position vacant. | SR-2.4, SR-3.5 |
| F-SUN-03 | A rider and a care partner sign up as Rider 1 or Rider 2. | Permit one available position per user and date under the role rules. | SR-3.5, SR-C-01 |
| F-SUN-04 | An adult parent signs up and cancels a casher position. | Permit both actions with adult verification and restore the position to vacant after cancellation. | SR-6.1, SR-6.2, SR-G-08 |
| F-CONTENT-01 | Read general and pony-specific instructions. | Include all ponies and other animals such as cats and chickens in general information and provide pony-specific instructions for every pony. | SR-2.3, SR-7.2, SR-7.3 |
| F-CONTENT-02 | Inspect and attempt to fill service checklists. | Show current informational checklists only; do not accept user entries and store no history. | SR-2.2, SR-7.1, SR-G-13 |
| F-CONTENT-03 | Open a trainer's monthly print-optimized browser view; attempt access as another user. | Show the correct monthly overview and authorize every view; deny the other user. Browser printing is used instead of PDF generation or file storage. | SR-4.2 |

## 7. Deletion and operational fixtures

| ID | Scenario | Expected result | Source |
| --- | --- | --- | --- |
| F-DEL-01 | Admin deletes a parent whose child still has another parent. | Perform the remaining-parent check and do not delete the child solely because this parent is deleted; send required notifications. | SR-1.2, SR-6.10, UC 1.2 |
| F-DEL-02 | Admin deletes the last parent of a child under 18 without and then with confirmation. | Warn and require confirmation; without confirmation change nothing; with confirmation follow the approved child-account deletion flow. | SR-1.2, UC 1.2 |
| F-DEL-03 | Repeat F-DEL-02 with a child exactly 18 or older. | Retain the child account and data. | SR-1.2 |
| F-DEL-04 | A parent requests own-account deletion. | Start the parent-initiated workflow and send exactly: „Ihr Account wird gelöscht. Bitte haben Sie dafür Verständnis, dass die Bearbeitung bis zu sieben Tage dauern kann.“ | SR-6.6, SR-6.7, SR-G-15 |
| F-DEL-05 | An admin objects within seven days. | Do not delete the account and send exactly: „Die Löschung wurde nicht vorgenommen.“ | SR-6.8 |
| F-DEL-06 | No admin objects within seven days. | Delete the account automatically after the objection period. | SR-6.9 |
| F-DEL-07 | Delete a parent or child account with other linked parents. | Notify every required other parent by email. | SR-6.10 |
| F-DEL-08 | Complete an account deletion. | Send the deleted-data notification to the affected user. | SR-G-16 |
| F-DEL-09 | Delete child, parent, and other user accounts with current and historical assignments. | Remove every entry assigned to the deleted account from all current and historical plans. | SR-G-14 |
| F-DEL-10 | Compare admin-initiated and parent-initiated deletion requests. | Keep the confirmation flow and seven-day objection workflow separate. | SR-G-15 |
| F-DEL-11 | Restore a backup containing data deleted after that backup was written. | Reapply completed deletions before productive use; do not retain expired backups beyond 30 days. | Stage 0 D-04 |
| F-OPS-01 | Execute a documented backup restore. | Meet RPO 24 hours and RTO one business day. | Stage 0 D-03 |
| F-OPS-02 | Execute a lightweight plan-read performance smoke test with 20–30 expected registered users on the VPS. | Keep the 95th-percentile response below two seconds; no large load-test environment is required. | Stage 0 D-03 |

## 8. Approval and remaining input

- [x] User/TSVS approved this fixture catalog and lean execution model on 2027-01-01.
- [x] User/TSVS documented expected club usage as 20–30 registered users on 2027-01-01; QA Lead uses a lightweight VPS smoke test for F-OPS-02.
- [x] User/TSVS approved the lean technical baseline T-01 to T-04 in [Stage0Baseline.md](../Architecture/Stage0Baseline.md) on 2027-01-01.
- [x] User/TSVS approved print-optimized browser reporting instead of PDF generation and file storage on 2027-01-01.
