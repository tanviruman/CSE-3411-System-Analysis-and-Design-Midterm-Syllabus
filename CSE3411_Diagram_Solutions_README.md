# CSE 3411 — System Analysis & Design
## Complete Solutions: Context Diagrams, DFDs, Use Case Diagrams (+ Descriptive Forms), Activity/Swimlane Diagrams

> Covers all 6 uploaded midterm papers. Only diagram-family questions are solved here (Context, DFD, Use Case + descriptive form, Activity, Swimlane). Info-gathering, SDLC theory, and Cash Flow/NPV questions are **not** included — ask separately if you need those solved too.
>
> **Viewing note:** All diagrams are written in Mermaid. They render automatically in GitHub, VS Code (with Mermaid extension), Obsidian, Typora, and Notion. If your viewer doesn't support Mermaid, the node/edge labels are still fully readable as structured text.

---

## Coverage Map

| # | Trimester | File | Scenario | Diagram Qs Solved |
|---|---|---|---|---|
| 1 | Spring 2024 | `241` | CityGuide Plus | Context, DFD, Use Case + Descriptive Form |
| 2 | Summer 2024 (Assignment 1) | `242` | EzyShop Online | Context, DFD, Use Case + Descriptive Form, Activity & Swimlane |
| 3 | Fall 2024 | `243` | BookBliss | Use Case + Descriptive Form ("Purchase Books"), Context, DFD, Swimlane |
| 4 | Spring 2025 | `251` | SmartMed | Context, DFD, Use Case + Descriptive Form |
| 5 | Summer 2025 | `252` | UIU Grade Change / I-Grade Module | Context, DFD, Activity Diagram, Use Case + Descriptive Form |
| 6 | Fall 2025 | `253` | National Library Network (NLN) | Context, DFD, Activity Diagram (InterBranchBookRequests), Use Case + Descriptive Form |

**Table of Contents:** [1. CityGuide Plus](#1-spring-2024--241--cityguide-plus) · [2. EzyShop Online](#2-summer-2024--242--ezyshop-online) · [3. BookBliss](#3-fall-2024--243--bookbliss) · [4. SmartMed](#4-spring-2025--251--smartmed) · [5. UIU Grade Module](#5-summer-2025--252--uiu-grade-changeI-grade-module) · [6. National Library Network](#6-fall-2025--253--national-library-network-nln) · [Notes & Assumptions](#notes--assumptions-flagged)

---

## 1. Spring 2024 — `241` — CityGuide Plus

**Scenario:** Urban exploration platform. Login authenticates against **USER**; browsing/search hits **LOCATION**; event ticket booking updates **EVENT_TICKET** via a third-party ticketing service; unpaid bookings auto-cancel.

### Q1a — Context Diagram (Level 0 DFD)

```mermaid
flowchart LR
    U["User\n(Local / Tourist)"] -- "login, search, itinerary & booking requests" --> SYS(("0.0\nCityGuide Plus\nSystem"))
    SYS -- "attraction info, notifications, confirmations" --> U
    SYS -- "ticket booking request" --> TTS["Third-Party\nTicketing Service"]
    TTS -- "confirmation & payment details" --> SYS
```

**External entities:** User, Third-Party Ticketing Service. **One process (the whole system).** No data stores shown at context level — that's correct DFD convention (data stores only appear from Level 1 onward).

### Q1a — DFD (Level 1)

```mermaid
flowchart TD
    U["User"]
    TTS["Third-Party Ticketing Service"]
    P1((" 1.0\nAuthenticate\nUser "))
    P2((" 2.0\nSearch &\nBrowse Attractions "))
    P3((" 3.0\nManage Itinerary\n& Notifications "))
    P4((" 4.0\nBook Event\nTicket "))
    P5((" 5.0\nProcess Payment /\nAuto-Cancel "))
    D1[("D1 USER")]
    D2[("D2 LOCATION")]
    D3[("D3 EVENT_TICKET")]

    U -->|"credentials"| P1
    P1 <-->|"verify / user record"| D1
    P1 -->|"login status"| U

    U -->|"search / browse request"| P2
    P2 <-->|"query / place data"| D2
    P2 -->|"attraction list"| U

    U -->|"customize itinerary, add favorite"| P3
    P3 -->|"itinerary & favorites"| D1
    P3 -->|"event notifications"| U

    U -->|"book ticket request"| P4
    P4 <-->|"booking record"| D3
    P4 <-->|"booking / confirmation & payment details"| TTS
    P4 -->|"confirmation receipt"| U

    P4 -->|"pending payment"| P5
    P5 -->|"update booking status"| D3
    P5 -->|"auto-cancel notice"| U
```

**Gap flagged:** the scenario never explicitly names a data store for itinerary/favorites — I've placed it under D1 (USER) as a reasonable assumption since favorites are user-specific preference data. Mention this assumption if the examiner asks.

### Q1b — Use Case Diagram (with include/extend)

**Actors:** User (primary), Third-Party Ticketing Service (secondary/external).

```mermaid
flowchart LR
    User(["🧑 User"])
    TTS(["🖥️ Ticketing Service"])

    UC1(["Login / Register"])
    UC2(["Search Attractions"])
    UC3(["Browse Categories"])
    UC4(["Customize Itinerary"])
    UC5(["Add Favorite Spot"])
    UC6(["Receive Notifications"])
    UC7(["Book Event Ticket"])
    UC8(["Make Payment"])
    UC9(["Auto-Cancel Booking"])

    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
    User --- UC5
    User --- UC6
    User --- UC7
    User --- UC8
    UC7 --- TTS
    UC8 --- TTS

    UC7 -.->|"«include»"| UC1
    UC9 -.->|"«extend»\n(non-payment timeout)"| UC7
```

- **Include:** "Book Event Ticket" *includes* "Login/Register" — a user must always be authenticated first; this step is mandatory every time, which is the textbook criterion for `include`.
- **Extend:** "Auto-Cancel Booking" *extends* "Book Event Ticket" at the extension point "payment not completed within timeframe" — it's a **conditional**, optional branch, which is the criterion for `extend`.

### Q1c — Descriptive Form: "Book Event Ticket"

| Field | Detail |
|---|---|
| **Use Case Name** | Book Event Ticket |
| **Actors** | User (primary), Third-Party Ticketing Service (secondary) |
| **Description** | Allows an authenticated user to reserve a ticket for a city event and complete payment via an external gateway. |
| **Precondition** | User is logged in; event has available capacity. |
| **Postcondition (success)** | Booking confirmed in EVENT_TICKET; confirmation receipt sent to user. |
| **Postcondition (failure)** | Booking auto-cancelled; slot released. |
| **Main Flow** | 1. User selects an event to attend.<br>2. System (include) verifies login.<br>3. System sends booking request to Ticketing Service.<br>4. Ticketing Service returns confirmation + payment details.<br>5. System updates EVENT_TICKET database.<br>6. System sends confirmation receipt with payment instructions to user.<br>7. User completes payment through designated channel. |
| **Alternate/Extend Flow** | 3a. If payment is not completed within the specified timeframe → **extend**: "Auto-Cancel Booking" triggers, booking is cancelled, and user is notified. |

---

## 2. Summer 2024 — `242` — EzyShop Online

**Scenario:** E-commerce platform. Auth via **USER** (3 failed attempts → lockout); browsing hits **PRODUCT_CATALOG**; cart in **SHOPPING_CART**; checkout checks **INVENTORY**, generates order via **ORDER_MANAGEMENT**, updates **INVENTORY**/**ORDER**; unpaid orders auto-cancel and restock. Vendors get a seller portal.

### Q(a) — Context Diagram

```mermaid
flowchart LR
    C["Customer /\nWholesale Buyer"] -- "login, search, cart, checkout" --> SYS(("0.0\nEzyShop Online\nSystem"))
    SYS -- "product info, cart, order confirmation" --> C
    V["Vendor"] -- "list products, manage stock" --> SYS
    SYS -- "sales analytics" --> V
    PG["Payment Gateway"] -- "payment result" --> SYS
    SYS -- "payment request" --> PG
```

### Q(a) — DFD (Level 1)

```mermaid
flowchart TD
    C["Customer"]
    V["Vendor"]
    PG["Payment Gateway"]
    P1((" 1.0\nAuthenticate\n(lockout after 3 fails) "))
    P2((" 2.0\nSearch/Browse &\nRecommend Products "))
    P3((" 3.0\nManage\nShopping Cart "))
    P4((" 4.0\nCheckout &\nProcess Payment "))
    P5((" 5.0\nManage Order\n(confirm/auto-cancel) "))
    P6((" 6.0\nVendor Portal\n(list, stock, analytics) "))
    D1[("D1 USER")]
    D2[("D2 PRODUCT_CATALOG")]
    D3[("D3 SHOPPING_CART")]
    D4[("D4 INVENTORY")]
    D5[("D5 ORDER")]

    C -->|"credentials"| P1
    P1 <-->|"verify / lock status"| D1
    P1 -->|"login result"| C

    C -->|"search/browse"| P2
    P2 <-->|"query / product data"| D2
    P2 -->|"results + recommendations"| C

    C -->|"add/update/remove item"| P3
    P3 <-->|"cart data"| D3
    P3 -->|"cart summary"| C

    C -->|"checkout request"| P4
    P4 <-->|"check availability"| D4
    P4 <-->|"payment request/result"| PG
    P4 -->|"cost breakdown"| C

    P4 -->|"payment success"| P5
    P5 -->|"update stock"| D4
    P5 -->|"create/update order"| D5
    P5 -->|"order confirmation email"| C
    P5 -->|"restock on non-payment"| D4

    V -->|"product listing, stock update"| P6
    P6 <-->|"catalog data"| D2
    P6 <-->|"sales/order data"| D5
    P6 -->|"analytics report"| V
```

### Q(b) — Use Case Diagram (with include/extend)

**Actors:** Customer, Vendor, Payment Gateway (secondary/external).

```mermaid
flowchart LR
    Cust(["🧑 Customer"])
    Vend(["🧑 Vendor"])
    PG(["🖥️ Payment Gateway"])

    UC1(["Register / Login"])
    UC2(["Search / Browse Products"])
    UC3(["Manage Shopping Cart"])
    UC4(["Checkout"])
    UC5(["Make Payment"])
    UC6(["Lock Account"])
    UC7(["List Product"])
    UC8(["Manage Stock"])
    UC9(["View Sales Analytics"])

    Cust --- UC1
    Cust --- UC2
    Cust --- UC3
    Cust --- UC4
    Vend --- UC1
    Vend --- UC7
    Vend --- UC8
    Vend --- UC9
    UC4 --- PG
    UC5 --- PG

    UC4 -.->|"«include»"| UC1
    UC4 -.->|"«include»"| UC5
    UC6 -.->|"«extend»\n(3 failed login attempts)"| UC1
```

- **Include:** "Checkout" includes "Login" (mandatory) and "Make Payment" (always required to complete checkout).
- **Extend:** "Lock Account" extends "Login" — only triggers conditionally, after 3 failed attempts.

### Q(b) — Descriptive Form: "Checkout"

| Field | Detail |
|---|---|
| **Use Case Name** | Checkout |
| **Actors** | Customer (primary), Payment Gateway (secondary) |
| **Precondition** | User is logged in; cart has ≥1 item. |
| **Postcondition (success)** | Order created in ORDER; INVENTORY decremented; confirmation email sent. |
| **Postcondition (failure)** | Order cancelled; items released back to INVENTORY. |
| **Main Flow** | 1. Customer initiates checkout from cart.<br>2. System (include) verifies availability against INVENTORY.<br>3. System calculates total cost (item price + tax + shipping).<br>4. Customer selects a payment method (card/wallet/BNPL).<br>5. System (include) sends payment request to Payment Gateway.<br>6. Gateway confirms payment.<br>7. System generates order confirmation, updates INVENTORY and ORDER.<br>8. System emails confirmation with delivery estimate. |
| **Alternate Flow** | 6a. Payment not completed within timeframe → order auto-cancelled, items returned to inventory, customer notified. |

### Q(c) — Activity & Swimlane Diagram

```mermaid
flowchart TD
    subgraph Customer
        A1([Start]) --> A2[Browse / Search Products]
        A2 --> A3[Add Items to Cart]
        A3 --> A4[Initiate Checkout]
        A4 --> A9{Payment Successful?}
        A11[Receive Order Confirmation]
        A12[Receive Cancellation Notice]
    end
    subgraph System
        S1[Verify Inventory Availability]
        S2[Calculate Total: Price + Tax + Shipping]
        S3[Send Payment Request]
        S5[Generate Order Confirmation]
        S6[Update INVENTORY & ORDER]
        S7[Auto-Cancel Order]
        S8[Return Items to Inventory]
    end
    subgraph PaymentGateway["Payment Gateway"]
        PG1[Process Payment]
    end

    A4 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> PG1
    PG1 --> A9
    A9 -->|Yes| S5
    S5 --> S6
    S6 --> A11
    A9 -->|No / Timeout| S7
    S7 --> S8
    S8 --> A12
    A11 --> E([End])
    A12 --> E
```

---

## 3. Fall 2024 — `243` — BookBliss

**Scenario:** Online bookstore. Browse without login; login required to add to cart; checkout auto-fills shipping/billing from **Customers**; payment via third-party gateway; order stored in **Orders**; **Inventory** decremented; admin generates shipping label; delivery person delivers.

### Q1a — Primary Actors & Main Use Cases + Use Case Diagram

**Primary actors:** Customer, Administrator, Delivery Person. **Secondary actor:** Payment Gateway (external).
**Main use cases:** Browse Categories, Login, Add to Cart, Purchase Books (checkout), Choose Different Shipping Address, Make Payment, Review Order, Generate Shipping Label, Assign & Deliver Order.

```mermaid
flowchart LR
    Cust(["🧑 Customer"])
    Admin(["🧑 Administrator"])
    Deliv(["🧑 Delivery Person"])
    PG(["🖥️ Payment Gateway"])

    UC1(["Browse Categories"])
    UC2(["Login"])
    UC3(["Add to Cart"])
    UC4(["Purchase Books"])
    UC5(["Choose Different\nShipping Address"])
    UC6(["Make Payment"])
    UC7(["Review Order &\nGenerate Shipping Label"])
    UC8(["Assign & Deliver Order"])

    Cust --- UC1
    Cust --- UC3
    Cust --- UC4
    Admin --- UC7
    Deliv --- UC8
    UC6 --- PG

    UC3 -.->|"«include»"| UC2
    UC4 -.->|"«include»"| UC6
    UC5 -.->|"«extend»\n(optional: different address)"| UC4
```

**Rationale:**
- **Include** (`Add to Cart` → `Login`): the scenario states login is *mandatory* before adding a book to the cart — every execution of "Add to Cart" requires "Login" to have happened, which is exactly the `include` relationship (common, required sub-behavior).
- **Include** (`Purchase Books` → `Make Payment`): payment is a *required* step to complete a purchase — it always occurs, so it's `include`, not optional.
- **Extend** (`Choose Different Shipping Address` → `Purchase Books`): the base flow *already* auto-fills the address from the Customers table; overriding it is *conditional* on the user's choice — a classic `extend` (optional variation triggered at an extension point).

### Q1b — Descriptive Form: "Purchase Books"

| Field | Detail |
|---|---|
| **Use Case Name** | Purchase Books |
| **Actors** | Customer (primary), Payment Gateway (secondary) |
| **Precondition** | Customer is logged in; cart contains ≥1 book. |
| **Postcondition (success)** | Order recorded in Orders table; Inventory reduced; order forwarded to admin for shipping. |
| **Main Flow** | 1. Customer proceeds to checkout from the shopping cart.<br>2. System auto-fills shipping and billing info from the Customers table.<br>3. Customer selects a payment method.<br>4. System (include) processes payment via third-party gateway.<br>5. On success, system generates an order (customer ID, order date, total amount, shipping address) and stores it in Orders.<br>6. System updates Inventory to reflect reduced stock.<br>7. Order is queued for admin review. |
| **Extend Flow** | 2a. Customer optionally chooses a different shipping address than the one on file → "Choose Different Shipping Address" extension executes, replacing the default before continuing to step 3. |
| **Exception Flow** | 4a. Payment fails at gateway → customer is notified and returned to payment method selection. |

### Q1c — DFD (Processes, Data Stores, Data Flows)

```mermaid
flowchart TD
    Cust["Customer"]
    PG["Payment Gateway"]
    Admin["Administrator"]
    Deliv["Delivery Person"]

    P1((" 1.0\nBrowse\nCatalog "))
    P2((" 2.0\nAuthenticate\nCustomer "))
    P3((" 3.0\nManage\nCart "))
    P4((" 4.0\nProcess\nCheckout & Payment "))
    P5((" 5.0\nReview Order &\nGenerate Shipping Label "))
    P6((" 6.0\nAssign &\nDeliver Order "))

    D1[("D1 Customers")]
    D2[("D2 Orders")]
    D3[("D3 Inventory")]
    D4[("D4 Catalog")]

    Cust -->|"browse request"| P1
    P1 <-->|"book listing"| D4
    P1 -->|"catalog results"| Cust

    Cust -->|"credentials"| P2
    P2 <-->|"verify"| D1
    P2 -->|"login result"| Cust

    Cust -->|"add/select items"| P3
    P3 -->|"cart contents"| P4

    Cust -->|"shipping choice, payment method"| P4
    P4 <-->|"fetch default address"| D1
    P4 <-->|"payment request/result"| PG
    P4 -->|"new order record"| D2
    P4 -->|"decrement stock"| D3
    P4 -->|"order confirmation"| Cust

    D2 -->|"pending orders"| P5
    P5 -->|"shipping label"| P6
    Admin -->|"review action"| P5

    P6 -->|"assignment + label"| Deliv
    Deliv -->|"delivery status"| P6
```

**Gap flagged:** "Catalog" (D4) is not explicitly named in the scenario text (only "Customers", "Orders", "Inventory" are named) — added because browsing categories logically requires a book/catalog source. Flag this as an inferred data store if the examiner checks strictly against the text.

### Q1d — Swimlane Diagram

```mermaid
flowchart TD
    subgraph Customer
        C1([Start: Browse Website]) --> C2[Select Books]
        C2 --> C3[Login]
        C3 --> C4[Add Books to Cart]
        C4 --> C5[Checkout: Confirm/Change Address]
        C5 --> C6[Select Payment Method]
    end
    subgraph System["BookBliss System"]
        S1[Auto-fill Shipping/Billing from Customers]
        S3[Generate Order → Orders Table]
        S4[Update Inventory]
    end
    subgraph PaymentGateway["Payment Gateway"]
        PG1[Process Payment]
    end
    subgraph Administrator
        AD1[Review Order]
        AD2[Generate Shipping Label]
    end
    subgraph DeliveryPerson["Delivery Person"]
        D1[Pick Up Order from Warehouse]
        D2[Deliver to Customer Address]
    end

    C5 --> S1
    S1 --> C6
    C6 --> PG1
    PG1 --> S3
    S3 --> S4
    S4 --> AD1
    AD1 --> AD2
    AD2 --> D1
    D1 --> D2
    D2 --> E([End])
```

---

## 4. Spring 2025 — `251` — SmartMed

**Scenario:** Clinic platform. Patients book appointments with doctors; doctors submit prescriptions; patients can order medicine through a pharmacy (external), pay online, and get home delivery; admin manages the platform.

### Q1a — Context Diagram

```mermaid
flowchart LR
    P["Patient"] -- "register, login, book appointment, order medicine" --> SYS(("0.0\nSmartMed\nSystem"))
    SYS -- "doctor list, prescriptions, delivery status" --> P
    Doc["Doctor"] -- "login, prescription details" --> SYS
    SYS -- "appointment schedule" --> Doc
    Pharm["Pharmacy"] -- "availability, price, delivery options" --> SYS
    SYS -- "prescription order" --> Pharm
    PG["Payment Gateway"] -- "payment result" --> SYS
    SYS -- "payment request" --> PG
    Admin["Admin"] -- "manage schedules/stats" --> SYS
    SYS -- "system statistics" --> Admin
```

### Q1a — DFD (Level 1)

```mermaid
flowchart TD
    Pat["Patient"]
    Doc["Doctor"]
    Pharm["Pharmacy"]
    PG["Payment Gateway"]
    Deliv["Delivery Person"]
    Admin["Admin"]

    P1((" 1.0\nRegister /\nLogin "))
    P2((" 2.0\nBrowse Doctors &\nBook Appointment "))
    P3((" 3.0\nConduct Consultation &\nIssue Prescription "))
    P4((" 4.0\nOrder Medicine\n(pharmacy + payment) "))
    P5((" 5.0\nAssign &\nDeliver Medicine "))
    P6((" 6.0\nAdmin\nManagement "))

    D1[("D1 Appointments")]
    D2[("D2 Prescriptions")]
    D3[("D3 Pharmacies")]
    D4[("D4 Orders")]
    D5[("D5 Medicines")]
    D6[("D6 DeliveryStaff")]

    Pat -->|"credentials"| P1
    Doc -->|"credentials"| P1
    P1 -->|"login result"| Pat

    Pat -->|"browse/select doctor, book"| P2
    P2 -->|"new appointment"| D1
    P2 -->|"confirmation"| Pat

    Doc -->|"fills prescription form"| P3
    D1 -->|"appointment info"| P3
    P3 -->|"prescription record"| D2
    P3 -->|"notification"| Pat

    Pat -->|"order medicine request"| P4
    D2 -->|"prescription details"| P4
    P4 <-->|"select pharmacy / check stock"| D3
    P4 <-->|"availability, price"| Pharm
    P4 -->|"order record"| D4
    P4 -->|"decrement stock"| D5
    P4 <-->|"payment request/result"| PG
    P4 -->|"order status"| Pat

    P4 -->|"prepared package"| P5
    P5 <-->|"select delivery staff"| D6
    P5 -->|"delivery status"| Pat

    Admin -->|"manage schedules, monitor"| P6
    P6 <-->|"schedule data"| D1
    P6 <-->|"prescription monitoring"| D2
    P6 -->|"statistics"| Admin
```

### Q1b — Use Case Diagram (include + extend)

**Actors:** Patient, Doctor, Pharmacy, Delivery Person, Admin.

```mermaid
flowchart LR
    Pat(["🧑 Patient"])
    Doc(["🧑 Doctor"])
    Pharm(["🖥️ Pharmacy"])
    Deliv(["🧑 Delivery Person"])
    Admin(["🧑 Admin"])

    UC1(["Register / Login"])
    UC2(["Book Appointment"])
    UC3(["Issue Prescription"])
    UC4(["Order Medicine Online"])
    UC5(["Download Prescription"])
    UC6(["Make Payment"])
    UC7(["Deliver Medicine"])
    UC8(["Manage Doctor Schedules"])

    Pat --- UC1
    Pat --- UC2
    Pat --- UC4
    Pat --- UC5
    Doc --- UC1
    Doc --- UC3
    UC4 --- Pharm
    Deliv --- UC7
    Admin --- UC8

    UC2 -.->|"«include»"| UC1
    UC4 -.->|"«include»"| UC6
    UC5 -.->|"«extend»\n(alternative to ordering)"| UC4
```

- **Include:** "Book Appointment" includes "Login" (must always be authenticated first). "Order Medicine Online" includes "Make Payment" (mandatory to complete an order).
- **Extend:** "Download Prescription" extends "Order Medicine Online" — after receiving a prescription notification, the patient *may* choose to download instead of ordering; it's an optional, conditional alternative.

### Q1c — Descriptive Form: "Book Appointment"

| Field | Detail |
|---|---|
| **Use Case Name** | Book Appointment |
| **Actors** | Patient (primary) |
| **Precondition** | Patient is registered and logged in. |
| **Postcondition (success)** | New record created in Appointments table; patient notified of the scheduled slot. |
| **Main Flow** | 1. Patient logs in to SmartMed.<br>2. Patient browses available doctors filtered by specialization.<br>3. Patient selects a doctor and an available time slot.<br>4. System validates slot availability.<br>5. System creates the appointment and updates the Appointments table.<br>6. System confirms the booking to the patient. |
| **Alternate Flow** | 3a. No slots available for the chosen doctor/specialization → system prompts patient to pick another doctor or time. |
| **Postcondition (later)** | On the appointment day, doctor logs in, conducts consultation, and issues a prescription (triggers "Issue Prescription" use case). |

---

## 5. Summer 2025 — `252` — UIU Grade Change / I-Grade Module

**Scenario:** Students submit grade-change or I-grade applications with justification. Course Teacher and Program Office both review (either can terminate). Approved applications branch by type (make-up exam for I-grade vs. direct upload for grade change), get verified by Program Office against the Student Result Data Table, escalate to Dept Head/Dean, then VC for final approval, then the Result Data Table is updated.

### Q1a — Context Diagram

```mermaid
flowchart LR
    S["Student"] -- "submit application + justification" --> SYS(("0.0\nGrade Change/I-Grade\nModule"))
    SYS -- "status notification" --> S
    T["Course Teacher"] -- "review, schedule exam, upload grade sheet" --> SYS
    SYS -- "notify (mismatch, decision)" --> T
    PO["Program Office"] -- "review/verify/forward" --> SYS
    DH["Dept Head / Dean's Office"] -- "approve/reject" --> SYS
    VC["Vice Chancellor"] -- "final decision" --> SYS
    SYS -- "final decision notification" --> DH
    SYS -- "final decision notification" --> VC
```

### Q1a — DFD (Level 1)

```mermaid
flowchart TD
    S["Student"]
    T["Course Teacher"]
    PO["Program Office"]
    DH["Dept Head / Dean"]
    VC["Vice Chancellor"]

    P1((" 1.0\nSubmit\nApplication "))
    P2((" 2.0\nReview by Teacher\n& Program Office "))
    P3((" 3.0\nProcess I-Grade\n(make-up exam) "))
    P4((" 4.0\nProcess Grade\nChange (direct upload) "))
    P5((" 5.0\nVerify Against\nResult Data "))
    P6((" 6.0\nEscalate for\nApproval (Dept/Dean/VC) "))
    P7((" 7.0\nUpdate Result Data\n& Notify "))

    D1[("D1 Student Result\nData Table")]
    D2[("D2 Student Result\nHistory Table")]
    D3[("D3 Teacher Performance\nRecord Table")]

    S -->|"application + justification"| P1
    P1 -->|"application record"| P2
    T -->|"review decision"| P2
    PO -->|"review decision"| P2
    P2 -->|"rejection notice"| S

    P2 -->|"approved: I-grade"| P3
    T -->|"schedule exam, evaluate script, revised grade sheet"| P3
    P3 -->|"submitted documents"| P5

    P2 -->|"approved: grade change"| P4
    T -->|"updated grade sheet + docs"| P4
    P4 -->|"submitted documents"| P5

    P5 <-->|"verify"| D1
    P5 -->|"mismatch notice"| T
    P5 -->|"verified application"| P6

    P6 <-->|"check history"| D2
    P6 <-->|"check performance record"| D3
    DH -->|"approve/reject"| P6
    VC -->|"final decision"| P6
    P6 -->|"rejection notice"| S

    P6 -->|"approved"| P7
    P7 -->|"permanent update"| D1
    P7 -->|"final decision notice"| S
    P7 -->|"final decision notice"| T
    P7 -->|"final decision notice"| PO
```

### Q1b — Activity Diagram

```mermaid
flowchart TD
    Start([Start]) --> A1[Student Submits Application + Justification]
    A1 --> D1{Teacher & Program Office\nApprove?}
    D1 -->|No, terminated| N1[Notify Student: Rejected] --> End1([End])
    D1 -->|Yes| D2{Application Type?}

    D2 -->|I-Grade| B1[Teacher Schedules Make-up Exam]
    B1 --> B2[Student Completes Exam]
    B2 --> B3[Teacher Evaluates & Scans Script]
    B3 --> B4[Teacher Prepares Revised Grade Sheet]
    B4 --> B5[Submit via Program Office Portal]

    D2 -->|Grade Change| C1[Teacher Uploads Updated Grade Sheet + Docs]

    B5 --> V1[Program Office Verifies vs. Student Result Data Table]
    C1 --> V1
    V1 --> D3{Mismatch/Error\nFound?}
    D3 -->|Yes| N2[Notify Course Teacher] --> V1
    D3 -->|No| F1[Forward to Dept Head & Dean's Office]

    F1 --> F2[Check Result History & Teacher Performance Record]
    F2 --> D4{Accepted?}
    D4 -->|No| N3[Notify Student: Rejected] --> End1
    D4 -->|Yes| F3[Forward to Vice Chancellor]

    F3 --> D5{VC Approves?}
    D5 -->|No| N4[Notify Student: Rejected] --> End1
    D5 -->|Yes| U1[Permanently Update Result Data Table]
    U1 --> N5[Notify All Relevant Parties]
    N5 --> End2([End])
```

### Q1c — Use Case Diagram (extend/include)

**Actors:** Student, Course Teacher, Program Office, Department Head/Dean, Vice Chancellor.

```mermaid
flowchart LR
    St(["🧑 Student"])
    Te(["🧑 Course Teacher"])
    PO(["🧑 Program Office"])
    DH(["🧑 Dept Head / Dean"])
    VC(["🧑 Vice Chancellor"])

    UC1(["Submit Grade Change/\nI-Grade Application"])
    UC2(["Review Application"])
    UC3(["Schedule Make-up Exam"])
    UC4(["Verify Against\nResult Data"])
    UC5(["Approve Final Decision"])
    UC6(["Update Result Data\n& Notify"])
    UC7(["Reject Application"])

    St --- UC1
    Te --- UC2
    PO --- UC2
    PO --- UC4
    DH --- UC5
    VC --- UC5
    PO --- UC6

    UC1 -.->|"«include»\n(I-grade path only)"| UC3
    UC7 -.->|"«extend»\n(exception at any review stage)"| UC2
```

### Q1d — Descriptive Form: "Apply for I-Grade"

| Field | Detail |
|---|---|
| **Use Case Name** | Apply for I-Grade |
| **Actors** | Student (primary), Course Teacher, Program Office, Dept Head/Dean, Vice Chancellor |
| **Precondition** | Student has a valid justification for an Incomplete grade. |
| **Postcondition (success)** | Student Result Data Table updated with revised grade; all parties notified. |
| **Main Flow** | 1. Student submits I-grade application with justification.<br>2. Course Teacher and Program Office review the application.<br>3. If approved, Course Teacher (include) schedules a make-up final exam and informs the student.<br>4. Student completes the make-up exam.<br>5. Course Teacher evaluates the script, scans it, and prepares a revised grade sheet.<br>6. Teacher submits documents through the Program Office portal.<br>7. Program Office verifies against the Student Result Data Table.<br>8. Application is forwarded to Dept Head/Dean, then to the Vice Chancellor.<br>9. Upon VC approval, the Result Data Table is permanently updated.<br>10. All relevant parties receive final notification. |
| **Exception Flows** | 2a. Either Teacher or Program Office terminates the application with justification → student notified, flow ends.<br>7a. Mismatch/error found during verification → Course Teacher notified, corrected resubmission required.<br>8a. Rejected at Dept Head/Dean or VC stage → student notified, flow ends. |

---

## 6. Fall 2025 — `253` — National Library Network (NLN)

**Scenario:** Two automated services — **InterBranchBookRequests** and **MembershipTierUpgradeRequests**. Requests pass automatic eligibility checks → Branch Operations Unit (BOU) review → service-specific processing (Logistics Unit for book transfer; Finance Unit for fee/payment on membership upgrade) → Central Network Authority (CNA) final audit → approval, permanent update, notifications.

### Q1a — Context Diagram

```mermaid
flowchart LR
    U["User\n(Library Member)"] -- "InterBranchBookRequest /\nMembershipTierUpgradeRequest" --> SYS(("0.0\nNLN Digital\nModule"))
    SYS -- "status, notifications" --> U
    BOU["Branch Operations\nUnit (BOU)"] -- "review decision" --> SYS
    SYS -- "requests for review" --> BOU
    Log["Logistics Unit"] -- "courier status" --> SYS
    SYS -- "shipping schedule request" --> Log
    Fin["Finance Unit"] -- "fee calculation" --> SYS
    SYS -- "fee request" --> Fin
    CNA["Central Network\nAuthority (CNA)"] -- "final approval" --> SYS
    SYS -- "audit request" --> CNA
```

### Q1a — DFD (Level 1)

```mermaid
flowchart TD
    U["User"]
    BOU["Branch Operations Unit"]
    Log["Logistics Unit"]
    Fin["Finance Unit"]
    CNA["Central Network Authority"]

    P1((" 1.0\nInitiate Request &\nAuto-Check Eligibility "))
    P2((" 2.0\nBOU Review &\nAvailability Check "))
    P3((" 3.0\nProcess InterBranch\nBook Transfer "))
    P4((" 4.0\nProcess Membership\nTier Upgrade "))
    P5((" 5.0\nFinal Review &\nApproval (CNA) "))

    D1[("D1 Logistics\nTracking Table")]
    D2[("D2 Membership\nCapacity Table")]
    D3[("D3 Membership\nStatus Table")]
    D4[("D4 Network Audit\nLog Table")]
    D5[("D5 User Activity Table\n(+ book/membership records)")]

    U -->|"request"| P1
    P1 -->|"halt notice (issue found)"| U
    P1 -->|"valid request"| P2

    P2 <-->|"resource check"| BOU
    P2 -->|"stop + remark notice"| U
    P2 -->|"valid: book request"| P3
    P2 -->|"valid: upgrade request"| P4

    P3 <-->|"check copy availability"| BOU
    P3 <-->|"schedule courier"| Log
    P3 -->|"log each stage"| D1
    P3 -->|"activate reservation"| U

    P4 <-->|"check quota"| D2
    P4 <-->|"calculate fee"| Fin
    Fin -->|"fee amount"| U
    U -->|"payment confirmation"| P4
    P4 -->|"update"| D3
    P4 -->|"activate privileges"| U

    P3 -->|"completed task"| P5
    P4 -->|"completed task"| P5
    P5 <-->|"audit check"| D4
    P5 -->|"discrepancy: return to unit"| P2
    P5 -->|"permanent update"| D5
    P5 -->|"notifications"| U
    P5 -->|"notifications"| BOU
    P5 -->|"notifications"| Log
    P5 -->|"notifications"| CNA
```

### Q1b — Activity Diagram (InterBranchBookRequests)

```mermaid
flowchart TD
    Start([Start]) --> A1[User Initiates InterBranchBookRequest]
    A1 --> D1{Auto-Check:\nBorrowing Limit,\nDues, Reservation History OK?}
    D1 -->|No| N1[Halt Request & Notify User] --> End1([End])
    D1 -->|Yes| A2[Forward to Branch Operations Unit]

    A2 --> D2{BOU Verifies\nResource Availability}
    D2 -->|Stop| N2[BOU Leaves Internal Remark\n& Notifies User] --> End1
    D2 -->|Continue| A3[Destination Branch BOU\nChecks Copy Availability]

    A3 --> D3{Copy\nAvailable?}
    D3 -->|No| N3[Notify User: Not Available] --> End1
    D3 -->|Yes| A4[Logistics Unit Schedules\nCourier Movement]

    A4 --> A5[Update Logistics Tracking Table\nat Each Stage]
    A5 --> A6[Book Arrives at Destination Branch]
    A6 --> A7[Reservation Automatically Activated]

    A7 --> A8[CNA Performs Final Review\nusing Network Audit Log Table]
    A8 --> D4{Discrepancy\nFound?}
    D4 -->|Yes| N4[Return Request to Relevant Unit\nfor Correction] --> A2
    D4 -->|No| A9[CNA Approves Request]

    A9 --> A10[Permanently Update User Activity\n& Book Records]
    A10 --> A11[Send Notifications to\nUser, BOU, CNA, Logistics Unit]
    A11 --> End2([End])
```

### Q1c — Use Case Diagram (extend/include)

**Actors:** User (Member), Branch Operations Unit, Logistics Unit, Finance Unit, Central Network Authority.

```mermaid
flowchart LR
    U(["🧑 User"])
    BOU(["🧑 Branch Operations Unit"])
    Log(["🧑 Logistics Unit"])
    Fin(["🧑 Finance Unit"])
    CNA(["🧑 Central Network Authority"])

    UC1(["Request InterBranch\nBook Transfer"])
    UC2(["Request Membership\nTier Upgrade"])
    UC3(["Perform Automatic\nEligibility Check"])
    UC4(["Review Request\n(BOU)"])
    UC5(["Schedule Courier\nMovement"])
    UC6(["Calculate Membership Fee"])
    UC7(["Final Review\n& Approve (CNA)"])
    UC8(["Halt / Return for\nCorrection"])

    U --- UC1
    U --- UC2
    BOU --- UC4
    Log --- UC5
    Fin --- UC6
    CNA --- UC7

    UC1 -.->|"«include»"| UC3
    UC2 -.->|"«include»"| UC3
    UC1 -.->|"«include»"| UC4
    UC2 -.->|"«include»"| UC4
    UC8 -.->|"«extend»\n(issue detected at check/review)"| UC3
    UC8 -.->|"«extend»\n(discrepancy at CNA audit)"| UC7
```

- **Include:** both request types always pass through "Perform Automatic Eligibility Check" and "Review Request (BOU)" — mandatory steps, hence `include`.
- **Extend:** "Halt / Return for Correction" only fires conditionally (when an issue or discrepancy is actually found) — an optional, exception-driven branch, hence `extend`.

### Q1d — Descriptive Form: "Request Membership Tier Upgrade"

| Field | Detail |
|---|---|
| **Use Case Name** | Request Membership Tier Upgrade |
| **Actors** | User (primary), Branch Operations Unit, Finance Unit, Central Network Authority |
| **Precondition** | User has an active account in good standing (no blocking dues/limit issues). |
| **Postcondition (success)** | Membership Status Table updated; user's new privileges (extended borrowing limits, special digital resources) activated. |
| **Main Flow** | 1. User initiates a Membership Tier Upgrade request from their account.<br>2. System (include) performs automatic checks on borrowing limits, outstanding dues, and reservation history.<br>3. Request is forwarded to BOU for review.<br>4. BOU consults the Membership Capacity Table to confirm quota availability.<br>5. Finance Unit calculates the revised membership fee and sends it to the user.<br>6. User confirms and completes payment.<br>7. System updates the Membership Status Table and activates new privileges.<br>8. CNA performs a final review using the Network Audit Log Table.<br>9. CNA approves, permanently updating membership records.<br>10. Notifications sent to user, BOU, and CNA officers. |
| **Exception Flows** | 2a. Issue detected in eligibility check → request halted, user notified, flow ends.<br>4a. No quota available → BOU stops the request and leaves an internal remark; user notified.<br>8a. CNA finds a discrepancy → request returned to the relevant unit for correction (loop back to step 3 or 5). |

---

## Notes & Assumptions (Flagged)

These are places where the original scenario text didn't explicitly name every process/data store, and I made a reasonable inference — worth double-checking if your teacher grades strictly against "what's written":

1. **CityGuide Plus (Q1):** No data store named for itinerary/favorites — assumed stored under D1 (USER).
2. **EzyShop (Assignment):** ORDER_MANAGEMENT is described as a "system" (process), not a data store — modeled as Process 5.0, with ORDER as the actual data store it writes to, per the text.
3. **BookBliss (Q1c):** A "Catalog"/book-listing data store (D4) was added since browsing categories requires *some* source of book data, even though only Customers, Orders, and Inventory are explicitly named in the text.
4. **SmartMed (Q1):** All six data stores (Appointments, Prescriptions, Pharmacies, Orders, Medicines, DeliveryStaff) are explicitly named in the text — no assumptions needed here.
5. **UIU Grade Module (Q1):** The "portal" the teacher submits documents through is treated as a UI/interface to Program Office review, not a separate data store, since no such table is named.
6. **NLN (Q1):** Book/membership "records" updated by CNA at final approval are grouped with the User Activity Table (D5) since the scenario doesn't name separate tables for them.

For every use case diagram above, `include` was used strictly for **mandatory, always-executed** sub-behavior, and `extend` was used strictly for **optional, conditional** behavior triggered at a specific extension point — this is the standard distinguishing rule examiners look for, so lead with that justification if a question (like Fall 2024 Q1a) asks you to explain your rationale.
