# Uber-Operational-Analytics-PowerBI-Dashboard

**Uber Operations & Revenue Dashboard** 
- A multi-page Power BI report I built to explore ride bookings, vehicle categories, revenue share, and why rides got cancelled.

---

# Description 
- I built this Power BI dashboard to track booking revenue, completed trips, vehicle performance, and cancellation reasons across different ride types. It helps break down what drives revenue and where trips drop off.

---

# 3. Tech Stack
- I put this project together using:
* 📊 **Power BI Desktop** – Built the multi-tab report (**Overview**, **Revenue**, **Vehicle's Info**, and **Riders Info**) using a custom layout, icons, and bookmarks.
* 📁 **Power Query** – Cleaned up raw booking data, handled blank cancellation reasons, and sorted out vehicle categories like e-Bike.
* 🧠 **DAX** – Wrote measures for booking value, completed rides, contribution percentage, distance metrics, and switching between Month and Quarter views.
* 📝 **Data Modeling** – Connected the main bookings table with a calendar and date parameter table so visuals filter together properly.
* 📁 **File Format** – `.pbix` / `.pbit` for the Power BI report and `.png` images for previewing the pages.

---

# 4. Data Source
* **Dataset:** Uber Ride booking data from **Kaggle** with trip details, vehicle types, booking statuses, distances, fares, ratings, and payment modes.
* **Data Prep:** Cleaned missing/blank values, checked status and category filters, and set up date fields for month and quarter comparisons.

---

# 5. Features / Highlights
* **Revenue & Overview:** Shows key numbers like total booking value, completed rides, and how each vehicle type contributes to revenue.
* **Month & Quarter Toggle:** Switch between monthly and quarterly views using slicers and buttons.
* **Vehicle Info:** Compares ride volume, distance, and ratings across vehicle categories.
* **Riders Info & Cancellations:** Looks at total and average trip distance, payment methods, and cancellation reasons such as *AC is not working*, *Change of plans*, and *Driver asked to cancel*.

---

# 6. Screenshots
[Uber Dashboard Overview] (https://github.com/RahulManne/Uber-Operational-Analytics-PowerBI-Dashboard/blob/main/Snapshot%20of%20Uber-Operations%20Dashboard.png)
