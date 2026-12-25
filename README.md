# CBXIOS039 Calendar (iOS) - Test Suite

Test cases and automated smoke tests for the CBXIOS039 Calendar iOS app, written from the Figma design (light and dark mode).

## Contents

| Path | What it is |
|---|---|
| `CBXIOS039_Calendar_iOS_Test_Cases.xlsx` | 497 manual test cases across 47 modules, a Smoke Suite sheet (47 cases), 28 design issues, a device matrix and a summary that counts results by itself |
| `revyl-smoke/tests/` | 12 automated smoke tests for [Revyl](https://revyl.com) cloud iOS simulators |
| `revyl-smoke/modules/` | Shared setup module: fresh install to Home (onboarding, tracking prompt, paywall close, default view) |

## Workbook

- **Test Cases**: ID, module, design screen reference, scenario, type, priority (P1-P3), preconditions, steps, expected result.
- **Smoke Suite**: the 47 most important cases. Column *Run by* says which Revyl test covers each one, or why it stays manual.
- Fill in only the yellow columns (Status, Actual Result, Device / iOS / Build, Remarks). Status choices: Not Run, Pass, Fail, Blocked, N/A.

## Running the Revyl smoke tests

Needs an **iOS Simulator build** (zipped `.app`). A device `.ipa` or TestFlight build will not run on simulators.

```sh
revyl auth login
revyl app create --name "cbxios039-calendar ios" --platform ios
revyl build upload --file ./CBXIOS039Calendar.app.zip --app "cbxios039-calendar ios"
revyl module create calendar-onboarding-to-home --from-file revyl-smoke/modules/calendar-onboarding-to-home.yaml
revyl test validate revyl-smoke/tests/*.yaml
revyl test create smoke-01-onboarding --from-file revyl-smoke/tests/smoke-01-onboarding.yaml
# ...repeat for each test, then:
revyl test run smoke-01-onboarding
```

| Test | Covers |
|---|---|
| smoke-01-onboarding | Splash, tracking prompt, features, paywall, default view dialog, second launch |
| smoke-02-home-navigation | Month / Week / Day / Year, jump to date, bottom bar |
| smoke-03-create-event | Discard dialog, create event, open it from Home |
| smoke-04-smart-input-event | Natural-language title fills date, time and place |
| smoke-05-edit-delete-event | Edit title, delete with confirmation |
| smoke-06-reminder-and-agenda | Create reminder, Agenda filters and empty state |
| smoke-07-todo-flow | Create, complete, undo, swipe delete |
| smoke-08-search | Search results and no-results state |
| smoke-09-settings-theme | Dark and Light theme |
| smoke-10-weather | Location permission and weather screen |
| smoke-11-ai-assistant | AI draft and Add to calendar |
| smoke-12-paywall | Paywall from crown, plan switch, close (no purchase) |

Manual-only smoke cases: real sandbox purchase and restore, notification timing, offline mode, real calendar accounts, live ads.
