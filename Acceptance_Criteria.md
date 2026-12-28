
# Acceptance Criteria

## US-1: Student Registration

- Given the student is on the registration page
- When the student enters valid details
- Then a new student account should be created.
- And a success message should be displayed.

## US-2: Student Login

- Given the student has a registered account
- When the student enters correct credentials
- Then the student should be logged in successfully.
- And the dashboard should be displayed.

## US-3: View Upcoming Events

- Given the student is logged in
- When the student opens the events page
- Then upcoming events should be displayed.
- And event name, date and venue should be visible.

## US-4: Event Registration

- Given the student is logged in
- When the student clicks on Register for an event
- Then the participation should be recorded.
- And a confirmation message should be displayed.

## US-5: Add New Events

- Given the admin is logged in
- When the admin submits valid event details
- Then the new event should be added to the system.
- And the event should appear in the events list.

## US-6: Approve Participation

- Given a student has registered for an event
- When the admin approves the request
- Then the student status should change to Approved.
- And the updated status should be visible.

## US-7: View Participation Reports

- Given the faculty coordinator is logged in
- When the coordinator opens participation reports
- Then student participation details should be displayed.

## US-8: Manage Event Details

- Given the event coordinator is logged in
- When the coordinator updates event details
- Then the updated information should be saved.
