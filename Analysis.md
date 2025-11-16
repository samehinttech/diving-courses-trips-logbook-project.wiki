## Scenario

As a team, we designed the website OceanDive that offers dive courses,
dive trips, and additional service “digital dive log.”
A new userEntity visits the website as a guest, browses available dive courses, and
books a course without a mandatory login. Similarly, guests can explore and book
dive trips without needing an account. Users are prompted to choose a valid
option of the dive certifications provided on the web when booking "dive trips
or advanced courses" or being non-divers otherwise, ensuring only qualified
divers can participate.

Users can optionally create an account to access the digital dive log service,
where they securely log dive details (dive number, dive date, dive location, air
temperature,
surface temperature, dive start time & end time, dive max depth and notes). Once
registered, they can view and/or edit their dive logs by adding, updating, or
deleting entries. Additionally, users can delete their accounts.

On the administrative side, admins manage the platform by adding/updating
courses, trips, and general content. They adjust trip availability and maintain
userEntity accounts (deactivating suspicious accounts or resetting passwords).
User autonomy is prioritized: divers retain full control over their data,
including the ability to delete dive logs permanently.

## User Stories

### Admin User Stories

1. As an admin, I want to add, update, and delete dive courses and trips so that
   the platform stays up to date.
2. As an admin, I want to manage trip availability so that users see only
   currently available trips.
3. As an admin, I want to edit website content (Terms and Conditions,
   Privacy Policies) to keep information accurate and relevant.
4. As an admin, I want to manage userEntity accounts (deactivate suspicious
   accounts, reset passwords) so that I can maintain platform security.
5. As an admin, I want to ensure users retain full control over their dive logs
   so that they can delete or modify their entries at any time.

### Guest stories (non-registered users)

1. As a guest, I want to browse available dive courses and trips without logging
   in so that I can explore options freely.
2. As a guest, I want to book a dive course or trip without needing an account
   so that I can make quick reservations.

### Registered User Stories

1. As a userEntity, I want to select a valid dive certification when booking diving
   trips or advanced courses so that I can comply with safety requirements.
2. As a userEntity, I want to select "non-diver" when booking trips or dive courses.
3. As a userEntity, I want to create an account so that I can securely store my dive
   logs.
4. As a userEntity, I want to log in so that I can access my saved dive logs and
   personal details.
5. As a userEntity, I want to view, update, or delete my dive logs so that I can
   manage my records efficiently.
6. As a userEntity, I want to delete my account so that I have full control over my
   data.

## Use Case Diagram
![Use Case Diagram](https://raw.githubusercontent.com/samehinttech/diving-courses-trips-logbook-project/main/assets/wireframe/use-case-diagram.png)

---

1. UC-1 [Create Account] – A userEntity creates an account to access personalized
   features.
2. UC-2 [Login] – A userEntity logs into the system.
3. UC-3 [Manage Dive Log (View, Update, Delete)] – A userEntity can view, update, or
   delete their dive logs.
4. UC-4 [Book Dive Trip] – A guest or userEntity books a dive trip.
5. UC-5 [Select Dive Certification (or No Certification)] – A userEntity must select a
   valid dive certification when booking trips.
6. UC-6 [Book Dive Course] – A guest or userEntity books a dive course.
7. UC-7 [Browse Courses & Trips] – A guest or userEntity can browse available dive
   courses and trips.
8. UC-8 [Delete Account] – A userEntity deletes their account.
9. UC-9 [Manage Courses & Trips (Add, Update, Delete)] – An admin manages
   courses and trips.
10. UC-10 [Manage Trip Availability] – An admin updates trip availability.
11. UC-11 [Manage User Accounts] – An admin manages userEntity accounts.
12. UC-12 [Ensure User Data Control] – Ensures users can manage and control
    their data.