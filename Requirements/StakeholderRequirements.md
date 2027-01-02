# Stakeholder Requirements for the PonyPlanner application

## General considerations

### User roles and properties

There are different types of users interacting with the application:

- administrator / admin
    - administer the application
    - manage users (create, modify, delete)
    - manage ponies (create, modify, delete)
    - initiate holiday plans
    - define the week plan

- rider
    - is assigned to a certain pony
    - can do services
    - can sign up for Sunday Pony riding as rider

- care partner
    - takes care of a pony and has the same use cases as riders
    - can do services
    - can sign up for Sunday Pony riding as rider
    - is formally not allowed to sit on a pony

- trainer
    - provides riding lessons

- parent
    - is a parent of a youth (younger than 18 years) rider, care partner, or trainer
    - every youth needs to have at least one registered parent
    - every youth can have up to four registered parents
    - can sign up for Sunday Pony riding as casher

- horse expert
    - defines service plans for "Frühdienst", "Spätdienst", "Mittagsdienst"
    - defines current general instructions
    - defines current pony-specific instructions

**Oversight property:** Oversight is not an independent user role. It is an additional property that can be combined with the parent, trainer, rider, or care partner role. This property refers to **supervision**: a user with this property may supervise youth riders; adult riders do not need supervision.

## Use cases

### Admin use cases

| ID | Name | Description |
| --- | --- | --- |
| UC 1.1 | Create new user | As an admin I want to use the app's user management to create a new user.<br>A user has a username (most likely their forename) that must be unique in the system.<br>An adult user must have a valid email address; youth users may have an email address.<br>Youth users must be linked to a parent user. |
| UC 1.2 | Delete user | As an admin I want to use the app's user management to delete an existing user.<br>When deleting a parent user, the system shall check whether the children linked to the parent user still have a reference to another parent user. If not, the system shall warn me and, after confirmation, delete the linked child accounts and their data only if the child is not yet 18 years old. |
| UC 1.3 | Modify user | As an admin I want to use the app's user management to modify the account of a user.<br>This includes the following settings:<br>- whether the user is youth or adult<br>- whether the user is a parent<br>- if the user is a parent, which children are linked to the user<br>- whether the user is a rider<br>- whether the user is a care partner<br>- if the user is a rider or a care partner, which pony is assigned to the user<br>- whether the user is a trainer<br>- if the user has the parent, trainer, rider, or care partner role, whether the user also has the oversight property<br>- whether the user is a horse expert<br><br>All modifications shall comply with the youth and parent constraints defined under "User roles and properties". |
| UC 1.4 | Create pony | As an admin I want to use the app's pony management to add a new pony.<br>A pony has a unique name in the system. |
| UC 1.5 | Delete pony | As an admin I want to use the app's pony management to delete a pony from the system.<br>Before deleting a pony, the system shall list all assignments and pony-specific instructions linked to it and require confirmation. |
| UC 1.6 | Modify pony | As an admin I want to use the app's pony management to modify the attributes of a pony.<br>This includes<br>- if the pony is still in service (is used for the training)<br>- on which days of the week the pony is in service for training<br>- if the pony can be used in two groups on the same day (setting for each day, individually) |
| UC 1.7 | Define week plan | As an admin I want to use the app's week planner to define the default assignments for the week.<br>The week planner is a timetable from Monday to Sunday.<br>The timetable has a line item for each pony scheduled for that day. These fields allow the allocation of a rider or care partner. If UC 1.6 permits two groups for that pony on that day, the line item provides separate assignments for both groups. Assignments shall only be made on days when the pony is in service and shall respect the group settings defined in UC 1.6.<br>The timetable has a line item for each service: "Frühdienst", "Mittagsdienst", "Spätdienst". These fields allow the allocation of a rider or care partner.<br>The timetable has a separate line item for lessons. It supports one or two groups and allows the assignment of a trainer and the riders for each group, together with the start and end time of each group.<br>The timetable has a separate line item for oversight. It allows the assignment of a user with the oversight property and the start and end time of the oversight. |
| UC 1.8 | Initiate holiday plans | As an admin I want to use the app's holiday planner to initiate the creation of a holiday plan.<br>A holiday plan has a start date and an end date.<br>A holiday plan is based on the default week plan.<br>All default assignments are removed, and all resulting time slots are set to "vacant".<br>The holiday plan overrides the normal week plan for its period of validity. |
| UC 1.9 | Sign up child as substitute | As an admin I want to use the app's week planner to sign up a child for an assignment marked as "vacant".<br>The week plan shall then clearly mark the assignment as substituted. |
| UC 1.10 | Cancel child substitute sign-up | As an admin I want to use the app's week planner to select a child's substitute assignment and cancel the sign-up.<br>The week plan shall then mark the time slot as "vacant" again. |

### Registered user use cases

| ID | Name | Description |
| --- | --- | --- |
| UC 2.1 | View week plan | As a registered user I want to view the week plan for a selected week. By default, the week plan shall show the current week.<br>The week plan for a specific week is based on the default week plan and can be overridden individually for each week.<br>If a holiday plan is valid for the selected period, it overrides the normal week plan for its entire period of validity.<br>The plan shall clearly mark vacant assignments. |
| UC 2.2 | View service plan | As a registered user I want to view the defined service plans for "Frühdienst", "Mittagsdienst", "Spätdienst". |
| UC 2.3 | View current service instructions | As a registered user I want to view the current service instructions. This includes the general service instructions and the pony-specific service instructions for each pony. |
| UC 2.4 | View Sunday Pony-Riding plan | As a registered user I want to view the Sunday Pony-Riding plan.<br>The plan shall be shown as a table grouped by month. For each Sunday, the table shall contain one line item. The table shall have the following columns: Date, Rider 1, Rider 2, Casher, Remarks.<br>The plan shall show the next 3 months.<br>The plan shall clearly mark vacant assignments. |

### Rider use cases

| ID | Name | Description |
| --- | --- | --- |
| UC 3.1 | Request substitute | As a rider I want to use the app's week planner to select one of my planned assignments and mark it as "vacant".<br>The week plan shall clearly mark the assignment as vacant for all users so that everyone is aware that a substitute is being sought for this day and this pony. |
| UC 3.2 | Sign up as substitute | As a rider I want to use the app's week planner to select an assignment marked as "vacant" and sign up for it. The week plan shall then clearly mark the assignment as substituted. The originally assigned rider shall receive a notification that the substitute request has been successful. |
| UC 3.3 | Cancel substitution | As a rider signed up for a specific substitute assignment, I want to select the substitute assignment in the week plan and cancel my sign-up. The originally assigned rider shall receive a notification that the time slot is vacant again. |
| UC 3.4 | Sign up for service | As a rider I want to use the app's week plan for a selected week and sign up for one of the services "Frühdienst", "Spätdienst", "Mittagsdienst". |
| UC 3.5 | Sign up for Sunday Pony riding | As a rider I want to use the app's Sunday Pony riding view to sign up for a specific date as Rider 1 or Rider 2. |

### Care partner use cases

*Care partners have the same use cases as riders. Formally, however, they are not allowed to sit on a pony.*

### Trainer use cases

| ID | Name | Description |
| --- | --- | --- |
| UC 4.1 | Announce training | As a trainer I want to use the app's week planner for a selected week and sign up for training days.<br>When defining the training, I want to define whether I do one or two groups, which rider is in which group, and the time frame of each group.<br>Training shall only be planned on days when the assigned ponies are in service and shall respect the group settings defined in UC 1.6. |
| UC 4.2 | View training dates report | As a trainer I want to use the app's training dates report to generate an overview for a selected month of my planned training time slots.<br>The system shall provide an authorized, print-optimized browser view instead of storing a separate PDF file. |
| UC 4.3 | Cancel training | As a trainer I want to use the app's week planner for a selected week to select a planned training and cancel it. |

### Oversight use cases

| ID | Name | Description |
| --- | --- | --- |
| UC 5.1 | Sign up for oversight | As a user with the oversight property I want to use the app's week planner for a selected week and sign up for supervision. When signing up, I want to define the start and end time of the supervision. |
| UC 5.2 | Cancel oversight | As a user with the oversight property I want to use the app's week planner for a selected week, select my oversight sign-up, and cancel it. |

### Parent use cases

| ID | Name | Description |
| --- | --- | --- |
| UC 6.1 | Sign up for casher | As a parent I want to use the app's Sunday Pony Riding view to sign up for a specific date as the casher. |
| UC 6.2 | Cancel casher sign up | As a parent who is signed up as the casher for a specific date, I want to select my casher sign-up in the Sunday Pony-Riding plan and cancel it. |
| UC 6.3 | Sign up child as substitute | As a parent I want to use the app's week planner to sign up my linked child for an assignment marked as "vacant".<br>The week plan shall then clearly mark the assignment as substituted. |
| UC 6.4 | Cancel child substitute sign-up | As a parent whose linked child is signed up for a substitute assignment, I want to select the child's substitute assignment in the week plan and cancel the sign-up.<br>The week plan shall then mark the time slot as "vacant" again. |

### Horse expert use cases

| ID | Name | Description |
| --- | --- | --- |
| UC 7.1 | Define service plan | As a horse expert I want to use the app's service plan view to edit the checklist for the services "Frühdienst", "Mittagsdienst", "Spätdienst". |
| UC 7.2 | Define current general instructions | As a horse expert I want to use the app's service instruction view to edit the general service instructions. |
| UC 7.3 | Define current pony-specific instructions | As a horse expert I want to use the app's service instruction view to edit the pony-specific service instructions. |
