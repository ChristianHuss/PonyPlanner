# Introduction

This document provides the requirements for the application PonyPlanner.
The aim of this application is to provide a mobile and web application for managing the day-to-day business in the pony riding site of the TSVS Kiel sports club.

# Main functions

F1 - The app provides a week plan showing which rider is assigned to which pony for each day of the week.
F1.1 - The week plan is based on a default week plan. But for an individual week, substitutes may override the default assignments.
F1.2 - The week plan has one line-item for each pony. Additionally, it has additional line-items for services that need to be fullfilled every day. These are "Frühdienst", "Mittagsdienst", "Spätdienst". Further, the week plan has a line item indicating wheter a lesson is been given "Unterricht" and who is the trainer or  which person is giving oversight "Aufsicht" for the free riding time. For both of these types a timeschedule (start- and endtime) are provided as well.
F1.3 - The week plan marks overrides for the current week.
F1.4 - The week plan allows the assigned rider to mark an assigned time slot in an individual week as substitude requested ("Vertretung gesucht")
F1.5 - Any registered rider may take-over the timeslot which is market as substitute requested.
F1.6 - The week plan shall mark substituted time-slots.

F2 - The app provides a monthly plan for the Sunday Pony Riding ("Ponyreitliste).
F2.1 - The SundayPonyRidingList requires for every Sunday three persons to be assigned: 2 riders, 1 adult cashier ("Kassierer")

F3 - The app provides special holiday plans based on the week plan.
F3.1 - An administrator of the application may create holiday plans for a specified timeframe of public school holidays (start- and enddate)
F3.2 - Once the holiday plan is created, it is visible and editable to all registered users.
F3.2 - The initally created holiday plan marks all timeslots in the weekplan with substitute required "Vertretung gesucht".

# Administration requirements

A1 - The appllication provides a user account management. This function is accessible to administrativ users, only.
A1.1 - The user manamement allows to create users, deleted users and assign users to user roles.

A2 - User role "Rider" ("Reiter")
A2.1 The application provides a user role rider ("Reiter"). This is a person which has been approved for riding a pony.

A3 - User role "Riders Parent" ("Elternteil")
A3.1 - The user "Riders Parent" is allowed to do oversights.

A4 - User role "Caring Participation" ("Tüdelbeteiligung")
A4.1 - The user can be assigned to a pony and can take-over services.


# General requirements

G1 - The application uses German language