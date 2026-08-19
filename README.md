# Beterna SSIS – Hotel Properties

SSIS integration for importing hotel properties from Excel into Microsoft Dataverse.

The package:

- upserts Property records using the external Property ID alternate key;
- keeps imported records active;
- deactivates active Dataverse properties that are no longer present in Excel;
- redirects upsert failures to a CSV error log.

## Contents

- `HotelProperties.SSIS.sln` – Visual Studio solution.
- `HotelProperties.SSIS/Package.dtsx` – SSIS package.
- `data/CRM_4 - Properties.xlsx` – source data.

Runtime credentials, OAuth tokens, generated logs and build outputs are not committed.
