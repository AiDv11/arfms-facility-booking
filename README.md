# ARFMS — Facility Booking & Management System

A Windows desktop application for managing campus facility bookings,
accommodation and maintenance. Built with C# and .NET 8 Windows Forms, backed by
Microsoft SQL Server.

**University group assignment · August 2025 · Group 17**

---

## My contribution

I built the **Student module** — the student-facing side of the system:

- Browsing and searching available facilities
- Submitting booking requests
- Viewing booking status and generated receipts
- Logging repair and maintenance requests

Data access goes through `DB.cs`, the shared ADO.NET connection layer, using
parameterised queries against SQL Server.

The Receptionist, Manager and Maintenance modules were built by my teammates.

---

## Tech

- **Language:** C# (.NET 8)
- **UI:** Windows Forms
- **Database:** Microsoft SQL Server via ADO.NET
- **IDE:** Visual Studio

## Running it

1. Open `reciption2.sln` in Visual Studio
2. Update the connection string in `App.config` to point at your SQL Server instance
3. Build and run

> Requires Windows — Windows Forms is not cross-platform.
