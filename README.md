# Leave Requests Robot

A UiPath robot built on the Robotic Enterprise Framework (REFramework). It decides each employee leave request, records every result as soon as it is known, and emails HR one summary per run.

## Business rules

| Condition | Status | NewBalance |
|---|---|---|
| `Days` is missing or not a number | Needs fixing: Days is missing | empty |
| `Days` is 0 or less | Needs fixing: Days must be greater than 0 | empty |
| `Days` is more than `Balance` | Rejected: not enough balance | unchanged |
| Otherwise | Approved | `Balance - Days` |

## How it works

1. **Initialization:** reads `Data\Config.json`, copies the input workbook to the results workbook and reads the requests once.
2. **Get Transaction Data:** takes one row per transaction and returns `Nothing` after the last row.
3. **Process:** decides the request and writes the result.
4. **End Process:** emails the results workbook with the number of requests per status.

## Error handling

- **Business exception** (wrong form): recorded as Needs fixing, not retried.
- **System exception** (unplanned error): retried once. If the retry fails, the request is marked Failed.
- **Two failed requests in a row:** the run stops and ends as failed.
- **Email cannot be sent:** the error is logged and the run ends as failed.

## Project structure

| Path | Purpose |
|---|---|
| `Main.xaml` | REFramework state machine |
| `Framework\` | REFramework workflows |
| `Workflows\DecideLeaveRequest.xaml` | Applies the business rules to one request |
| `Workflows\RecordResult.xaml` | Writes Status and NewBalance to the results workbook |
| `Workflows\SendSummaryEmail.xaml` | Counts the statuses and sends the summary email |
| `Data\Config.json` | File paths, email settings and retry limits |
| `Data\LeaveRequests.xlsx` | Input, sheet `Requests` |
| `Data\LeaveResults.xlsx` | Output, created by the robot |

## Setup

1. Open the project in UiPath Studio and restore the packages.
2. Connect Studio to Orchestrator.
3. Create a credential asset named `Email_Credential` in the `Shared` folder. Use the sender's email address as the username. For Gmail, use an app password.
4. In `Data\Config.json`, set `HR_Email` to the recipient's address.

No passwords are stored in the project.

## Run

Close the results workbook, then run `Main.xaml`.

With the supplied 12 requests, the expected result is **7 Approved, 3 Rejected, 2 Needs fixing, 0 Failed**.
