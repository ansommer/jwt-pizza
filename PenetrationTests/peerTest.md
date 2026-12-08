| Self Attack 1 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | Burpsuite brute force attack. Empty password was able to log in |
| Images | ![Brute force attack](bruteForce.jpg) |
| Corrections | Reject empty passwords |

| Self Attack 2 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Injection |
| Severity | 1 |
| Description | SQL Injection into update user input. Successfully changed the SQL query but did not successfully execute multiple queries |
| Images | ![SQL injection](SqlInjection.jpg) |
| Corrections | User parameterized queries |

| Self Attack 3 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Mishandled Exceptions |
| Severity | 1 |
| Description | Logged in with incorrect information to produce 404 error. Able to see stack field and internal source |
| Images | ![Mishandled exception](Exception.jpg) |
| Corrections | Only send sensitive error info to the server logs |

| Self Attack 4 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Security Misconfiguration |
| Severity | 3 |
| Description | Logged into admin with password 'admin'. Could have deleted users, franchises, changed the admin password, etc. |
| Images | ![Admin](Admin.jpg) |
| Corrections | Don't seed the database with the admin password as 'admin' / don't have the admin password be 'admin' |

| Self Attack 5 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.ansommer.click |
| Classification | Broken Access Control |
| Severity | 3 |
| Description | Able to modify the price of a pizza and order it for 0 bitcoin |
| Images | ![Free pizza](PriceAlteration.jpg) |
| Corrections | Look up the price from the menu so changing the request can't change it |

-------------------------------------------------------------------

| Peer Attack 1 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Tried to access admin/dashboard routes through url. Unsuccessful |
| Images | ![Admin route](noRouteWithoutAuthorization.jpg) ![Franchise route](noFranchiseDashboardWithoutAuthorization.jpg)|
| Corrections | NA |

| Peer Attack 2 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Injection |
| Severity | 0 |
| Description | SQL Injection into update user input. Unsuccessful |
| Images | ![Failed SQL injectiong](noSQLInjection.jpg) |
| Corrections | NA |

| Peer Attack 3 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Security Misconfiguration/Identification and Authentication Failures |
| Severity | 0 |
| Description | Tried brute force attack to figure out admin email or accepted passwords. Unsuccessful |
| Images | ![Failed brute force](bruteForceAttack.jpg) ![Failed brute forcec 2](noBlankPassword.jpg) |
| Corrections | NA |

| Peer Attack 4 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Tried to modify the request to change the pizza price to 0. Unsuccessful |
| Images | ![Failed free pizza](noFreePizza) |
| Corrections | NA |

| Peer Attack 5 |  |
| --- | --- |
| Date | December 7th, 2026 |
| Target | pizza.byucanadian.click |
| Classification | Software and Data Integrity Failure |
| Severity | 2 |
| Description | Able to find jwt-pizza-service repository and see code history, dependencies, pipelines, etc |
| Images | !(github account)[githubAccount.jpg] |
| Corrections | Make the repository private or limit access |
