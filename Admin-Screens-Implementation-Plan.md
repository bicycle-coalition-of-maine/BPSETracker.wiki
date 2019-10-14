# Admin Screens Implementation Plan
## Database Implementation
**Timeframe:** Last 2 weeks of October (10/21 - 11/1)

**Tasks:**
* BCM personnel will create a MySQL database called "EventReporting" on BCM site. Placement and security to be determined by BCM technical team.
* Erik will deliver current data in spreadsheet form to John.
* John will deliver current data back to BCM as MySQL scripts to create and populate the database tables.

## Screen Implementation
**Timeframe:** Last 2 weeks of October (10/21 - 11/1)

**Tasks:**
* John and BCM personnel will jointly determine security needed to set up the admin website.
* John will add login security to code if necessary.
* BCM personnel will set up the admin website per security agreement.
* John will deliver code to BCM personnel, or upload it to the site himself if privilege is granted.
* John or BCM will configure the database connection string in the code to attach to the MySQL database.

## Testing
**Timeframe:** November and December

**Tasks:**
* BCM will "play with" the screens to discover bugs, misfeatures, additional needs, and "nice to have" requests to report to John.
* John will respond promptly to bug reports, misfeatures, and additional needs, possibly adding them to the GitHub [Issue list](https://github.com/bicycle-coalition-of-maine/BPSETracker/issues) if they are not a quick fix. Code updates will be uploaded as needed. "Nice to have" features will be added to the Issues list and addressed as time permits.
* During this time, John will also upload all initial screen code to the BCM GitHub repository, then use it to version-control updates during the testing phase.

**Decision:** If the testing generates a lot of fake test data, we can consider clearing out and repopulating the database at the end of the testing period (~January 2020) with the initial data, so that all of the test data is deleted. However, this would require that any corrections that were found to be necessary, as well as new data that came in during the test period, would need to be noted separated and reapplied after the second refresh. The alternative would be to not have a second refresh, and just make sure that all test data generated gets deleted before the system goes live.