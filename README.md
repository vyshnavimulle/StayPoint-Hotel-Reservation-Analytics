# 🏨 StayPoint Hospitality: Hotel Reservation Operations Analytics (Power BI)

An end-to-end Power BI project that turns raw hotel booking data into a six-page interactive dashboard for the Operations and Guest Experience teams of a hotel chain.

**Built with:** Power BI Desktop · Power Query · DAX · Data Modeling · Dashboard Design

\---

## 📌 Business Problem

StayPoint Hospitality runs 25 hotels across 12 Indian cities. Guests make bookings, and each booking becomes one or more stays handled by staff in specific rooms. The Operations team wanted clear answers to five questions:

1. Where and how are bookings coming in?
2. How do guests use the reservation service?
3. How well are stays completed?
4. How are staff and rooms performing?
5. Why do some bookings fail to become completed stays?

## 🎯 Project Goal

Move from raw files to business decisions: clean the data, build a data model, define KPIs, write DAX measures, design interactive dashboards, and communicate insights and recommendations in plain language.

## 🗂️ Dataset

Six CSV tables provided as part of the course (not included in this repository).

|Table|Rows|What it holds|
|-|-|-|
|guests|350|Guest type (Individual/Corporate), loyalty tier, city|
|hotels|25|Hotel name, city, star rating, rooms|
|rooms|600|Room type, price per night, active flag|
|bookings|2,800|Booking date, channel, nights booked, amount|
|stays|3,200|Stay status, nights stayed, service requests, duration|
|staff|70|Department, rating, active flag|

## 🧹 Data Preparation (Power Query)

* Checked every table for blanks, duplicates and inconsistent text (casing and spaces) using Column Quality, Distribution and Profile.
* Trimmed and cleaned text columns and set correct data types.
* Fixed mixed date formats (dd-MM-yyyy text) using the UK locale.
* Found that the loyalty tier "None" is a real category, and renamed it "No Tier".
* Found that two hotel names repeat, and added a unique hotel label so charts do not merge them.
* Confirmed that `stays` has repeated booking IDs on purpose (one booking can have more than one stay) and kept them.
* Every step is visible in the Applied Steps pane (see `images/AppliedSteps\_guests.png`).

## 🔗 Data Model

* Built a custom `date\_table` with DAX (2024 to 2026), marked as the date table.
* One-to-many relationships with single-direction filters:
`hotels → bookings`, `guests → bookings`, `bookings → stays`, `rooms → stays`, `staff → stays`, `date\_table → bookings (booking date, active)`.
* Two inactive relationships (`date\_table → stays` on check-in date, `hotels → rooms`) to avoid ambiguous paths. The check-in date relationship is used in measures with `USERELATIONSHIP`.
* See `images/Model\_View.png`.

## 📐 KPIs and DAX

**43 measures** organized in 5 display folders, plus calculated columns for grouping (`Outcome Group`, `Service Level`, `Booking Length Band`, `Hotel City`, `Hotel Short`).

|Folder|Examples|
|-|-|
|1 Booking Demand|Total Bookings, Total Revenue, Avg Booking Value, Bookings MoM %|
|2 Guest Behaviour|Active Guests, Bookings per Guest, Revenue per Guest, Corporate Revenue Share|
|3 Stay Performance|Total Stays, Completion Rate, Cancellation Rate, No-Show Rate, Avg Nights per Completed Stay, Bookings Without Stay|
|4 Staff and Room|Active Staff, Stays per Staff, Avg Staff Rating, Rooms Used, Stays per Room|
|5 Problems|Problem Stays, Problem Rate, High Service Share|

## 📊 Dashboard Pages

|#|Page|Preview|
|-|-|-|
|1|Booking Demand|!\[Booking Demand](images/01\_booking\_demand.png)|
|2|Guest Behaviour|!\[Guest Behaviour](images/02\_guest\_behaviour.png)|
|3|Stay Performance|!\[Stay Performance](images/03\_stay\_performance.png)|
|4|Staff and Room Performance|!\[Staff and Room](images/04\_staff\_and\_room.png)|
|5|Booking and Stay Problems|!\[Problems](images/05\_booking\_and\_stay\_problems.png)|
|6|Executive Summary|!\[Executive Summary](images/06\_executive\_summary.png)|

Every page has slicers (year, channel, city and others), KPI cards, five charts and a short written insight.

## 🔍 Key Insights

**Demand**

* 2,800 bookings worth ₹4.58 crore, averaging ₹16,365 per booking.
* Website (35%) and Mobile App (31%) bring two-thirds of all bookings; Phone is only 8%.
* Suites earn the most per booking (about ₹27,500 vs ₹10,800 for Standard).
* Long stays (7+ nights) are 11% of bookings but 28% of revenue.

**Guests**

* 339 active guests, 8.26 bookings each. Corporate guests make 32% of bookings and 31.5% of revenue.
* The top 10 guests bring about 16% of revenue.
* Platinum guests book most often (9.1 per guest), and guests with no tier make 43% of bookings.

**Stays**

* Only 66.2% of stays are completed: 15% cancelled, 16.9% no-shows, 2% in progress.
* Completion ranges from about 76% (Chandigarh Residency) to 60% (Indore Plaza) and has stayed near 66% since 2024.

**Staff and rooms**

* Workload is fairly even: 30 to 59 stays per staff member (average 45.7).
* 596 of 600 rooms were used, about 5 stays per room, with similar completion across room types.
* Data check: 7 inactive staff still appear on 323 stays.

**Problems**

* One in three stays (31.9%) fails: 480 cancelled and 542 no-shows.
* Mobile App has the most problem stays (345) and the highest rate (34%).
* Kochi Palace (39%), Indore Plaza (38%) and Ahmedabad Plaza (38%) have the highest problem rates.
* Problem stays have no service requests, and stays with 3+ requests are 99.5% completed.

## ✅ Recommendations

1. **Cut no-shows and cancellations:** send booking reminders and take a small deposit or use a flexible cancellation policy.
2. **Review the weakest hotels first:** Kochi Palace, Indore Plaza and Ahmedabad Plaza. Kochi Palace is a top-3 earner, so fixing it protects real revenue.
3. **Learn from the best:** share what Chandigarh Residency does differently.
4. **Grow what works:** keep investing in the Website and Mobile App, and promote Suites and long stays.
5. **Build loyalty:** 43% of bookings come from guests with no tier, so encourage sign-ups, and look at corporate partnerships.
6. **Fix the data:** inactive staff and rooms should not appear on stays.

## 🏁 Conclusion

Demand is healthy and spread evenly across hotels and cities. The biggest opportunity is not getting more bookings, but turning more of them into completed stays: one in three bookings is lost to cancellations and no-shows.

## 📁 Repository Contents

```
├── README.md
├── StayPoint\_Hotel\_Analytics.pbix      Power BI report (open with Power BI Desktop)
├── StayPoint\_Hotel\_Report.pdf          All 6 pages as a PDF
└── images/                             Page previews, model view, applied steps
```

## ▶️ How to Open

1. Install **Power BI Desktop** (free, from Microsoft).
2. Download `StayPoint\_Hotel\_Analytics.pbix` from this repository.
3. Open it. The data is stored inside the file, so you can explore every page and slicer.
4. To read without installing anything, open the PDF.

## 🧰 Skills Demonstrated

Data cleaning · Data modeling · Time intelligence · DAX measures and calculated columns · KPI design · Dashboard design and storytelling · Business insights

## 👤 Author

**\[Mulle Vyshnavi]**
🔗 LinkedIn: \[https://www.linkedin.com/in/vyshnavi-mulle]

