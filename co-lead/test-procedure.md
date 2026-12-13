# Test procedure: SpotCheck NUST (Team 03)

This file says what to test and what result each test should give. Run each test yourself, and record your results in a separate file, `testing/test-results.md`.

## A. Data checks (sample workbook)

Open the workbook CS117_Project_BESE17A_03_Sheet.xlsx in Google Sheets. Check that the Sheet you upload gives the same values.

| ID | Check | Expected result |
|---|---|---|
| D1 | The workbook has four tabs named Room, SpeedTest, FaultReport and Chart | Four tabs with these exact names |
| D2 | Room tab | 12 data rows |
| D3 | SpeedTest tab | 24 data rows |
| D4 | FaultReport tab | 12 data rows |
| D5 | Every room_id in SpeedTest exists in Room | True for all 24 rows |
| D6 | Every room_id in FaultReport exists in Room | True for all 12 rows |
| D7 | Chart tab, median for R01 | 30.3 |
| D8 | Chart tab, median for R05 (highest) | 60.4 |
| D9 | Chart tab, median for R06 (lowest) | 8.0 |
| D10 | Chart tab, fault reports for R03 | 6 |
| D11 | The chart has a title and axis titles | Visible in the Sheet |
| D12 | Change one SpeedTest download value for R01, then check the median | The median changes. Restore the original value afterwards. |

## B. User stories (on the prototype or in the design)

| ID | Story | How to check | Expected result |
|---|---|---|---|
| US1 | See recent speed tests for a room | Open Room details for a room with tests | Median speed for the last 30 days is shown |
| US2 | Run a speed test and submit the result | Follow Screens 05 and 06 | The result is shown and can be submitted |
| US3 | Report a fault with its room number | Follow Screens 07 and 08 | Room number and issue type are recorded |
| US4 | See the most-reported locations in one list | Open the IT dashboard (Screen 10) | Locations are listed by report count |
| US5 | See the median speed for each location over time | Open Location analysis (Screen 11) | Median history is shown for each period |

## C. Flowchart rules

| ID | Rule | How to check | Expected result |
|---|---|---|---|
| F1 | No tests in the last 30 days | Open a room with no tests | "No data" is shown, and the student is offered a test |
| F2 | Tests exist | Open a room with tests, such as R05 | The median speed is shown |
| F3 | Duplicate fault within 24 hours | Report a fault for a room that already has one from the last 24 hours | "Already logged" is shown, and the count goes up by one |
| F4 | New fault | Report a fault for a room with no report in the last 24 hours | A new report is created with status Open, and IT staff are notified |

## D. Privacy checks

| ID | Check | Expected result |
|---|---|---|
| P1 | The speed-test submission | Asks for no name and no CMS ID |
| P2 | The fault report | Asks for no name and no CMS ID |
| P3 | The IT staff view | Shows how access is restricted. If the prototype does not show this, record that it is missing. |
