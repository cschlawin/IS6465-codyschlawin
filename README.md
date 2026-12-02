## Peer Tutoring Hub for U of U Course IS 6465 Web Based Applications

Keep the Lab 4 HTML, CSS, includes, checkbox topics, radio time choices and existing validation tests. 

Add student name/email and persistent SQLite storage. 

This teaching version stores a JSON string in that TEXT column with reason and topics so both Lab 4 values survive without changing the ERD. 

The preferred_time column stores the Lab 4 values Morning, Afternoon or Evening (not a clock time).

This version uses PHP 7.0-compatible syntax. 

It requires the PDO SQLite and mbstring extensions.

Run in GitHub Codespaces

From this folder: mkdir -p database && sqlite3 database/tutoring.db < database/setup-database.sql

No real student personal information should be used in this demo.

## Air Asia Rewards Gift Card Website

The HW4 secure PHP/SQLite project is in [air-asia/](air-asia/README.md).
It includes the application, populated database, validation tests, test
report and AI-use record. From this repository's Codespaces terminal:

```bash
Run php -S 0.0.0.0:8000 php/router.php and open forwarded port 8000.
```


## License

Copyright © Microsoft Corporation All rights reserved.<br />
Licensed under the MIT License. See LICENSE in the project root for license information.
