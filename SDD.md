# FSKTM Lab Equipment Reservation and Maintenance System (eLabRent)
## Software Design Document (SDD) — Living Version

| Item | Details |
|---|---|
| Course | BIK20303 Software Design |
| Semester | I 2026/2027 |
| Section | 2 |
| Group | S2_Project Group 8 |
| Lecturer | Dr. Nur Liyana Binti Sulaiman |
| Baseline | Approved Baseline Project #2 (FSKTM, 2026) |

| No. | Name | Matric |
|---|---|---|
| 1 | Md Jowel | AI250004 |
| 2 | Anas Awsan Abdulrazzaq Musaed Sallam | AI250036 |
| 3 | Ahmed Nashwan Ahmed Al-Maswary | AI250001 |
| 4 | Dipto Howlader | AI250002 |

> This file is the **living** version of our SDD. The submitted PDF reports are kept unchanged in [`archive/`](archive/).
> Upgraded features are marked with `*` throughout the document.

---

## Table of Contents

1. [Introduction](#10-introduction)
2. [System Overview](#20-system-overview)
3. [System Architecture](#30-system-architecture)
4. [Data Design](#40-data-design)
5. [Component Design](#50-component-design) — includes **5.6 PDL Specifications (Chapter 9.1)**
6. [Human Interface Design](#60-human-interface-design)
7. [Requirements Matrix](#70-requirements-matrix)
8. [Appendices](#80-appendices)
9. [Reference Material](#reference-material)

---

## 1.0 Introduction

### 1.1 Purpose
This document is the Software Design Document for the eLabRent system. It transforms the Input, Process, Output (IPO) model described in the Project Proposal into the design of the eLabRent system. It has Sections 1.0 to 8.0: Introduction, System Overview, System Architecture, Data Design, Component Design, Human Interface Design, Requirements Matrix and Appendices.

### 1.2 Scope
eLabRent is an online platform for FSKTM students to book lab equipment, authorize the booking, collect the equipment, return the equipment, and report defects. The objectives are:

- only trained students can make a booking, and multiple bookings for the same item are not allowed;
- all bookings are authorized twice (first by the supervisor, then by the lab technician or administrator);
- the system records the status of every item and calculates fines for overdue returns;
- defects are recorded, and a faulty item can only be booked after repair.

The two upgraded functions are:

- **Upgrade 1: Smart Locker Key Release\*.** The student scans their QR pass at the locker and the key is released if the booking is valid.
- **Upgrade 2: Predictive Maintenance Alert\*.** The system generates a risk score for each item based on usage hours and defects, and alerts the technician when the score is high.

**Table 1. What each upgraded feature changes**

| Design layer | Upgrade 1: Smart locker | Upgrade 2: Predictive maintenance |
|---|---|---|
| Data design | New tables Locker and KeyReleaseLog | New tables UsageLog and MaintenanceAlert |
| Behavioral design | Sequence diagram (Figure 5) and locker state diagram (Figure 8) | Sequence diagram (Figure 6) and new state Maintenance Due in the equipment state diagram (Figure 7) |
| Component design | Pseudocode for the key release check (Section 5.4) | Pseudocode for the risk score (Section 5.5) |

### 1.3 Overview
Section 2.0 describes what the system is intended to do and our assumptions. Section 3.0 contains the architecture: subsystems (3.1), class, sequence and state diagrams (3.2) and rationale (3.3). Section 4.0 contains the data design: the ERD (4.1) and the data dictionary (4.2). Section 5.0 contains the pseudocode of the main operations and the formal PDL specifications. Section 6.0 contains the screens. Section 7.0 links each function to its design. Section 8.0 contains the appendices.

---

## 2.0 System Overview

### 2.1 Background and Problem
Lab equipment is shared by many students. With booking through paper or chat, two students may book the same equipment, an untrained student may book any equipment, late returns are not tracked, faulty equipment is not reported properly, and there is no record of fines. eLabRent covers all of these aspects.

### 2.2 System Functionality and Context
The software runs in a web browser. The locker has its own display screen and QR scanner. There are four kinds of users: **students** (book, collect, return, report faults), **supervisors** (approval level one), **lab technicians** (approval level two, lockers, repairs, alerts) and **administrators** (accounts, equipment, reports).

Function codes follow the Project Proposal: P1 eligibility validation, P2 multi-level approval, P3 equipment status tracking, P4 book-return/fine calculation, P5 maintenance, P6 reporting, P7 smart locker key release\* and P8 predictive risk score\*.

### 2.3 Assumptions and Missing Data

**Table 2. Assumptions made because information is missing**

| Missing information | Our assumption | How to check |
|---|---|---|
| Fine rate | RM2.00 per hour, as in our proposal. Fixed in this version | Ask the lab coordinator |
| Booking rules | Slots start on the hour inside lab hours, and one booking is at most 4 hours | Check the lab rules; ask a technician |
| Locker hardware | One locker for each item. The locker controller accepts a release command. We use a simulator in the prototype | Ask the faculty IT office |
| QR pass time | The pass opens the locker from 15 minutes before the start time until the end time | Try it with the technicians |
| Risk settings | Weights 60 and 40, 3 failures in 90 days and alert at 70, as in the proposal. One service interval for all items. Risk level is High (70 to 89) or Critical (90 to 100) | Equipment manuals; ask a technician |
| When the risk is checked | After each return and once a day, for Available items only. An item that is Maintenance Due cannot be booked | Ask a technician |
| Login, email and fine payment | Login and email use existing university services and are not designed here. Staff mark a fine as Paid after the student pays at the counter | Ask the IT office and the lab coordinator |

---

## 3.0 System Architecture

### 3.1 Architectural Design
eLabRent has three tiers. The **presentation tier** is the users' web pages and the locker screen. The **application tier** has seven subsystems. The **data tier** is one database used by the subsystems. A subsystem calls another when needed and waits for the answer (Figure 1). The two upgrades are subsystems SS6 and SS7.

![Figure 1. Package diagram](docs/figures/Figure_01_System_Architecture_Original.png)

*Figure 1. Package diagram: the three tiers and the seven subsystems; a dashed arrow means "uses".*

**Table 3. Subsystems**

| ID | Subsystem | What it does | Uses |
|---|---|---|---|
| SS1 | Booking & Eligibility | Catalog search, checks account, certificate and slot, saves the booking (P1) | – |
| SS2 | Approval | Two approval levels, saves decisions, makes the PDF with the QR pass (P2) | SS1, SS3, SS5 |
| SS3 | Equipment & Maintenance | Equipment records and states, fault logs, repair checklist (P3, P5) | SS5 |
| SS4 | Return & Fine | Barcode return, late check, fine (P4) | SS1, SS3, SS5 |
| SS5 | Report & Notification | Monthly reports (P6) and messages to users | – |
| SS6\* | Smart Locker | Checks the QR token, releases the key, saves the key release log (P7) | SS1, SS3, SS5 |
| SS7\* | Predictive Maintenance | Usage log, risk score and maintenance alerts (P8) | SS3, SS5 |

There are no cycles in the dependencies, and the baseline subsystems (SS1–SS5) never use the upgrades, so the system still works without SS6 and SS7.

### 3.2 Decomposition Description
Class diagrams show the design structure, sequence diagrams show how components collaborate in three scenarios, and state diagrams show the states of equipment and lockers. In class diagrams, `+` is public, `-` is private and `#` is protected.

#### 3.2.1 Class diagrams
Student and Staff are types of User. One Student makes several Bookings, and each Booking has Approvals of level 1 (Supervisor) and level 2 (Lab Technician/Admin). Staff has the attribute `role`. A Student holds Safety Certificates, and a booking is accepted only when one of them is valid.

![Figure 2. Class diagram: users, booking and approval](docs/figures/Figure_02_Users_Booking_Approval_Original.png)

*Figure 2. Class diagram: users, booking and approval.*

An Equipment item may be booked several times, has several FaultLogs, MaintenanceAlerts and UsageLogs, and has at most one Locker\*. A Locker has many KeyReleaseLogs (one per QR scan). A return produces at most one ReturnFine. The upgraded entities are Locker, KeyReleaseLog, UsageLog and MaintenanceAlert.

![Figure 3. Class diagram: equipment, return and the upgraded features](docs/figures/Figure_03_Equipment_Return_Upgrades_Original.png)

*Figure 3. Class diagram: equipment, return and the upgraded features.*

#### 3.2.2 Sequence diagrams
**Booking and approval (Figure 4).** The student submits a request. SS1 verifies the account, the safety certificate and the slot. If all checks pass, the booking is saved as Pending and SS2 starts the approval. After approval by the supervisor and the technician, the booking is Approved, the equipment is Reserved, and the student receives a PDF with the QR pass. If any check fails, the student receives an error message with the reason.

![Figure 4. Sequence diagram: booking and approval](docs/figures/Figure_04_Booking_Approval_Original.png)

*Figure 4. Sequence diagram: booking and approval.*

**QR key release (Figure 5).** The locker screen passes the QR token to SS6. SS6 retrieves the booking and checks that the booking is approved, the time is inside the access window, and the locker is the one assigned to the booked item. If all are fine, the key is released. All scans are logged in KeyReleaseLog.

![Figure 5. Sequence diagram: QR key release](docs/figures/Figure_05_QR_Key_Release_Original.png)

*Figure 5. Sequence diagram: QR key release at the smart locker\*.*

**Maintenance alert (Figure 6).** A timer starts SS7 after each return and once a day. For each Available item, SS7 reads the usage hours and the number of failures and calculates the risk score. If the score is 70 or more, a MaintenanceAlert is saved, the item state is set to Maintenance Due, and the alert is shown on the technician's dashboard.

![Figure 6. Sequence diagram: risk score and maintenance alert](docs/figures/Figure_06_Predictive_Maintenance_Alert_Original.png)

*Figure 6. Sequence diagram: risk score and maintenance alert\*.*

#### 3.2.3 State diagrams
**Equipment (Figure 7).** An item starts as Available. It becomes Reserved when a booking is approved and Available again when returned in good condition. When a fault is logged it becomes Under Repair, then Available after repair, or Retired if it cannot be repaired. The upgrade adds **Maintenance Due\***: an Available item moves to it when its risk score reaches 70, and moves to Under Repair when the service starts.

![Figure 7. State diagram: equipment](docs/figures/Figure_07_Equipment_Lifecycle_Original.png)

*Figure 7. State diagram: equipment.*

**Locker (Figure 8).** A locker starts as Locked. A valid QR scan releases the key (Released). When the equipment is returned the locker becomes Returned, and Locked again when the key is put back. An invalid scan keeps it Locked and is logged. A lock error moves it to Fault until a technician resets it.

![Figure 8. State diagram: smart locker](docs/figures/Figure_08_Smart_Locker_Lifecycle_Original.png)

*Figure 8. State diagram: smart locker\*.*

### 3.3 Design Rationale
We chose a layered design with direct calls between subsystems and a shared database, evaluated with the three criteria of Budgen (2003):

- **Coupling.** Subsystems communicate through a few operations with simple parameters (such as ids). The weakest point is the shared database; we reduce this by letting one subsystem write to one table only.
- **Cohesion.** Every subsystem has one responsibility described in one sentence (Table 3). Notification is in one subsystem, so message code is not duplicated.
- **Information hiding.** Rules that may change are kept in one place: equipment states in SS3, fines in SS4, the risk score in SS7 and the locker controller configuration in SS6.

Alternatives considered: pipe-and-filter suits data streams, not approval processes; letting every web page use the database directly would put business rules in pages and increase coupling; microservices are too large for a four-member group and one lab. The cost of our decision is a single point of failure: one database.

---

## 4.0 Data Design

### 4.1 Data Description
Data is kept in a relational database with 13 tables, matching the data entities of the Project Proposal (Figure 9). The upgrades add Locker, KeyReleaseLog, UsageLog and MaintenanceAlert. Notification has no foreign key because UserID can be a matric number or a staff ID. The availability check and the slot booking are done in a single database transaction.

![Figure 9. Entity-relationship diagram](docs/figures/Figure_09_Entity_Relationship_Diagram_Original.png)

*Figure 9. Entity-relationship diagram of eLabRent.*

### 4.2 Data Dictionary
Entities are in alphabetical order. `*` marks a table added by an upgraded feature.

**Table 4. Data dictionary: entities and attributes**

| Entity | Attribute | Data type | Description |
|---|---|---|---|
| Approval | ApprovalID (PK) | INT | Number of the decision |
| | BookingID (FK) | INT | Booking being reviewed |
| | ApproverID (FK) | VARCHAR(10) | Staff who decided |
| | Level | TINYINT | 1 = supervisor, 2 = technician or admin |
| | Decision | VARCHAR(10) | Approved or Rejected |
| | DateTime | DATETIME | When it was decided |
| | Remarks | VARCHAR(255) | Comment of the approver |
| Booking | BookingID (PK) | INT | Booking number |
| | MatricNo (FK) | VARCHAR(10) | Student who booked |
| | EquipmentID (FK) | VARCHAR(10) | Item booked |
| | Date | DATE | Day of use |
| | StartTime | TIME | Start of the slot |
| | EndTime | TIME | End of the slot, also the return time |
| | Status | VARCHAR(10) | Pending, Approved or Rejected |
| | QRToken | CHAR(36) | Random token in the QR pass |
| Equipment | EquipmentID (PK) | VARCHAR(10) | Equipment code |
| | Name | VARCHAR(100) | Equipment name |
| | Barcode | VARCHAR(30) | Barcode scanned at return |
| | Category | VARCHAR(50) | Type of equipment |
| | State | VARCHAR(20) | Available, Reserved, Under Repair, Maintenance Due\* or Retired |
| | LastServiceDate | DATE | Date of the last service. For a new item, the purchase date, so it is never empty |
| FaultLog | FaultID (PK) | INT | Fault number |
| | EquipmentID (FK) | VARCHAR(10) | Item with the fault |
| | TechnicianID (FK) | VARCHAR(10) | Technician in charge |
| | Description | VARCHAR(500) | What is wrong |
| | ReportedDate | DATE | Day the fault was reported |
| | Status | VARCHAR(15) | Open, In Repair or Fixed |
| | ChecklistResult | TEXT | Maintenance checklist result |
| KeyReleaseLog\* | LogID (PK) | INT | Log number |
| | LockerID (FK) | VARCHAR(10) | Locker scanned |
| | BookingID (FK) | INT | Booking found (empty if none) |
| | ScanTime | DATETIME | Time of the scan |
| | Result | VARCHAR(10) | Success or Refused |
| Locker\* | LockerID (PK) | VARCHAR(10) | Locker code |
| | EquipmentID (FK) | VARCHAR(10) | Item kept in the locker |
| | Location | VARCHAR(50) | Where the locker is |
| | Status | VARCHAR(10) | Locked, Released, Returned or Fault |
| MaintenanceAlert\* | AlertID (PK) | INT | Alert number |
| | EquipmentID (FK) | VARCHAR(10) | Item of the alert |
| | RiskScore | TINYINT | Score from 0 to 100 |
| | RiskLevel | VARCHAR(10) | High or Critical |
| | GeneratedAt | DATETIME | When the alert was made |
| | Status | VARCHAR(15) | Open, Acknowledged or Closed |
| Notification | NotifID (PK) | INT | Notification number |
| | UserID | VARCHAR(10) | Matric number or staff ID |
| | Type | VARCHAR(30) | Approval, Reminder, Overdue, KeyRelease or Alert |
| | Message | VARCHAR(255) | Text of the message |
| | DateTime | DATETIME | When it was sent |
| ReturnFine | ReturnID (PK) | INT | Return number |
| | BookingID (FK) | INT | Booking returned |
| | ReturnTime | DATETIME | Time of the barcode scan |
| | HoursLate | INT | Hours late, rounded up |
| | FineAmount | DECIMAL(8,2) | Hours late × RM2.00 |
| | PaidStatus | VARCHAR(10) | None, Unpaid or Paid |
| SafetyCertificate | CertID (PK) | VARCHAR(15) | Certificate number |
| | MatricNo (FK) | VARCHAR(10) | Student with the certificate |
| | TrainingDate | DATE | Date of the training |
| | ExpiryDate | DATE | Last valid day |
| Staff | StaffID (PK) | VARCHAR(10) | Staff number |
| | Name | VARCHAR(100) | Full name |
| | Role | VARCHAR(15) | Supervisor, Lab Technician or Admin |
| | Email | VARCHAR(100) | Email address |
| Student | MatricNo (PK) | VARCHAR(10) | Matric number |
| | Name | VARCHAR(100) | Full name |
| | Email | VARCHAR(100) | Email address |
| | Status | VARCHAR(10) | Active or Inactive |
| | SupervisorID (FK) | VARCHAR(10) | Student's supervisor |
| UsageLog\* | LogID (PK) | INT | Log number |
| | EquipmentID (FK) | VARCHAR(10) | Item used |
| | BookingID (FK) | INT | Booking that used it |
| | HoursUsed | DECIMAL(6,2) | Hours added |
| | LogDate | DATE | Date of the entry |

#### 4.2.1 Operation

**Table 5. Main operations of the classes and subsystems**

| Class / subsystem | Operation | Parameters | Description |
|---|---|---|---|
| Booking | isSlotFree() | none | True if no other booking uses the same slot |
| Equipment | changeState() | newState | Changes the state if the change is allowed |
| Locker\* | release() | none | Sends the release command and sets the status to Released |
| ReturnFine | computeFine() | none | Hours late (rounded up) × RM2.00 |
| SafetyCertificate | isValidOn() | date | True if the certificate is valid on that date |
| SS1 Booking & Eligibility | createBooking() | request | Checks the student and the slot, saves a Pending booking |
| SS2 Approval | startApproval() | bookingId | Sends the booking to the supervisor, then to the technician |
| SS4 Return & Fine | recordReturn() | barcode | Saves the return time, the fine and the new equipment state |
| SS6 Smart Locker\* | validate() | token, lockerId | Checks booking, time and locker, then releases the key |
| SS7 Predictive Maintenance\* | calculateRisk() | equipmentId | Risk score = 60 × min(usage ÷ interval, 1) + 40 × min(failures ÷ 3, 1) |
| Staff | approveBooking() | bookingId, decision | Saves an approval decision for the staff's level |
| Staff | logFault() | equipmentId, description | Saves a fault and sets the item to Under Repair |
| Student | reportFault() | equipmentId, description | Sends a fault report |
| Student | searchCatalog() | filter | Searches available equipment by type, lab and date |
| Student | submitBooking() | request | Sends a booking request |

---

## 5.0 Component Design
This section shows the main operations in simple pseudocode. The values (fine rate, QR pass time, risk score) are the assumptions in Table 2. Operation names match Table 5. Section 5.6 refines the key operations into formal **Process Design Language (PDL)**.

### 5.1 SS1 Booking and Eligibility
`createBooking()` accepts a booking only if the account is active, the student has a valid safety certificate, the item is Available and the slot is free. The checks and the save are done in one database transaction, so two students cannot take the same slot.

```text
FUNCTION createBooking(request)
  IF student is not Active THEN RETURN Refused("Account not active")
  IF student has no valid safety certificate THEN
    RETURN Refused("No valid certificate")
  IF equipment is not Available THEN RETURN Refused("Not available")
  IF slot is not free THEN RETURN Refused("Slot taken")
  save Booking with status "Pending" and a new QR token
  CALL SS2.startApproval(booking)
  RETURN Accepted
END FUNCTION
```

### 5.2 SS2 Approval
Every booking is approved twice. Level 1 is the supervisor and level 2 is the lab technician or administrator. If anyone rejects it, the booking is rejected. After level 2, the equipment is reserved and the student gets the PDF with the QR pass.

```text
FUNCTION approveBooking(booking, staff, decision)
  level <- number of approvals so far + 1
  save Approval(booking, staff, level, decision)
  IF decision = "Rejected" THEN
    booking.status <- "Rejected"
  ELSE IF level = 2 THEN
    booking.status <- "Approved"
    set equipment state to "Reserved"
    send PDF with QR pass to the student
  END IF
END FUNCTION
```

### 5.3 SS4 Return and Fine
The technician scans the barcode when the item is returned. The fine is the hours late (rounded up) multiplied by RM2.00.

```text
FUNCTION recordReturn(barcode)
  find the equipment and its booking
  fine <- computeFine(booking.endTime, now)
  save ReturnFine and UsageLog
  set equipment state to "Available"
  CALL SS7.calculateRisk(equipment)
END FUNCTION

FUNCTION computeFine(endTime, returnTime)
  IF returnTime <= endTime THEN RETURN 0
  hoursLate <- hours between endTime and returnTime, rounded up
  RETURN hoursLate x 2.00
END FUNCTION
```

### 5.4 SS6 Smart Locker\*
Key release check of Upgrade 1. The key is released only if the booking is Approved, the time is from 15 minutes before the start until the end, and the locker is the one of the booked item. Every scan is saved in KeyReleaseLog.

```text
FUNCTION validate(token, lockerId)
  booking <- find Booking with this QR token
  IF booking is not found OR not "Approved" THEN
    reason <- "Invalid pass"
  ELSE IF time is not between (start - 15 minutes) and end THEN
    reason <- "Wrong time"
  ELSE IF locker is not the locker of the booked item THEN
    reason <- "Wrong locker"
  END IF
  IF there is no reason THEN
    release the key and set locker to "Released"
    save KeyReleaseLog "Success"
  ELSE
    save KeyReleaseLog "Refused" and show the reason
  END IF
END FUNCTION
```

### 5.5 SS7 Predictive Maintenance\*
Risk score of Upgrade 2, calculated after each return and once a day for Available items. Usage hours weigh 60 and failures in the last 90 days weigh 40. An alert is made when the score is 70 or more. Example: usage at 80% of the service interval and 2 failures gives 60 × 0.8 + 40 × 2/3 = 75, so a High alert is created.

```text
FUNCTION calculateRisk(equipment)
  usage    <- usage hours since the last service
  failures <- number of faults in the last 90 days
  score    <- 60 x MIN(usage / serviceInterval, 1)
             + 40 x MIN(failures / 3, 1)
  IF score >= 70 THEN
    save MaintenanceAlert (High if below 90, Critical if 90 or more)
    set equipment state to "Maintenance Due"
    alert the technician
  END IF
END FUNCTION
```

### 5.6 PDL Specifications (Chapter 9.1)
Each group member refines one core module into structured Process Design Language (PDL) on their own Git branch, using the keywords `PROCEDURE`, `INPUT`, `OUTPUT`, `IF / THEN / ELSE`, `WHILE`, `RETURN` and `END PROCEDURE`. Each module is reviewed through a Pull Request (SQA walkthrough) before it is merged into `main`.

| Module | Subsystem | Owner | Branch |
|---|---|---|---|
| 5.6.1 Create Booking | SS1 (P1) | Md Jowel | `jowel-pdl` |
| 5.6.2 Approve Booking | SS2 (P2) | Anas Awsan | `anas-pdl` |
| 5.6.3 Validate Locker Scan\* | SS6 (P7) | Ahmed Nashwan | `ahmed-pdl` |
| 5.6.4 Calculate Maintenance Risk\* | SS7 (P8) | Dipto Howlader | `dipto-pdl` |

#### 5.6.1 Module: Create Booking (PDL) — SS1

```text
PROCEDURE CreateBooking(matricNo, equipmentId, date, startTime, endTime)
    INPUT:  matricNo (String), equipmentId (String), date (Date),
            startTime (Time), endTime (Time)
    OUTPUT: bookingId (Integer) OR ErrorMessage

    IF matricNo IS EMPTY OR equipmentId IS EMPTY OR date IS EMPTY OR
       startTime IS EMPTY OR endTime IS EMPTY THEN
        RETURN "Error: All fields are required"
    END IF

    IF endTime <= startTime OR (endTime - startTime) > 4 hours THEN
        RETURN "Error: A booking must be longer than 0 and at most 4 hours"
    END IF

    student <- QueryStudent(matricNo)
    IF student NOT EXISTS OR student.Status <> "Active" THEN
        RETURN "Error: Account not active"
    END IF

    hasValidCert <- FALSE
    certificates <- QuerySafetyCertificates(matricNo)
    WHILE certificates HAS MORE AND hasValidCert = FALSE DO
        cert <- NEXT certificate
        IF cert.IsValidOn(date) THEN
            hasValidCert <- TRUE
        END IF
    END WHILE

    IF hasValidCert = FALSE THEN
        RETURN "Error: No valid safety certificate"
    END IF

    BEGIN TRANSACTION
        equipment <- QueryEquipment(equipmentId)
        IF equipment NOT EXISTS OR equipment.State <> "Available" THEN
            ROLLBACK
            RETURN "Error: Equipment not available"
        END IF

        IF IsSlotFree(equipmentId, date, startTime, endTime) = FALSE THEN
            ROLLBACK
            RETURN "Error: Slot already taken"
        END IF

        bookingId <- SaveBooking(matricNo, equipmentId, date, startTime,
                                 endTime, Status = "Pending",
                                 QRToken = GenerateToken())
    COMMIT

    CALL SS2.StartApproval(bookingId)
    RETURN bookingId
END PROCEDURE
```

---

#### 5.6.2 Module: Approve Booking (PDL) — SS2

```text
PROCEDURE ApproveBooking(bookingId, staffId, decision, remarks)
    INPUT:  bookingId (Integer), staffId (String),
            decision (String: "Approved" or "Rejected"), remarks (String)
    OUTPUT: new booking status ("Pending", "Approved" or "Rejected")
            OR ErrorMessage

    IF decision <> "Approved" AND decision <> "Rejected" THEN
        RETURN "Error: Decision must be Approved or Rejected"
    END IF

    IF decision = "Rejected" AND remarks IS EMPTY THEN
        RETURN "Error: A reason is required to reject a booking"
    END IF

    BEGIN TRANSACTION
        booking <- QueryBookingWithLock(bookingId)
        IF booking NOT EXISTS OR booking.Status <> "Pending" THEN
            ROLLBACK
            RETURN "Error: Booking is not waiting for approval"
        END IF

        staff   <- QueryStaff(staffId)
        student <- QueryStudent(booking.MatricNo)

        level <- 1
        approvals <- QueryApprovals(bookingId)
        WHILE approvals HAS MORE DO
            approval <- NEXT approval
            IF approval.ApproverID = staffId THEN
                ROLLBACK
                RETURN "Error: The same staff cannot approve both levels"
            END IF
            level <- level + 1
        END WHILE

        IF level = 1 THEN
            IF staff.Role <> "Supervisor" OR student.SupervisorID <> staffId THEN
                ROLLBACK
                RETURN "Error: Level 1 must be decided by the student's supervisor"
            END IF
        ELSE IF level = 2 THEN
            IF staff.Role <> "Lab Technician" AND staff.Role <> "Admin" THEN
                ROLLBACK
                RETURN "Error: Level 2 must be decided by a lab technician or admin"
            END IF
        ELSE
            ROLLBACK
            RETURN "Error: Booking already has two approvals"
        END IF

        SaveApproval(bookingId, staffId, level, decision, NOW, remarks)

        IF decision = "Rejected" THEN
            booking.Status <- "Rejected"
            COMMIT
            CALL SS5.Notify(booking.MatricNo, "Approval",
                            "Booking rejected: " + remarks)
            RETURN "Rejected"
        END IF

        IF level = 1 THEN
            COMMIT
            CALL SS5.Notify(lab technician, "Approval",
                            "Booking " + bookingId + " is waiting for level 2")
            RETURN "Pending"
        END IF

        equipment <- QueryEquipment(booking.EquipmentID)
        IF equipment.State <> "Available" THEN
            ROLLBACK
            RETURN "Error: Equipment is no longer available"
        END IF

        booking.Status <- "Approved"
        CALL SS3.ChangeState(booking.EquipmentID, "Reserved")
    COMMIT

    qrPass <- GenerateQRPassPDF(booking.BookingID, booking.QRToken)
    CALL SS5.Notify(booking.MatricNo, "Approval",
                    "Booking approved. Your QR pass is attached", qrPass)
    RETURN "Approved"
END PROCEDURE
```

`QueryBookingWithLock` locks the booking until COMMIT or ROLLBACK. A second approver has to wait and then reads the new status and level, so two requests cannot create conflicting approvals.

---

#### 5.6.3 Module: Validate Locker Scan\* (PDL) — SS6
```text
PROCEDURE ValidateLockerScan(qrToken, lockerId)
    INPUT:  qrToken (String, 36 characters), lockerId (String)
    OUTPUT: "Key released" OR refusal reason shown on the locker screen

    scanTime <- NOW
    reason   <- EMPTY
    booking  <- QueryBookingByToken(qrToken)
    locker   <- QueryLocker(lockerId)

    IF qrToken IS EMPTY OR booking NOT EXISTS OR booking.Status <> "Approved" THEN
        reason <- "Invalid pass"
    ELSE IF locker NOT EXISTS THEN
        reason <- "Invalid locker"
    ELSE IF scanTime < (booking.Date + booking.StartTime - 15 minutes)
            OR scanTime > (booking.Date + booking.EndTime) THEN
        reason <- "Wrong time"
    ELSE IF locker.EquipmentID <> booking.EquipmentID THEN
        reason <- "Wrong locker"
    END IF

    IF reason IS NOT EMPTY THEN
        SaveKeyReleaseLog(lockerId, booking.BookingID OR EMPTY, scanTime, "Refused")
        DisplayOnLocker(reason)
        RETURN reason
    END IF

    attempts <- 0
    released <- FALSE
    WHILE released = FALSE AND attempts < 3 DO
        released <- SendReleaseCommand(lockerId)
        attempts <- attempts + 1
    END WHILE

    IF released = TRUE THEN
        locker.Status <- "Released"
        SaveKeyReleaseLog(lockerId, booking.BookingID, scanTime, "Success")
        CALL SS5.Notify(booking.MatricNo, "KeyRelease", "Key released")
        DisplayOnLocker("Key released")
        RETURN "Key released"
    ELSE
        locker.Status <- "Fault"
        SaveKeyReleaseLog(lockerId, booking.BookingID, scanTime, "Refused")
        CALL SS5.Notify(lab technician, "Alert", "Lock error at locker " + lockerId)
        DisplayOnLocker("Locker fault: please contact the lab technician")
        RETURN "Locker fault"
    END IF
END PROCEDURE
```


---

#### 5.6.4 Module: Calculate Maintenance Risk\* (PDL) — SS7

```text
PROCEDURE RunMaintenanceRiskCheck()
    INPUT:  none (started by the timer after each return and once a day)
    OUTPUT: alertsCreated (Integer)

    alertsCreated <- 0
    items <- QueryEquipmentByState("Available")
    WHILE items HAS MORE DO
        equipment <- NEXT item
        score <- CalculateRisk(equipment)
        IF score >= 70 THEN
            IF score >= 90 THEN
                riskLevel <- "Critical"
            ELSE
                riskLevel <- "High"
            END IF
            SaveMaintenanceAlert(equipment.EquipmentID, score, riskLevel, NOW, "Open")
            CALL SS3.ChangeState(equipment.EquipmentID, "Maintenance Due")
            CALL SS5.Notify(lab technician, "Alert",
                            equipment.Name + " risk score " + score)
            alertsCreated <- alertsCreated + 1
        END IF
    END WHILE
    RETURN alertsCreated
END PROCEDURE

PROCEDURE CalculateRisk(equipment)
    INPUT:  equipment (Equipment record), serviceInterval (hours, set by admin)
    OUTPUT: riskScore (Integer from 0 to 100)

    IF serviceInterval <= 0 THEN
        RETURN "Error: Service interval is not set"
    END IF

    usage    <- SUM of UsageLog.HoursUsed for this item
                WHERE LogDate > equipment.LastServiceDate
    failures <- COUNT of FaultLog for this item
                WHERE ReportedDate >= TODAY - 90 days

    usagePart   <- MIN(usage / serviceInterval, 1)
    failurePart <- MIN(failures / 3, 1)
    riskScore   <- ROUND(60 x usagePart + 40 x failurePart)
    RETURN riskScore
END PROCEDURE
```

---

## 6.0 Human Interface Design

### 6.1 Overview of the User Interface
Students, supervisors, technicians and administrators use eLabRent in a web browser. The locker has its own screen with a QR scanner. Login uses the university service and is not designed here. Each interface shows a message with the reason when an action is refused.

**Table 6. User interfaces of eLabRent**

| No. | Interface | Users | Function |
|---|---|---|---|
| UI1 | Student Home Interface | Student | P1 |
| UI2 | Booking Request Interface | Student | P1 |
| UI3 | My Bookings Interface | Student | P2, P4 |
| UI4 | Fault Report Interface | Student | P5 |
| UI5 | Approval Interface | Supervisor, technician, admin | P2 |
| UI6 | Technician Dashboard Interface | Technician | P3, P4, P5, P8\* |
| UI7 | Admin Management Interface | Administrator | P3, P6 |
| UI8 | Locker Screen Interface\* | Student at the locker | P7\* |

### 6.2 Screen Images
The screens are from the interactive prototype of eLabRent (link in Appendix A). All 21 prototype screens are in [`docs/prototype/`](docs/prototype/).

**Figure 10. Student Home Interface (UI1)**

![Equipment catalog](docs/prototype/01-equipment-catalog.png)

**Figure 11. Booking Request Interface (UI2)**

![Booking request](docs/prototype/02-booking-request.png)
![Request submitted](docs/prototype/03-request-submitted.png)

**Figure 12. My Bookings Interface (UI3)**

![Approved QR pass](docs/prototype/06-approved-qr-pass.png)
![Request rejected](docs/prototype/12-request-rejected.png)

**Figure 13. Fault Report Interface (UI4)**

![Report equipment fault](docs/prototype/16-report-equipment-fault.png)
![Fault report submitted](docs/prototype/17-fault-report-submitted.png)

**Figure 14. Approval Interface (UI5)**

![Supervisor review](docs/prototype/04-supervisor-review.png)
![Technician approval](docs/prototype/05-technician-approval.png)

**Figure 15. Technician Dashboard Interface (UI6)**

![Maintenance dashboard](docs/prototype/09-maintenance-dashboard.png)
![Predictive alert details](docs/prototype/10-predictive-alert-details.png)
![Work order created](docs/prototype/11-work-order-created.png)
![Return equipment](docs/prototype/13-return-equipment.png)
![Fine calculation](docs/prototype/14-fine-calculation.png)
![Return complete](docs/prototype/15-return-complete.png)
![Repair checklist](docs/prototype/18-repair-checklist.png)
![Repair completed](docs/prototype/19-repair-completed.png)

**Figure 16. Admin Management Interface (UI7)**

![Monthly reports](docs/prototype/20-monthly-reports.png)

**Figure 17. Locker Screen Interface\* (UI8)**

![Locker QR scan](docs/prototype/07-locker-qr-scan.png)
![Key released](docs/prototype/08-key-released.png)
![Locker access refused](docs/prototype/21-locker-access-refused.png)

### 6.3 Screen Objects and Actions

**Table 7. Screen objects and actions**

| Interface | Main objects | Actions |
|---|---|---|
| UI1 Student Home | Search box, filters, equipment list, Book button | Search the catalog and choose an item to book |
| UI2 Booking Request | Date, start time, end time, Submit button, message | Send a booking request; see "Pending" or the reason for refusal |
| UI3 My Bookings | Booking list, status, Download QR pass button | See the status and download the QR pass when approved |
| UI4 Fault Report | Equipment list, description box, Submit button | Report a fault |
| UI5 Approval | Pending list, remarks box, Approve and Reject buttons | Approve or reject a booking (level 1 or 2) |
| UI6 Technician Dashboard | Barcode field, fault list, repair checklist, maintenance alerts\* | Record a return, repair an item, see the alerts |
| UI7 Admin Management | Accounts table, equipment table, Report button | Manage accounts and equipment, make the monthly report |
| UI8 Locker Screen\* | Scan area, result message | Scan the QR pass; see "Key released" or the reason |

---

## 7.0 Requirements Matrix

**Table 8. Requirements matrix**

| Code | Function | Subsystem | Design | Interface |
|---|---|---|---|---|
| P1 | Eligibility validation | SS1 | Figures 2, 4; Sections 5.1, 5.6.1 | UI1, UI2 |
| P2 | Multi-level approval | SS2 | Figures 2, 4; Sections 5.2, 5.6.2 | UI3, UI5 |
| P3 | Equipment status tracking | SS3 | Figures 3, 7 | UI6, UI7 |
| P4 | Book-return and fine calculation | SS4 | Figure 3; Section 5.3 | UI3, UI6 |
| P5 | Maintenance | SS3 | Figures 3, 7 | UI4, UI6 |
| P6 | Reporting | SS5 | Figure 1; Table 3 | UI7 |
| P7 | Smart locker key release\* | SS6 | Figures 5, 8; Sections 5.4, 5.6.3 | UI8 |
| P8 | Predictive risk score\* | SS7 | Figures 6, 7; Sections 5.5, 5.6.4 | UI6 |

---

## 8.0 Appendices

### 8.1 Appendix A: Prototype Link
The interactive prototype of eLabRent is at this link:

[eLabRent Interactive Prototype (Figma)](https://www.figma.com/design/cNekdBW0T6VQEB7OBfwvDx/eLabRent-Interactive-Prototype)

To run it, open the link and click Present. No Figma account is needed.

Screenshots of all prototype screens: [`docs/prototype/`](docs/prototype/).

### 8.2 Appendix B: Supporting Documents

| Document | File |
|---|---|
| Assignment 1: Project Proposal (IPO) | [`archive/eLabRent_Project_Proposal.pdf`](archive/eLabRent_Project_Proposal.pdf) |
| SDD First Review Draft (Sections 1.0–4.0) | [`archive/eLabRent_SDD_First_Review_Draft.pdf`](archive/eLabRent_SDD_First_Review_Draft.pdf) |
| SDD Final Report (Sections 1.0–8.0) | [`archive/eLabRent_SDD_Final_Report.pdf`](archive/eLabRent_SDD_Final_Report.pdf) |
| Original design figures (Figures 1–9) | [`docs/figures/`](docs/figures/) |
| Prototype screens | [`docs/prototype/`](docs/prototype/) |

---

## Reference Material
- Budgen, D. (2003). *Software design* (2nd ed.). Addison-Wesley.
- Faculty of Computer Science and Information Technology. (2026). *BIK20303/BIE20203 project specifications (IPO), Section B, Semester I 2026/2027* [Unpublished course document]. Universiti Tun Hussein Onn Malaysia.
- Group 8. (2026). *Assignment 1: Project proposal (IPO) for eLabRent* [Unpublished manuscript]. Universiti Tun Hussein Onn Malaysia.
- IEEE. (2009). *IEEE standard for information technology: Systems design: Software design descriptions* (IEEE Std 1016-2009). IEEE Computer Society.
- Mobley, R. K. (2002). *An introduction to predictive maintenance* (2nd ed.). Butterworth-Heinemann.
