Ca# TODO 12 · Test Log and Reflection

Name: Pardillo, Angel Mhae D.                   Section: COM242                    Date: 12/04/26

Device or emulator used (name and API level): Pixel 8 Pro API 36.0

Does it have a map app? (yes / no / tested both): Yes

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it:

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila |It's working, and shows the actual page.|Pass|
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 |The app accepted it.|Pass|
| 3 | Blank title | (spaces), 40 | Error on title, stays on form |The space alone is not accepted|Pass|
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form |It's invalid and need to input whole number or 0.|Pass|
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form |The input no. of seats is invalid.|Pass|
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled |Shows the untitled event and unavailable seats.|Pass|
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open |It successfullly shows the map.|Pass|

Screenshots attached (file names): LabTest, Test 1, Test 2, Test 3, Test 4, Test 5, Test 6, Test 7

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?Camo
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> Opening the Event Details uses an explicit Intent because the app knmows exact activity that should receive the event information. And for opening the venue, the app specifies a map action and location. The receiver reads seats since Zero is valid seat count, and the -1 is the default that signals the seat data was missing.
