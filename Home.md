Welcome to the pockettutor-app wiki!

We will meet up every Monday between 10-12h and Thursday afternoon at 13h

Adjustment for M3:
* All user inputs should be sanitized to prevent long strings from breaking the UI. Currently, the profile screen is not scrollable, leading to layout issues when fields contain excessively long text entries.
* Reload bug: clicking the same tab in the bottom navigation bar reloads the page unnecessarily.
* DONE: The color of the date and time pickers does not align with the app’s theme.
* Date selection allows for years far in the future (e.g., 2050); this should have a reasonable limit.
* More subjects for lessons should be added.
* Be consistent with the use of uppercase and lowercase letters throughout the app.
* Dropdown menus should not be expandable if empty, or they should display a message indicating that they are empty when expanded.
* The system’s top bar color should be adjusted (currently deep purple by default).
* Users should be able to force close the app while staying signed in.
* Clarify phone number input (e.g., mention the country code).
* When adding a description for a tutor's profile, the keyboard cannot be dismissed easily.
* Consider adding a select all/deselect all option for the availability selection screen.
* DONE: Automatically capitalize the first letter of the name and last name when displayed in the UI.
* Include current location on the screen where students choose the lesson location.
* The calendar icon is not updated to the current date on the “find a student” screen.
* The filter icon in the “find a student” screen is unclear and should be changed to better indicate its purpose.
* Users should be able to sign out.
* The "ask other tutor for your lesson" button is unclear; consider using a different label for clarity.
* In the “My Courses” tab, dropdowns should indicate they contain content when collapsed.
* The "confirm" button in the "edit requested lesson" screen should be renamed to "update" and only be clickable when changes are made.
* The location component in the “confirm the lesson" tab appears abruptly; using a loading screen while waiting for the whole screen to load would be smoother.
* Consider language compatibility when both the student and tutor speak multiple languages. What language should be displayed in the lesson UI?
* There should be an option to cancel a lesson or mark it as done.


