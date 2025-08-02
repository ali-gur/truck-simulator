# 🚚 CMPE Truck Simulator – Project 1

This Java project simulates a **truck fleet management system** where trucks are distributed across parking lots and assigned loading tasks based on their capacity and readiness. It was developed as part of the CMPE250 Data Structures and Algorithms course at Boğaziçi University.

## 🛠️ Project Concept

Your company manages a fleet of trucks across various parking lots. Each truck has a unique ID and capacity. Each parking lot is defined by a *capacity constraint* and a maximum *truck limit*, and it contains two sections:
- **Waiting section**: Trucks are added here first.
- **Ready section**: Trucks are eligible to take on loads once moved here.

The goal is to simulate efficient truck assignment, loading, unloading, and parking lot transitions.

## 📦 Features & Operations

- 🅿️ **Parking Lot Management**: Create or delete parking lots with defined constraints and limits.
- 🚛 **Truck Insertion**: Add trucks and automatically assign them to the appropriate lot based on remaining capacity.
- ✅ **Mark Trucks Ready**: Move waiting trucks to the ready section to prepare them for loading.
- 📥 **Load Distribution**: Assign loads to ready trucks fairly and efficiently, handle unloading and moving accordingly.
- 📊 **Count Command**: Count all trucks in lots with a greater capacity constraint than a given value.

## ⚙️ Data Structures

- AVL Tree: Used to efficiently find and manage parking lots by their capacity constraint.
- Queue: To maintain order of arrival in waiting sections.
- Stack: To temporarily hold unloading trucks.
- Custom Classes:
  - `Truck.java`: Manages truck properties and transitions
  - `ParkingLot.java`: Handles internal lot logic
  - `AVLTree.java`: Efficient search and ordering of lots
  - `Queue.java`, `Stack.java`: Custom-built using `ArrayList` (no `java.util.*` usage)
  - `Main.java`: Orchestrates command parsing and file I/O

## 📁 Execution

The system parses a list of input commands and produces structured log output for each operation in `output.txt`.

This simulation emphasizes:
- Deterministic and fair truck scheduling
- Resource-constrained decision making
- Efficient custom data structures within Java limitations (no built-in collections except `ArrayList`)
