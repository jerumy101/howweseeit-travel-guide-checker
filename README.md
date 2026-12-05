# HowWeSeeIt Travel Guide Checker

A new project from HowWeSeeIt, a two-person Midwest travel publication. This single-file tool flags itinerary details for human review before publication. An editor still needs to confirm business hours with the venue.

## Run it locally

1. Open [index.html](index.html) on GitHub, choose **Download raw file**, and open the saved HTML file in your browser. Everything runs offline.
2. Copy five columns from a spreadsheet in this order: **place name, street address, hours, source URL, date last checked**. Paste one tab-separated row per stop, without a header. Keep empty cells in place. Use a full HTTP or HTTPS URL and a date in YYYY-MM-DD format.
3. Select **Check itinerary**. Use the row numbers and reasons to correct the source sheet, then paste and check again. The checker tests URL format locally and never visits the sources.

## Try the fictional itinerary

Choose **Try sample itinerary** to load and check three invented stops. Sample dates are relative to the day you open the sample.

| Stop | Expected result |
| --- | --- |
| Willow Bend Print Shop | No flags. All five fields are present and the check date is today. |
| Copper Kettle Lunchroom | Needs review. Hours are missing. |
| Prairie Switch Depot | Needs review. Last checked 91 days ago. |

Exactly 90 days is within the review window. Future dates and impossible calendar dates also need review.

[MIT license](LICENSE)
