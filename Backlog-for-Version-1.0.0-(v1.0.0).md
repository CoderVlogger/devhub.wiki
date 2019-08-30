# Version 1.0.0

### EPIC: Links page

Goal:

- **AS** a User
- **WHEN** I open the web site on "/" page
- **THEN** I want to see list of the links

Breakdown:

- API endpoint to query a list of the links
- Worker to parse article links from the given list of the sources
- Worker to index parsed list of the links
- *Todo: List FE items*
- *Todo: List UI items*

### EPIC: Details page

Goal:

- **AS** a User
- **WHEN** I open the web site on "/" page
- **AND** Click on one of the links
- **THEN** I wan to see a preview of the link with details

Breakdown:

- API endpoint to get details information of the given link
- API endpoint to get the stats of the given link
- *Todo: List FE items*
- *Todo: List UI items*
