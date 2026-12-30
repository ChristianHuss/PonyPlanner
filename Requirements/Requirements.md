# Introduction

This document provides the requirements for the application PonyPlanner.
PonyPlanner aims to provide a web application with mobile support for managing the day-to-day business at the pony riding site of the TSVS Kiel sports club.

# Main functions

| ID | Text |
| --- | --- |
| F1 | The app provides a week plan showing which rider is assigned to which pony for each day of the week. |
| F1.1 | The week plan is based on a default week plan. But for an individual week, substitutes may override the default assignments. |
| F1.2 | The week plan has one line item for each pony. It also has daily line items for the services "Frühdienst", "Mittagsdienst" and "Spätdienst". These services have no fixed start or end time in the plan. The week plan also has line items for "Unterricht" and "Aufsicht". Lessons take place in the afternoon in one or two groups, and there can be up to two lesson times. Each lesson time has a start time, an end time and a trainer. There is only one supervision time for free riding, with a start time, an end time and the person providing supervision. |
| F1.3 | The week plan marks overrides for the current week. |
| F1.4 | The assigned rider, a user with the "Rider's Parent" role, or an administrator may mark an assigned time slot in an individual week with the status "Substitute requested" ("Vertretung gesucht"). |
| F1.5 | A substitute may be entered by a rider, a user with the "Rider's Parent" role, or an administrator. No formal acceptance or approval is required. |
| F1.5.1 | Riding slots may be taken over by users with the "Rider" or "Caring Participation" ("Tüdelbeteiligung") role. |
| F1.6 | The week plan shall mark time slots that have been filled by substitutes. |
| F1.7 | For selected ponies, an administrator may create two assignments on an individual day. |
| F2 | The app provides a monthly plan for the Sunday Pony Riding ("Ponyreitliste"). |
| F2.1 | For every Sunday, the Sunday Pony Riding List contains three positions: "Reiter 1", "Reiter 2" and "Kassierer". Each position contains one name. Unoccupied positions are marked in the plan. |
| F2.2 | The cashier must be an adult. |
| F3 | The app provides special holiday plans based on the week plan. |
| F3.1 | An administrator of the application may create holiday plans for a specified time frame of public school holidays (start and end dates). |
| F3.2 | Once the holiday plan is created, it is visible and editable to all registered users. |
| F3.3 | When a holiday plan is initially created, it marks all time slots in the week plan with the status "Substitute required" ("Vertretung gesucht"). |

# Instructions and service plan requirements

| ID | Text |
| --- | --- |
| I1 | The app provides the currently valid instructions regarding the care of the ponies. |
| I1.1 | The current instructions contain general information regarding all ponies and other animals (e.g., cats and chickens). |
| I1.2 | The current instructions contain individual instructions for each pony. |
| I1.3 | Only the currently valid instructions are available; no historical instruction data are stored. |
| I2 | The app provides the current service plans. |
| I2.1 | The current service plans provide an informational checklist for the "Frühdienst". |
| I2.2 | The current service plans provide an informational checklist for the "Mittagsdienst". |
| I2.3 | The current service plans provide an informational checklist for the "Spätdienst". |
| I2.4 | The checklists are informational only and are not filled out by users. |
| I2.5 | Only the current service plans are available; no historical service plan or checklist data are stored. |

# Administration requirements

| ID | Text |
| --- | --- |
| A1 | The application provides user account management. This function is accessible to administrative users only. |
| A1.1 | User management allows administrators to create and delete users and to assign them to user roles. |

## User role "Rider"

| ID | Text |
| --- | --- |
| A2 | User role "Rider" ("Reiter") |
| A2.1 | The application provides the user role "Rider" ("Reiter"). A rider is a person who has been approved to ride a pony. |

## User role "Rider's Parent"

| ID | Text |
| --- | --- |
| A3 | User role "Rider's Parent" ("Elternteil") |
| A3.1 | A user with the "Rider's Parent" role is allowed to perform supervisory duties. |
| A3.2 | Children of a user with the "Rider's Parent" role may take on the roles "Rider" or "Caring Participation". |
| A3.3 | When creating an account with the "Rider's Parent" role, the user must register with a valid email address and verify the email address using a verification code. |
| A3.4 | Up to two users with the "Rider's Parent" role may be linked to the same child. |
| A3.5 | When creating an account with the "Rider's Parent" role, the user must consent to the app's data protection agreement (DSGVO) for themselves and their children. |
| A3.6 | Users with the "Rider's Parent" role may request deletion of their own accounts. When the last user with the "Rider's Parent" role linked to a child requests deletion of their own account, the child's account is also marked for deletion if the child is not yet 18 years old. |
| A3.7 | A deletion request starts the deletion process and triggers an email to the user: "Ihr Account wird gelöscht. Bitte haben Sie dafür Verständnis, dass die Bearbeitung bis zu sieben Tage dauern kann." |
| A3.8 | An administrator may object to the deletion within seven days. If an administrator objects, the account is not deleted and the user receives another email: "Die Löschung wurde nicht vorgenommen." |
| A3.9 | If no administrator objects within seven days, the account is deleted automatically. |
| A3.10 | When an account is deleted, all entries assigned to that account must be removed from all plans, including historical data. This applies to entries associated with child accounts and accounts with the "Rider's Parent" role. |
| A3.11 | When an account with the "Rider's Parent" role is deleted, every other user with the "Rider's Parent" role linked to the same child must be notified by email. When a child account is deleted, all remaining users with the "Rider's Parent" role linked to that child must be notified by email. |
| A3.12 | When an account is deleted, the user receives an email informing them about the deleted data. |

## User role "Caring Participation"

| ID | Text |
| --- | --- |
| A4 | User role "Caring Participation" ("Tüdelbeteiligung") |
| A4.1 | The user can be assigned to a pony, can take over services and may take over riding slots as defined in F1.5.1. |

# General requirements

| ID | Text |
| --- | --- |
| G1 | The application is available in German. |
| G2 | No stored data shall be publicly accessible. Unless explicitly stated otherwise, stored data (e.g., week plans and holiday plans) are visible only to registered users. |
| G2.1 | Personal data shall be accessible only to the user concerned, the users with the "Rider's Parent" role who are linked to that user, and administrators. Name entries in plans are exempt from this restriction and remain visible to registered users in accordance with G2. |
