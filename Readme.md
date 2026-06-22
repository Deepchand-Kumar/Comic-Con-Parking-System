This is a multi-zone event parking system where vehicle types, access categories, sessions, tickets and payments must be modeled properly.


# Comic-Con India Event Parking Management System – ER Diagram

## Overview

This repository contains the Entity Relationship Diagram (ERD) for a multi-zone parking management system designed for large-scale events such as Comic-Con India.

The system manages vehicle entry and exit, parking spot allocation, reserved parking categories, parking tickets, parking sessions, payments, and parking availability across multiple parking zones and levels.

## Problem Statement

A convention venue hosts thousands of visitors over multiple event days. Visitors arrive using different vehicle types including:

* Bikes
* Cars
* SUVs
* Cabs
* Electric Vehicles (EVs)

The parking facility contains:

* Multiple zones
* Multiple levels
* Reserved parking areas
* EV charging spots
* VIP parking
* Staff parking
* Exhibitor parking
* Creator parking
* Cosplayer parking

The objective is to design a database structure capable of tracking vehicle movement, parking allocation, occupancy, and payment processing.

---

## Main Entities

### 1. Vehicle

Stores information about vehicles entering the venue.

**Attributes**

* vehicle_id (PK)
* license_plate
* vehicle_category_id (FK)

### 2. VehicleCategory

Defines supported vehicle types.

**Examples**

* Bike
* Car
* SUV
* Cab
* EV

**Attributes**

* vehicle_category_id (PK)
* category_name

### 3. ParkingZone

Represents parking areas within the venue.

**Attributes**

* zone_id (PK)
* zone_name
* description

### 4. ParkingLevel

Represents levels/floors inside a parking zone.

**Attributes**

* level_id (PK)
* zone_id (FK)
* level_name

### 5. ParkingSpot

Represents individual parking spots.

**Attributes**

* spot_id (PK)
* level_id (FK)
* spot_number
* spot_type_id (FK)
* availability_status

### 6. ParkingSpotCategory

Defines the purpose of a parking spot.

**Examples**

* General
* VIP
* Staff
* Exhibitor
* Creator
* Cosplayer
* EV Charging

**Attributes**

* spot_type_id (PK)
* category_name

### 7. AccessCategory

Represents visitor access privileges.

**Examples**

* Regular Visitor
* VIP Guest
* Staff Member
* Exhibitor
* Creator
* Cosplayer

**Attributes**

* access_category_id (PK)
* category_name

### 8. ParkingSession

Tracks each vehicle visit.

**Attributes**

* session_id (PK)
* vehicle_id (FK)
* spot_id (FK)
* access_category_id (FK)
* entry_time
* exit_time
* session_status
* calculated_fee

### 9. ParkingTicket

Stores ticket information issued at entry.

**Attributes**

* ticket_id (PK)
* session_id (FK)
* ticket_number
* issue_time

### 10. Payment

Stores payment details for parking charges.

**Attributes**

* payment_id (PK)
* session_id (FK)
* amount
* payment_time
* payment_status

---

## Relationships

### Vehicle ↔ ParkingSession

* One Vehicle can have many Parking Sessions.
* One Parking Session belongs to one Vehicle.

**Cardinality**
Vehicle (1) ---- (M) ParkingSession

---

### ParkingSpot ↔ ParkingSession

* One Parking Spot can be reused across many sessions.
* One Session uses exactly one Parking Spot.

**Cardinality**
ParkingSpot (1) ---- (M) ParkingSession

---

### ParkingZone ↔ ParkingLevel

* One Zone contains many Levels.
* One Level belongs to one Zone.

**Cardinality**
ParkingZone (1) ---- (M) ParkingLevel

---

### ParkingLevel ↔ ParkingSpot

* One Level contains many Parking Spots.
* One Spot belongs to one Level.

**Cardinality**
ParkingLevel (1) ---- (M) ParkingSpot

---

### ParkingSpotCategory ↔ ParkingSpot

* One Spot Category can be assigned to many Spots.
* One Spot belongs to one Spot Category.

**Cardinality**
ParkingSpotCategory (1) ---- (M) ParkingSpot

---

### VehicleCategory ↔ Vehicle

* One Vehicle Category can contain many Vehicles.
* One Vehicle belongs to one Vehicle Category.

**Cardinality**
VehicleCategory (1) ---- (M) Vehicle

---

### AccessCategory ↔ ParkingSession

* One Access Category can be used by many Sessions.
* One Session has one Access Category.

### ParkingSession ↔ ParkingTicket

* One Session generates one Ticket.
* One Ticket belongs to one Session.
---

### ParkingSession ↔ Payment

* One Session may have one Payment.
* One Payment belongs to one Session.

**Cardinality**
ParkingSession (1) ---- (0..1) Payment

---

## Business Rules Supported

The ERD supports answering:

* What vehicles entered the parking facility?
* What type of vehicle entered?
* Which parking spot was assigned?
* Which zone and level contain the assigned spot?
* Whether the spot is reserved for VIPs, exhibitors, staff, creators, cosplayers, or EV charging.
* Entry and exit timestamps.
* Parking ticket issued for a visit.
* Multiple visits by the same vehicle.
* Reuse of parking spots across different sessions.
* Current occupancy and availability tracking.
* Parking fee calculation per session.
* Payment status tracking.
* Vehicles currently parked inside the venue.

---

## Files Included

* `ERD.jpeg` – Entity Relationship Diagram image
* `README.md` – Project documentation

## Author

Database Design Assignment – Comic-Con India Event Parking Management System
