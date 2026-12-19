# Ola Ride Booking Analytics Dashboard

An interactive Power BI course project that examines ride demand and booking outcomes. The report helps an operations team compare vehicle types, see where bookings are lost, and identify busy pickup areas and time slots for driver allocation planning.

[View the separate dashboard gallery](screenshots/Gallery.md)

## Dataset

The [Excel workbook](Ola_Booking_Data.xlsx) contains approximately 150,000 booking rows, including vehicle type, booking status, pickup and drop-off locations, payment method, booking value, distance, and ratings. This is an Ola-themed course dataset, not verified official Ola records. The row count is not necessarily the number of unique bookings.

## Report pages

| Page | What it shows |
| --- | --- |
| Home | Navigation to the five analysis pages. |
| Overview | Completed, cancelled, and incomplete booking shares, booking trends, top pickup and drop-off areas, and average ratings. |
| Vehicle | Booking volume, contribution, and monthly activity by vehicle type. |
| Revenue | Recorded booking value by month or quarter, vehicle type, and payment method. |
| Rider | Customer trends, payment preferences, and reasons rides were cancelled or left incomplete. |
| Location | Busy pickup areas, demand by weekday and time slot, and distance trends. |

## How to use the report

Select a vehicle in the Overview to see its booking outcomes. Then select the same vehicle on the Location page to see where and when demand is highest. Use those views together to identify where to investigate driver availability; they do not establish why individual bookings were lost.

The headline KPIs include completed bookings, lost bookings, recorded booking value, total distance, and average distance. Lost bookings are rides that did not complete. The report labels recorded booking value as **Revenue**; it does not confirm payment or measure profit.

## Tools and files

- **Power BI Desktop:** Power Query for data preparation, DAX measures for KPIs, and a data model linking vehicle types to icons.
- [Ola_Dashboard.zip](Ola_Dashboard.zip): Editable Power BI Project (PBIP), including the report and semantic model.
- [Ola_Booking_Data.xlsx](Ola_Booking_Data.xlsx): Source workbook.

## Open in Power BI Desktop

1. Download both the dashboard ZIP and the Excel workbook.
2. Extract the entire ZIP. Open `Ola_Dashboard.pbip` in Power BI Desktop and keep the report and semantic-model folders alongside it.
3. To refresh on another computer, go to **File > Options and settings > Data source settings**, select the Excel source, and choose **Change Source**. Point it to your copy of the workbook, then refresh.

GitHub hosts the files and screenshot gallery. Open the project in Power BI Desktop to use the interactive filters.
