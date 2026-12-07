# StageVerse: Live Event Ticketing & Smart Seat Allocation Console
**Team Members:** Goushiya Bee, Vaishnavi (`hkvaishnavi44`), Basavaraj (`basavarajbasu`), Omkar (`gurramomkari`)  
**Platform:** Salesforce Lightning Platform (Developer Edition)  
**GitHub Repository:** https://github.com/goushiyabee2006-cyber/stageverse--live-eve_6b0ec2b3b4f5df50a9d3a8d3_1796625470

---

## 1. Executive Summary & Project Overview
StageVerse is an enterprise live-event ticketing and seat-allocation solution built on the Salesforce Lightning Platform. It enables Event Managers and Box Office Executives to configure venues, schedule live events, generate tiered seat inventories, execute real-time seat reservations with concurrency protection, send automated booking confirmations, and monitor live ticket revenue.

---

## 2. Architecture Decisions
1. **Concurrency & Double-Booking Prevention (Apex Row-Locking):**
   - `SeatBookingController.bookSeats()` uses SOQL `FOR UPDATE` row-level locking combined with `Database.setSavepoint()` and `Database.rollback(sp)` to prevent race conditions when multiple box office agents attempt to book the same seat simultaneously.
2. **Declarative vs. Programmatic Separation:**
   - **Programmatic (LWC + Apex):** Real-time interactive seat map rendering (`stageVerseSeatMap`), dynamic cart calculation, and atomic multi-object DML transactions (`Ticket_Booking__c`, `Booking_Seat__c`, `Seat__c` status updates).
   - **Declarative (Record-Triggered Flow):** Asynchronous post-booking email confirmation (`StageVerse Ticket Confirmation Email`) triggered when a `Ticket_Booking__c` record is created with `Booking_Status__c = 'Confirmed'`.
3. **Security & Access Control:**
   - Configured role hierarchy, custom profiles/permission sets for **Box Office Executive** and **Event Manager**, and `with sharing` enforcement on `SeatBookingController` to respect organization-wide sharing rules.

---

## 3. Data Model & Entity Relationships
The application uses five custom objects modeled in Salesforce Schema Builder:

1. **`Venue__c` (Venue):** Stores venue metadata (`Name`, `Location__c`, `Total_Capacity__c`).
2. **`Event__c` (Event):** Child of `Venue__c` (Lookup). Tracks `Event_Date__c`, `Status__c` (`Scheduled`, `Live`, `Completed`), `Total_Seats__c`, `Booked_Seats__c`, and `Total_Revenue__c`.
3. **`Seat__c` (Seat):** Child of `Event__c` (Master-Detail). Stores `Row__c`, `Seat_Number__c`, `Category__c` (`VIP`, `Premium`, `Standard`), `Price__c`, and `Status__c` (`Available`, `Booked`).
4. **`Ticket_Booking__c` (Ticket Booking):** Child of `Event__c` (Lookup). Tracks `Customer_Name__c`, `Customer_Email__c`, `Total_Amount__c`, `Seats_Count__c`, and `Booking_Status__c`.
5. **`Booking_Seat__c` (Booking Seat - Junction Object):** Links `Ticket_Booking__c` (Master-Detail) and `Seat__c` (Lookup) to support multi-seat group bookings in a single transaction.

---

## 4. Automation, Code Quality & Analytics
- **Apex Controller (`SeatBookingController.cls`):** Exposes `@AuraEnabled(cacheable=true)` methods (`getUpcomingEvents`, `getSeatsForEvent`) and transactional booking (`bookSeats`).
- **Apex Test Suite (`SeatBookingControllerTest.cls`):** Achieves **97% code coverage (37/38 lines)** using `@testSetup` data factories and `System.assertEquals` assertions covering event retrieval, seat mapping, successful bookings, and double-booking exception handling.
- **Record-Triggered Flow (`StageVerse Ticket Confirmation Email`):** Automatically dispatches booking confirmation details to `Customer_Email__c` upon confirmed booking creation.
- **Executive Analytics Dashboard (`StageVerse Executive Console`):** Visualizes total revenue by event, seat occupancy breakdown (Booked vs. Available), and category-wise ticket sales.

---

## 5. User Guide (Box Office & Event Manager Workflow)
1. **Launch App:** Open the App Launcher (9-dot menu) and select **StageVerse**.
2. **Configure Venue & Event (Event Manager):** Create a `Venue__c` record, schedule an `Event__c` (`Status__c = 'Scheduled'`), and populate `Seat__c` records across VIP, Premium, and Standard tiers.
3. **Book Tickets (Box Office Executive):**
   - Navigate to the **Ticketing Console** tab.
   - Select an active event from the **Select Live Event** dropdown in **StageVerse Live Seat Map**.
   - Click available seats (color-coded by tier: VIP, Premium, Standard) to add them to **Ticket Checkout & Summary**.
   - Enter Customer Name and Email, then click **Confirm Booking**.
   - Verify the green **Tickets Confirmed!** toast notification and updated seat status (`Booked`).
4. **Monitor Performance:** Open the **Dashboards** tab to view real-time revenue and occupancy metrics on the **StageVerse Executive Console**.