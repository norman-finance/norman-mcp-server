---
name: driving-logbook
description: Keep the driving logbook (Fahrtenbuch) of a German company car. Germany only. Use when the user wants to record a business, commute or private trip, asks for a mileage log or Fahrtenbuch, mentions Firmenwagen, Dienstwagen or Kilometerstand, wants to correct a trip, or needs the logbook as a PDF for the tax office.
version: 1.0.0
metadata:
  openclaw:
    emoji: "🚗"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Only for a company in Germany. The page is in no menu or tab of the web app, so give the user its link: `openInNorman` in the result of `get_driving_logbook`. They can also type "driving logbook" into the web app's search, or open All features in the mobile app's menu.

## Recording a trip

1. Call `get_driving_logbook` without arguments for the cars. No car yet: ask for the model, licence plate, the day the logbook starts and the odometer on that day, then `save_logbook_car`.
2. A business trip needs the date, the odometer before and after, the destination with its address, the purpose and the client or partner visited. A commute or private trip needs only the date and the odometer.
3. Ask for what is missing. Never estimate a reading, invent a trip or spread kilometres over days: a reconstructed logbook can be refused by the tax office.
4. Read the trip back, then call `add_logbook_trip`. A saved trip is locked.

## Corrections and gaps

- `correct_logbook_trip` with only the changed fields and a reason. `remove_logbook_trip` for a trip entered twice; it needs the user's yes. The earlier version stays visible in both cases.
- `gaps` are kilometres between two readings without a trip. Ask the driver what they were.

## Handing it over

`get_driving_logbook_file` with the car and the period gives the PDF. It shows when each trip was recorded, so trips should be entered soon after driving.

## Limits

Norman does not promise that the tax office accepts a logbook, does not track locations, does not compare it with the 1 % rule and does not book the private use of the car.
