## Repository for U of U Course IS 6465 Web Based Applications

## Week 7 Peer Tutoring Hub 
Keep the Lab 4 HTML, CSS, includes, checkbox topics, radio time choices and existing validation tests. Add student name/email and persistent SQLite storage. The approved Week 6 database has only one topic column. This teaching version stores a JSON string in that TEXT column with reason and topics so both Lab 4 values survive without changing the ERD. The preferred_time column stores the Lab 4 values Morning, Afternoon or Evening (not a clock time).

This version uses PHP 7.0-compatible syntax. It requires the PDO SQLite and mbstring extensions.

Run in GitHub Codespaces
From this folder: mkdir -p database && sqlite3 database/tutoring.db < database/setup-database.sql

```bash
Run php -S 0.0.0.0:8000 php/router.php and open forwarded port 8000.
```

Visit / or /index.php; it opens the request form at /php/request-form.php. Use /php/requests.php to filter, view, edit, or cancel requests.
Run php tests/integration-tests.php in a separate terminal.
The Lab 4 validation checks remain in tests/validation-tests.php. Run them through the classroom server if desired.

### Classroom only: 

no login, per-request authorization, or CSRF tokens yet. Do not deploy publicly. Router blocks direct access to internal folders only when launched as shown; a production server must have a dedicated public document root and full access controls. No real student personal information should be used in this demo.

## Air Asia Rewards Gift Card Website

The HW4 secure PHP/SQLite project is in [air-asia/](air-asia/README.md).
It includes the application, populated database, validation tests, test
report and AI-use record. From this repository's Codespaces terminal:

```bash
Run php -S 0.0.0.0:8000 php/router.php and open forwarded port 8000.
```

## Contributing
This project welcomes contributions and suggestions. Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.microsoft.com.

When you submit a pull request, a CLA-bot will automatically determine whether you need to provide a CLA and decorate the PR appropriately (e.g., label, comment). Simply follow the instructions provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the Microsoft Open Source Code of Conduct. For more information see the Code of Conduct FAQ or contact opencode@microsoft.com with any additional questions or comments.
## License

Copyright © Microsoft Corporation All rights reserved.<br />
Licensed under the MIT License. See LICENSE in the project root for license information.
