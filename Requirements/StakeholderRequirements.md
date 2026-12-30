# Stakeholder Requirements for the PonyPlanner application

## General considerations

### User roles

There are different types of users interacting with the application:

- administator / admin
    - administrate the application
    - manage users (create, modify, delete)
    - manage ponys (create, modify, delete)
    - initiate holiday plans
    - define week plan

- rider
    - are assigned to a certain pony
    - can do services
    - can sign up for Sunday Pony riding as rider

- care partner
    - take care for a pony but do not actually ride a pony
    - can do services
    - can sign up for Sunday Pony riding as rider

- trainer
    - provide riding lessons

- oversight
    - are allowed to oversight youth riders

- parent
    - parent of youth (younger than 18 years) rider or care partner or trainer
    - any youth needs to have at least on registered parent
    - any youth can have up to four registered parents
    - can sign up for Sunday Pony riding as casher

- horse expert
    - define service plans for "Frühdienst", "Spätdienst", "Mittagsdienst"
    - define current general instructions
    - define current pony specific instructions

## use cases

### admin use cases

**UC 1.1 Create new user**

As an admin I want to use the apps user management to create a new user.
A user has a user name (most likely his/her forename) that needs to be unique in the system.
An adult user must have a valid email adress, youth users may have an email address.
Youth users must be linked to a parent user.

**UC 1.2 Delete user**

As an admin I want to use the apps user management to delete an existing user.
Deleting a user removes all data stored in the system that is linked to this user from the system. Where references are necessary, the system shall replace the reference with a reference to "unkown user".
When deleting a parent user, the system shall check, if the childs linked to the parent user still have a reference to another parent user. If not, the system shall warn me and after confirmation delete the linked child users as well.

**UC 1.3 Modify user**

As an admin I want o use the apps user management to modify the account of a user.
This includes the following settings:
- if the user is youth or adult
- if the user is a parent
- in case the user is a parent, which childs are linked to the user
- if the user is a rider
- if the user is a care partner
- in case the user is a rider or a care partner, which pony is assigned to the user
- if the user is a trainer
- if the user is approved to oversight riders
- if the user is a horse expert

**UC 1.4 Create pony**

As an admin I want to use the apps pony management to add a new pony.
A pony has a unique name in the system.

**UC 1.5 Delete pony**

As an admin I want to use the apps pony management to delete a pony from the system.

**UC 1.6 Modify pony**

As an admin I want to use the apps pony management to modify the attributes of a pony.
This includes
- if the pony is still in service (is used for the training)
- on which days of the week the pony is in service for training
- if the pony can be used in two groups on the same day (setting for each day, individually)

**UC 1.7 Define week plan**

As an admin I want to use the apps week planner to define the default assignments for the week.
The week planner is a timetable from Monday to Friday.
The timetable has a line-item for each pony, planned for the day. These fields allow to allocate a rider or care partner.
The timetable has a line-item for each service: "Frühdienst", "Mittagsdienst", "Spätdienst". These fields allow to allocate a rider or care partner.
The timetable has a line-item for lesson / oversight, which provides an assigement to an trainer or oversight user and a field to enter start and endtime of the lesson / oversight.

**UC 1.8 Initiate holiday plans**

As an admin I want to use the apps holiday planner to initiate the creation of a holiday plan.
A holiday plan has a start date and an end date.
A holiday plan is based on the default week plan.
All default assignements are removed and set to "substitude required".
The holiday plan overrides the normal weak plan for the defined time frame.

## any user use cases

**UC 2.1 View week plan**

As a registered user I want to view the week plan for a selected week. By default the week plan shall show up for the current week.
The plan shall clearly mark empty assignments.

**UC 2.2 View service plan**

As a registerd user I want to view the defined service plans for "Frühdienst", "Mittagsdienst", "Spätdienst"

**UC 2.3 View current service instructions**

As a registered user I want to view the current service instructions. This includes the general service instructions and the pony specific service instructions for each pony.

**UC 2.2 View Sunday Pony-Riding plan**

As a registered user I want to view the Sunday Pony-Riding plan.
The plan shall show as a table, grouped in months. For each Sunday, the table shall contain a line-item. The table shall have the following columns: Date, Rider 1, Rider 2, Casher, Remarks.
The plan shall show the next 3 months.
The plan shall clearly mark empty assignments.

## rider user cases

**UC 3.1 Request subsitute**

As a rider I want to use the apps week planner, select one of my planned assignemnts and mark the assigment as "substitude requested".
The week plan display shall mark the assigment then for all users clearly, so that everyone is aware, that a substite is being searched for this day and this pony.

**UC 3.2 Sign up as substitue**

As a rider I want to use the apps week planner, select an assignment which is marked as "substitude requested" and sign up for the assignment. The week plan shall then clearly mark the assignment as substituted. The originally assigned rider shall get a notification, that has substitude request has been successful.

**UC 3.3 Cancel substitution**

As a rider signed up for a specific substitute assignemnt, I want to select the substitue assignment in the week plan an cancel my sign-up. The originally assigned rider shall get a notification, that the timeslot is vacant again.


**UC 3.4 Sign up for service**

As a rider I want to use the apps week plan for a selected week and sign up for one of the serivces "Frühdienst", "Spätdienst", "Mittagsdienst"

**UC 3.5 Sign up for Sunday Pony riding**

As a rider I want to use the apps Sunday Pony riding view to sign-up for a specific date as rider 1 or rider 2.

## care partner user cases

* use cases for care partners are identical to riders use cases*

### trainer user cases

**UC 4.1 Announce training**

As a trainer I want to use the apps week planner for a selected week and sign up for training days.
When defining the training, I want to define, if I do one or two groups, which rider is in which group and the timeframes of each group.

**UC 4.2 View training dates report**

As a trainer I want to use the apps training dates report to generate an overview for a selected month, when my planned training timeslots are. The system shall allow to store the report as a pdf file.

**UC 4.3 Cancel training**

As a trainer I want to use the apps week planer for a selected week, select a planned training and cancel the training.

### OVersight use cases

**UC 5.1 Sign up for oversight**

As an oversight I want to use the apps week planner for a selected week sign up for an oversight. When signing up, I want to define start- and endtime for the oversight.

**UC 5.2 Cancel oversight**

As an oversight I want to use the apps week planner for a selected week, select my sign up for an oversight and cancel the sign-up.

### parent use cases

*Covered by the any user use cases. No dedicated use cases so far.*

### horse expert use cases

**UC 7.1 Define service plan**

As a horse expert I want to use the apps service plan view to edit the checklist for the services "Frühdienst", "Mittagsdienst", "Spätdienst".

**UC 7.2 Define current general instructions**

As a horst expert I want to use the apps service instruction view to edit the general service instructions.

**UC 7.3 Define current pony specific instructions**

As a horse expert I want to use the apps service instruction view to edit the pony specific service instructions.

