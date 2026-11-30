# Athlone Car Park Management System (ACPS)
**Module:** Object-Oriented Programming (OOP) - Semester 1 Continuous Assessment  
**Language/Platform:** Java 27 (OpenJDK 27 with Preview Features)  

---

## Project Overview
This project is a console-based car park management system developed in Java as part of the Object-Oriented Programming (OOP) continuous assessment. The application manages vehicle parking across multiple zones (Ground Floor, Rooftop, and VIP Underground), calculates hourly parking fees, handles electric vehicle charging surcharges, and enforces a maximum parking capacity using custom exceptions.

---

## Key Features & OOP Concepts

- **Inheritance & Abstraction:**
  - `Vehicle`: Sealed abstract base class defining core vehicle attributes (license plate, zone, entry time) and constructor chaining.
  - `Car`: Subclass representing standard combustion vehicles.
  - `ElectricCar`: Subclass representing electric vehicles, overriding fee calculation to add a charging surcharge when active.
- **Interfaces:**
  - `Billable`: Interface defining the financial contract (`calculateFee`), default receipt formatting, private helper methods, and static notices.
- **Encapsulation & Defensive Programming:**
  - `OwnerProfile`: Custom immutable class using defensive copying for mutable `java.util.Date` fields.
- **Custom Exception Handling:**
  - `CarParkFullException`: Checked exception thrown when attempting to park beyond the 5-vehicle capacity limit.
- **Data Carriers:**
  - `ParkingTicket`: Compact, immutable Java record used for ticket records and reports.
- **Enums:**
  - `ParkingZone`: Enum encapsulating parking zones and their respective hourly rates.
- **Modern Java & Functional Programming:**
  - Varargs for bulk vehicle parking.
  - Lambdas and `Predicate<Vehicle>` for filtering vehicles by zone.
  - Method references (`System.out::println`, `Vehicle::getVehicleSummary`).
  - Enhanced switch expressions and Java preview pattern matching.

---

## Project Structure

- `Billable.java` - Interface for billing and fee calculation
- `Vehicle.java` - Sealed abstract base class
- `Car.java` - Standard combustion vehicle subclass
- `ElectricCar.java` - Electric vehicle subclass with charging surcharge
- `ParkingZone.java` - Enum for parking zones and hourly tariffs
- `ParkingTicket.java` - Record for parking ticket summaries
- `OwnerProfile.java` - Immutable class with defensive copying
- `CarParkFullException.java` - Checked exception for full capacity
- `CarParkSystem.java` - Main driver program and parking system controller

---

## How to Compile and Run

Make sure you have JDK 27 installed.

### Compilation
Open a terminal in the project directory and run:
```bash
javac --release 27 --enable-preview *.java
```

### Execution
Run the main application with preview features enabled:
```bash
java --enable-preview CarParkSystem
```
