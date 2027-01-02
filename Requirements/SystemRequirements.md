# System Requirements for the PonyPlanner application

## General considerations

### Purpose, scope, and sources

PonyPlanner supports the day-to-day operations of the pony riding stable of the TSVS Kiel sports club. The main focus is on weekly riding lessons, rider-to-pony assignments, pony care, services, Sunday pony riding, and school-holiday plans.

This document derives system requirements from the stakeholder use cases and consolidates the confirmed system-level decisions. It is the authoritative system requirements document for PonyPlanner.

**Source notation:** `UC` refers to StakeholderRequirements.md and `SI` to SystemIntention.md. `Stakeholder roles/rules` refers to the general sections of StakeholderRequirements.md. `Consolidated decision` identifies a confirmed system-level decision that is not tied to a single use case.

### Purpose and platform

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-G-01 | Purpose and context | The system shall support the day-to-day operations of the pony riding stable of the TSVS Kiel sports club, with a focus on weekly lessons, rider-to-pony assignments, and pony care. | SI |
| SR-G-02 | Platform | The system shall be provided as a server-side NestJS monolith with a responsive, server-rendered web application/PWA for desktop and mobile browsers, using PostgreSQL. Native mobile applications are not included in the lean MVP, and all planning writes shall require an online connection. | SI, consolidated decision |

### User roles and properties

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-G-03 | Role model | The system shall provide the roles admin, rider, care partner, trainer, parent, and horse expert. Role assignments and permitted combinations shall follow UC 1.3. | UC 1.3, consolidated decision |
| SR-G-04 | Rider approval | A user shall be approved to ride a pony before receiving the rider role or a riding assignment. | UC 1.3, consolidated decision |
| SR-G-05 | Care partner role | Care partners shall have the same planning use cases as riders, including pony assignments, services, substitute sign-ups, and Sunday rider positions. Formally, care partners shall not sit on a pony; this physical restriction shall be distinguished from administrative sign-up permission. | UC 1.7, UC 3.2, UC 3.4, UC 3.5, SI, consolidated decision |
| SR-G-06 | Parent role and child links | The parent role shall represent parents of youth riders, care partners, or trainers. Every youth shall have at least one registered parent and may have up to four registered parents. The system shall enforce these limits when users or links are modified. | UC 1.1, UC 1.3, consolidated decision |
| SR-G-07 | Oversight property | Oversight shall not be an independent role. It shall be an additional property that can be combined with the parent, trainer, rider, or care partner role. The property refers to **supervision**: a user with this property may supervise youth riders; adult riders do not need supervision. | UC 1.3, UC 5.1, UC 5.2, consolidated decision |

### Status and plan derivation

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-G-08 | Assignment status model | The system shall use **vacant** for empty assignments and for assignments for which a substitute is requested or required. It shall use **substituted** for assignments filled by a substitute. No separate acceptance or approval step shall be required. | UC 1.8, UC 1.9, UC 1.10, UC 2.1, UC 2.4, UC 3.1, UC 3.2, UC 3.3, UC 6.3, UC 6.4, SI, consolidated decision |
| SR-G-08.1 | Substitute notifications | For every substitute sign-up and cancellation, including actions performed by an admin or a parent for a child, the originally assigned rider shall be notified. A cancellation shall return the time slot to **vacant**. | SI, UC 3.2, UC 3.3, UC 1.9, UC 1.10, UC 6.3, UC 6.4 |
| SR-G-09 | Plan derivation and overrides | A week plan for a specific week shall be based on the default week plan and may be overridden individually for that week. Overrides shall be marked for the current week. A valid holiday plan shall override the normal week plan for its entire period of validity. | UC 2.1, UC 1.8, SI, consolidated decision |

### Language, data access, and retention

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-G-10 | Application language | The application shall be available in German. | consolidated decision |
| SR-G-11 | Registered-only data access | No stored data shall be publicly accessible. Unless explicitly stated otherwise, stored data shall be visible only to registered users. The Sunday pony riding event may be open to the general public, but the application and its data shall not be public. | SI, UC 2.1, UC 2.2, UC 2.3, UC 2.4, consolidated decision |
| SR-G-12 | Personal data access | Personal data shall be accessible only to the user concerned, the users with the parent role who are linked to that user, and administrators. Name entries in plans are exempt from this restriction and remain visible to registered users in accordance with SR-G-11. | consolidated decision |
| SR-G-13 | Current information only | Only currently valid instructions, service plans, and checklists shall be available. No historical instruction, service-plan, or checklist data shall be stored. This no-history rule does not apply to week plans or holiday plans. | UC 2.2, UC 2.3, UC 7.1, UC 7.2, UC 7.3, consolidated decision |
| SR-G-14 | Account-deletion data cleanup | When an account is deleted, all entries assigned to that account shall be removed from all plans, including historical plan data. This applies to child accounts, parent accounts, and other user accounts. | UC 1.2, consolidated decision |
| SR-G-15 | Deletion workflow separation | The system shall distinguish admin-initiated deletion under SR-1.2 from parent-initiated deletion requests under SR-6.6 to SR-6.9. Admin-initiated deletion shall use the confirmation flow in UC 1.2; parent-initiated deletion shall use the seven-day objection workflow. | UC 1.2, consolidated decision |
| SR-G-16 | Deleted-data notification | When an account is deleted, the user shall receive an email informing them about the deleted data. | consolidated decision |

## Admin system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-1.1 | Create user | The system shall allow an admin to create a user whose username should normally be the user's forename and shall be unique in the system. An adult user shall have a valid email address; a youth user may have an email address. Every youth user shall be linked to at least one parent. Parent-specific email verification and consent requirements are defined in SR-6.5. User account management shall be accessible only to administrative users. | UC 1.1, consolidated decision |
| SR-1.2 | Delete user | The system shall allow an admin to delete an existing user. When deleting a parent, the system shall check whether the linked children still have another parent. If not, the system shall warn the admin and require confirmation. Linked child accounts and their data shall be deleted only if the child is not yet 18 years old; data of children who are 18 or older shall be retained. | UC 1.2, consolidated decision |
| SR-1.3 | Modify user | The system shall allow an admin to modify youth/adult status, parent status and child links, rider, care partner, trainer, and horse expert roles, pony assignments, and the oversight property. The oversight property shall only be assigned in combination with the parent, trainer, rider, or care partner role. All modifications shall enforce the youth and parent constraints in SR-G-06. | UC 1.3, consolidated decision |
| SR-1.4 | Create pony | The system shall allow an admin to add a pony with a unique name. | UC 1.4 |
| SR-1.5 | Delete pony | Before deleting a pony, the system shall list all assignments and pony-specific instructions linked to it and require confirmation. | UC 1.5 |
| SR-1.6 | Modify pony | The system shall allow an admin to modify whether a pony is in service, on which days of the week it is in service for training, and whether it can be used in two groups on the same day. The two-group setting shall be configurable individually for each day. | UC 1.6, consolidated decision |
| SR-1.7 | Define default week plan | The system shall allow an admin to define default assignments in a timetable from Monday to Sunday. The timetable shall have a line item for each pony scheduled for that day and allow the allocation of a rider or care partner. If UC 1.6 permits two groups, separate assignments shall be provided for both groups. Assignments shall only be made on days when the pony is in service and shall respect the group settings. | UC 1.6, UC 1.7, consolidated decision |
| SR-1.7.1 | Service line items | The week plan shall have a line item for each of the services "Frühdienst", "Mittagsdienst", and "Spätdienst", allowing the allocation of a rider or care partner. These services shall have no fixed start or end time in the plan. | UC 1.7, UC 3.4, consolidated decision |
| SR-1.7.2 | Lesson line items | The week plan shall have a separate line item for lessons. Lessons shall take place in the afternoon in one or two groups, with up to two lesson times. Each lesson time shall have a start time, an end time, a trainer, and the riders assigned to the group. | UC 1.7, UC 4.1, consolidated decision |
| SR-1.7.3 | Oversight line items | The week plan shall have a separate line item for oversight. It shall allow the assignment of a user with the oversight property and a start and end time. There shall be only one supervision time for free riding per day. | UC 1.7, UC 5.1, consolidated decision |
| SR-1.8 | Initiate holiday plans | The system shall allow an admin to initiate a holiday plan with a start date and an end date for public school holidays. The plan shall be based on the default week plan. All default assignments shall be removed, and all resulting time slots shall be set to **vacant**. The holiday plan shall override the normal week plan for its period of validity. | UC 1.8, consolidated decision |
| SR-1.9 | Sign up child as substitute | The system shall allow an admin to sign up a child for an assignment marked as **vacant** without a separate approval step. The week plan shall then mark the assignment as **substituted**. Riding-slot eligibility shall follow SR-3.2.1. | UC 1.9, consolidated decision |
| SR-1.10 | Cancel child substitute sign-up | The system shall allow an admin to select a child's substitute assignment and cancel the sign-up. The week plan shall then mark the time slot as **vacant** again. | UC 1.10, consolidated decision |

## Registered user system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-2.1 | View week plan | The system shall allow a registered user to view the week plan for a selected week. By default, the current week shall be shown. | UC 2.1 |
| SR-2.1.1 | Derive and mark weekly plans | The displayed week shall be derived according to SR-G-09. The plan shall clearly mark **vacant** assignments and overrides for the current week. | UC 2.1, UC 1.8, consolidated decision |
| SR-2.2 | View service plans | The system shall allow a registered user to view the current service plans for "Frühdienst", "Mittagsdienst", and "Spätdienst". Each service plan shall provide an informational checklist. The checklists shall be informational only and shall not be filled out by users. | UC 2.2, consolidated decision |
| SR-2.3 | View current instructions | The system shall allow a registered user to view the current general service instructions and the pony-specific service instructions for each pony. General instructions shall include information for all ponies and other animals, for example cats and chickens. Only currently valid instructions shall be available. | UC 2.3, consolidated decision |
| SR-2.4 | View Sunday Pony-Riding plan | The system shall show the Sunday Pony-Riding plan as a table grouped by month for the next three months. Each Sunday shall have one line item with the columns Date, Rider 1, Rider 2, Casher, and Remarks. The three positions Rider 1, Rider 2, and Casher shall each contain at most one name. Vacant positions shall be marked as **vacant**. | UC 2.4, consolidated decision |
| SR-2.5 | Holiday plan access | Once a holiday plan has been created, it shall be visible and editable to all registered users. | UC 2.1, consolidated decision |

## Rider system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-3.1 | Request substitute | The system shall allow the assigned rider to select one of their planned assignments in an individual week and mark it as **vacant**. The week plan shall clearly show all registered users that a substitute is being sought for that day and pony. | UC 3.1, SI, consolidated decision |
| SR-3.1.1 | Parent and admin substitute requests | The system shall also allow a user with the parent role or an administrator to mark an assigned time slot in an individual week as **vacant**. No separate approval step shall be required. | SI, consolidated decision |
| SR-3.2 | Sign up as substitute | The system shall allow a rider to select an assignment marked as **vacant** and sign up for it without a separate approval step. The week plan shall mark the assignment as **substituted**, and the originally assigned rider shall receive a notification that the substitute request has been successful. | UC 3.2, consolidated decision |
| SR-3.2.1 | Riding-slot eligibility | Riding slots may be taken over only by users with the rider or care partner role. For care partners, this permission covers administrative sign-up only and does not permit sitting on a pony. | SI, UC 3.2, UC 1.9, UC 6.3, consolidated decision |
| SR-3.3 | Cancel substitution | The system shall allow a rider to cancel their own substitute sign-up. The time slot shall become **vacant** again, and the originally assigned rider shall receive a notification. | UC 3.3, SI |
| SR-3.4 | Sign up for service | The system shall allow a rider to use the week plan for a selected week and sign up for "Frühdienst", "Spätdienst", or "Mittagsdienst". These services shall have no fixed start or end time in the plan. | UC 3.4, consolidated decision |
| SR-3.5 | Sign up for Sunday Pony Riding | The system shall allow a rider to sign up for a specific Sunday date as Rider 1 or Rider 2. Each position shall contain at most one name. | UC 3.5, consolidated decision |

## Care partner system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-C-01 | Care partner use cases | Care partners shall have the same use cases as riders, including pony assignments, services, substitute requests, substitute sign-ups and cancellations, and Sunday Rider 1 or Rider 2 positions. | UC 1.7, UC 3.1, UC 3.2, UC 3.3, UC 3.4, UC 3.5, consolidated decision |
| SR-C-02 | Formal restriction on sitting on a pony | Care partners shall formally not be allowed to sit on a pony. This restriction shall apply to physical riding and shall not remove their administrative planning and sign-up permissions. | Stakeholder care partner rules, SI, consolidated decision |

## Trainer system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-4.1 | Announce training | The system shall allow a trainer to sign up for training days in a selected week and define one or two groups, the riders in each group, and the time frame of each group. Lesson times shall comply with SR-1.7.2. | UC 4.1, UC 1.7, consolidated decision |
| SR-4.1.1 | Training availability | Training shall only be planned on days when the assigned ponies are in service and shall respect the group settings defined in UC 1.6. | UC 4.1, UC 1.6 |
| SR-4.2 | View training dates report | The system shall allow a trainer to generate an overview of their planned training time slots for a selected month and provide an authorized, print-optimized browser view. Separate PDF generation and PDF file storage are not required in the lean MVP. | UC 4.2, consolidated decision |
| SR-4.3 | Cancel training | The system shall allow a trainer to select a planned training in a selected week and cancel it. | UC 4.3 |

## Oversight system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-5.1 | Sign up for oversight | The system shall allow a user with the oversight property to sign up for supervision in a selected week and define the start and end time. Only one supervision time for free riding shall be provided per day. | UC 5.1, UC 1.7, consolidated decision |
| SR-5.2 | Cancel oversight | The system shall allow a user with the oversight property to select their oversight sign-up in a selected week and cancel it. | UC 5.2 |

## Parent system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-6.1 | Sign up for casher | The system shall allow a parent to sign up for a specific Sunday date as the casher. The system shall verify that the casher is an adult, meaning at least 18 years old. | UC 6.1, consolidated decision |
| SR-6.2 | Cancel casher sign up | The system shall allow a parent to select and cancel their casher sign-up for a specific Sunday date. | UC 6.2 |
| SR-6.3 | Sign up child as substitute | The system shall allow a parent to sign up their linked child for an assignment marked as **vacant** without a separate approval step. The week plan shall then mark the assignment as **substituted**. | UC 6.3, SI, consolidated decision |
| SR-6.4 | Cancel child substitute sign-up | The system shall allow a parent to select their linked child's substitute assignment and cancel the sign-up. The time slot shall become **vacant** again. | UC 6.4, SI |
| SR-6.5 | Parent email and consent | When creating a parent account, the user shall register with a valid email address and verify it using a verification code. The user shall also consent to the app's data protection agreement (DSGVO) for themselves and their children. | UC 1.1, consolidated decision |
| SR-6.6 | Request own account deletion | A parent shall be able to request deletion of their own account. When the last parent linked to a child requests deletion, the child's account shall also be marked for deletion only if the child is not yet 18 years old. | UC 1.2, consolidated decision |
| SR-6.7 | Deletion request email | A parent-initiated deletion request shall start the deletion process and trigger an email to the user: "Ihr Account wird gelöscht. Bitte haben Sie dafür Verständnis, dass die Bearbeitung bis zu sieben Tage dauern kann." | consolidated decision |
| SR-6.8 | Object to parent-initiated deletion | For a parent-initiated deletion request, an administrator may object within seven days. If an administrator objects, the account shall not be deleted and the user shall receive another email: "Die Löschung wurde nicht vorgenommen." | consolidated decision |
| SR-6.9 | Automatic deletion after objection period | If no administrator objects to a parent-initiated deletion request within seven days, the account shall be deleted automatically. | consolidated decision |
| SR-6.10 | Notify other parents | When a parent account is deleted, every other parent linked to the same child shall be notified by email. When a child account is deleted, all remaining parents linked to that child shall be notified by email. | consolidated decision |

## Horse expert system requirements

| ID | Name | Description | Source |
| --- | --- | --- | --- |
| SR-7.1 | Define service plan | The system shall allow a horse expert to edit the checklists for "Frühdienst", "Mittagsdienst", and "Spätdienst". The checklists shall be informational only and shall not be filled out by users. Only the current service plans shall be available; no historical service-plan or checklist data shall be stored. | UC 7.1, consolidated decision |
| SR-7.2 | Define current general instructions | The system shall allow a horse expert to edit the current general service instructions, including general information for all ponies and other animals such as cats and chickens. Only currently valid instructions shall be available; no historical instruction data shall be stored. | UC 7.2, consolidated decision |
| SR-7.3 | Define current pony-specific instructions | The system shall allow a horse expert to edit the current service instructions for each pony. Only currently valid instructions shall be available; no historical instruction data shall be stored. | UC 7.3, consolidated decision |
