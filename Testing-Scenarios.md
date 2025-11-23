## Unit Testing

> [!NOTE]
> The goal of unit testing is to systematically confirm that the code behaves as expected.


See [Unit test project](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/tree/main/NRLObstacleReporting.UnitTests)

Note: Currently under development, asp-identity fucked them all

## User Testing

> [!NOTE]
> The goal of user testing is to test the application with relevant users and get their feed back
> on what works, doesn't work, and what needs improvement. We haven't been able to test the application in use with real pilots. However, we have 
> been able so show it and receive feedback during QnA's. Further we've also tested it with other students and professors.


## Security Testing

> [!NOTE]
> The goal of security testing the application is to make sure its properly secure from attacks such as XSS, sql injection, CSRF, Etc.

| Test                                                                                | Result  | Notes                       | How | 
| ------------------------------------------------------------------------------------|---------|-----------------------------| --- |
| Input fields are protected against Cross-site scripting | Success | Script is saved in Database | Use a xss payload such as `<script\x20type="text/javascript">javascript:alert(1);</script>` and paste it in all visible and hidden fields|
| Scripts are prevented from being saved in db, potentially exploiting html raw reads.| Fail| Implement regex function deny strings with script tag from being saved | Paste scripts in hidden and visible fields, and check if they're stored in database | 
| Server version is hidden | Success | currently on branch [security-csrf](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/tree/feat/security_csrf) | Check http headers for server version |
| CSP Policy allows own and selected scripts only | Success | currently on branch [security-csrf](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/tree/feat/security_csrf) | Check changing or adding a script without updating csp |
| Invalid or missing anti-forgery token throws HTTP 400 | Success |  | Remove or change anti-forgery token field and post |
| Docker container uses a defined user, to limit root access | Fail| | Use command `docker exec CONTAINERNAME whoami` in database and application container, and confirm output is NOT root | 
| Database uses a defined user, to limit root access | Fail | NOW ITS ACTUALLY DEFINED AS ROOT! | Use command `SELECT CURRENT_USER;` and confirm output is NOT root |
| Protection against SQL injection in HTTP POST and HTTP GET | Success | Scripts are saved in Database | Use script `'; DROP TABLE Obstacle; --` in input fields for posts. And put inside in query string for gets. Confirm that obstacle table still exists |

## Internal Tests

> [!NOTE]
> The goal of the internal tests in our case is to prompt a user building the application if there's something wrong with the database.

## Feature Testing

> [!NOTE]
> The goal of our feature testing is to make sure different features of the application behave as expected and intended.