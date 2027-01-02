# System Intention

## Purpose and context

The purpose of PonyPlanner is to provide a management application that supports the day-to-day operations of the pony riding stable of the TSVS Kiel sports club.

The main focus is on organizing weekly riding lessons, rider-to-pony assignments, and pony care.

## Target group and platform

PonyPlanner is intended for registered members and helpers of the TSVS Kiel pony riding stable, including administrators, riders, care partners, parents of participants under 18, trainers, supervisors, and horse experts.

The platform is a server-side NestJS monolith with a responsive, server-rendered web application/PWA for desktop and mobile browsers, using PostgreSQL. Native mobile applications are not included in the lean MVP, and all planning writes require an online connection.

## Weekly planning and substitute arrangements

The system supports default weekly assignments as well as changes for individual weeks.

For an individual week, the assigned rider, a user with the "Parent" role, or an administrator may mark an assignment as "vacant" or enter a substitute without a separate approval step. Riding slots may be taken over only by users with either the "Rider" role or the "care partner" role.

The week plan shall clearly mark vacant assignments and assignments that have been filled by a substitute. If a substitute sign-up is canceled, the original rider shall be notified that the slot is vacant again.

## Special events

### Sunday pony riding

Sunday pony riding is a special TSVS Kiel event open to the general public. This openness applies only to the event itself, not to the application or its data. The Sunday Pony Riding plan, names, and other stored data remain accessible only to registered users and are subject to the applicable rules for access to personal data.

### Public school holidays

During public school holidays, a holiday plan overrides the default week plan for the configured start and end dates. All regular assignments are initially removed, and every time slot in the resulting holiday plan is marked as "vacant".
