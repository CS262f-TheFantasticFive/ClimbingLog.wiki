# URPS
## Usability
The app's UI should be easy to understand - a new user should be able to go wherever she/he needs within 3 minutes of using the app.

When a user wishes to log a climb, it should take him/her no more than 2 minutes; that is, the UI for our logging form should be easily navigable and intuitive.

Button presses should feel responsive on user input (they should do something in a short amount of time).

A help page, found via hamburger menu, will explain the basic functions of the app to a new user.

## Reliability
Errors do not crash the application. Instead, a bug report is logged and the app continues to run as if the bug had not occurred. If this is not possible, the app will tell the user it has to shut down, and then do so gracefully; that is, it will not lock for 10 seconds and suddenly close after an error occurs.

## Perfomance
Submitting a log of a climb, as well as all other button presses, should take no more than 2 seconds to execute.

In the interest of not using much of the user's memory, logs will be stored in our database, and access to them (via stats page) won't take more than 3 to 4 seconds.

## Supportability
Users' bug reports are responded to within 48 hours.
Other issues that users may have, as well as suggestions or questions, are sent to the developers via email and are also responded to within 48 hours.