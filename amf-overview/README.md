# AMF Overview

Back-office app for AMF: wheel batch tracking, customers and lifetime value,
wheel-stand parts inventory, and employee hours and pay.

The live app runs as a Claude artifact, which stores its data:
https://claude.ai/artifact/KoHkPqhQ77MfaCQsi9vvMq

`index.html` is the full source. Opened outside Claude it shows the password
screen and then a notice that the data isn't available there, because the
database is provided by Claude.

## Pages

- **Overview**: wheels and job value in house, what's due, what's owed to
  employees, stands buildable, and a due board of every batch in house.
- **Batches**: check in wheels (count, dates in and due, work, value, paid),
  move them through Received, In progress, Ready and Picked up.
- **Customers**: lifetime value, batches, wheels and full job history.
- **Inventory**: parts on hand, stand models with their parts list, how many
  can be built and which part limits it; recording a build deducts parts.
- **Employees**: rate history, hours, lifetime earnings, payments and balance
  owed; access requests from employees.

## Who sees what

- **Owner / Editors** (share level Editor): everything.
- **Employees** (share level Contributor): only their own "My hours" page.
  They request access from the app, the owner approves and matches them to
  an employee record. They see their rate greyed out and can't change it;
  pay is always calculated from the owner's rate history.
- These limits are enforced by the database's access rules, not just hidden
  in the page.

## Password

The app asks for a password before showing anything. Only a SHA-256 hash is
in the source. This is a screen lock on top of Claude's sharing controls,
not real security on its own: anyone with the source can test guesses
against the hash, so the database rules and the Share menu are what actually
protect the data.
