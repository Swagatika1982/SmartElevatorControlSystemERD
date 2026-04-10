# SmartElevatorControlSystemERD
Smart Elevator Control System ERD | Multi-building elevator infrastructure platform with ride allocation, request tracking, maintenance logs, and analytics-ready database design
# Smart Elevator Control System ERD
https://app.eraser.io/workspace/KUCJo8e0p5x2XBhLqiG9?diagram=urSUww3GTgEQKxIH-a152
A real-world **database design project** for a **Smart Elevator Control Platform** used in large commercial and residential buildings.

This ERD is designed for a infrastructure technology company like **LiftGrid Systems**, which builds intelligent elevator control platforms for:

- corporate towers
- shopping malls
- hospitals
- airports
- high-rise residential complexes

The system supports **multiple buildings, multiple elevators, floor requests, ride allocation, maintenance tracking, and usage analytics**.

---

## Project Overview

Modern infrastructure buildings do not rely on a single standalone elevator.

Instead, multiple elevators work together across multiple floors and zones to efficiently move thousands of passengers daily.

This platform is responsible for:

- managing multiple buildings
- managing multiple elevators inside each building
- tracking floor-level requests
- assigning requests to elevators
- monitoring elevator status
- storing ride logs
- tracking maintenance history

This ERD is designed to support real-time operational and analytical use cases.

## Real-Life Example

Imagine a **20-floor office tower in Bangalore**.

The building contains:

- 4 elevator shafts
- 4 elevators
- 20 floors
- 3000+ daily passengers

### Example ride flow

1. A user on **Floor 3** presses **Up**
2. A request is created in `FloorRequest`
3. The system checks available elevators
4. Best elevator is assigned
5. Ride starts and completes
6. Trip is stored in `RideLog`
7. Operations team later reviews analytics

This is how smart elevator control systems works.

---

## Entities Included

The ERD includes the following main entities:

### Core Infrastructure
- `Building`
- `Floor`
- `ElevatorShaft`
- `Elevator`

### Service Mapping
- `ElevatorFloorService`

### Dynamic Operations
- `FloorRequest`
- `RideAssignment`
- `ElevatorStatusLog`

### Historical Tracking
- `RideLog`
- `MaintenanceRecord`

---

## Key Features Supported

### Multiple Buildings
One platform can manage multiple buildings.

Examples:
- Mumbai Corporate Tower
- Delhi Airport Terminal
- Pune Hospital Block

---

### Multiple Elevators per Building
Each building contains multiple elevators.

Each elevator belongs to:

- one building
- one shaft

---

### Floor Request Tracking
Tracks:

- source floor
- destination floor
- request direction
- priority
- status

Examples:
- pending
- assigned
- completed

---

### Elevator Assignment
Each request is assigned to one elevator.

This helps answer:

- which elevator handled the request?
- which requests are pending?
- which elevator is most used?

---

### Ride Analytics
Completed rides are stored in `RideLog`.

Used for:

- total rides per day
- busiest elevator
- average trip time
- performance reports

---

### Maintenance Tracking
Maintenance is stored separately so history is preserved.

Supports:

- temporary shutdown
- maintenance logs
- technician history
- issue resolution timeline

### Static Configuration Data
Stored in:

- `Building`
- `Floor`
- `ElevatorShaft`
- `Elevator`

Examples:

- building name
- elevator capacity
- manufacturer
- shaft zone

These values do not change frequently.

---

### Dynamic Operational Data
Stored in:

- `ElevatorStatusLog`
- `FloorRequest`
- `RideAssignment`
- `RideLog`

Examples:

- current floor
- moving status
- pending request
- ride completion

This keeps the database normalized and scalable.

## Many-to-Many Relationship

One elevator serves multiple floors.

One floor can be served by multiple elevators.

This is handled using:

`ElevatorFloorService`

Example:

- Elevator A → floors 1–10
- Elevator B → floors 5–20

Here floor 7 can be served by both elevators.

This is a **junction table design**.

Designed as a **real-world enterprise database design project** for learning SQL and system architecture concepts.
