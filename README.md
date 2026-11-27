# C_Sharp_Project🏨 Hotel Management System

A Windows desktop application for managing day-to-day hotel operations: staff accounts, employees, rooms, guest check-in/check-out and payment. Built with C# and Windows Forms on .NET 10, using Microsoft SQL Server for storage.

The app has two role-based dashboards, Admin and Receptionist, each exposing only the screens that role needs.

Features
🔐 Authentication & Roles
Login with User ID + Password
Role-based redirect after login (Admin → Admin dashboard, Receptionist → Receptionist dashboard)
Show/hide password toggle and a Clear button on the login form
Welcome splash screen with Login / Exit

👤 Admin
Module	Capabilities
Manage Users	Add, update, delete, search (by ID or name) and list system users; assign Admin or Receptionist role
Employees	Add, update, delete, search and list hotel staff (Accountant, Chef, Room Service, Security Guard, Cleaner) with gender, date of birth, salary and phone
Rooms	Full CRUD for rooms: number, name, type and status

🛎️ Receptionist
Module	Capabilities
Rooms	Read-only room list with search
Check-In	Register a guest (ID, name, phone, address, room number, room type, check-in date); update or cancel a check-in; search records
Check-Out	View checked-in guests, search, and proceed to payment
Payment	Choose a payment method: bKash, Nagad, Bank Card or Cash
Tech Stack
Component	Technology
Language	C# (nullable reference types and implicit usings enabled)
Framework	.NET 10 (net10.0-windows)
UI	Windows Forms (WinForms)
Database	Microsoft SQL Server / SQL Server Express
Data access	Microsoft.Data.SqlClient 6.1.4 (ADO.NET SqlDataAdapter / SqlCommand)
IDE	Visual Studio 2022 or later (.slnx solution format)
Project Structure
HotelManagementSystem/
├── HotelManagementSystem.slnx
└── HotelManagementSystem/
    ├── Program.cs              # Entry point, launches Welcome form
    ├── DbHelper.cs             # Shared SQL connection + query helpers
    ├── LoginUserInfo.cs        # Static holder for the logged-in user (ID, Name, Role)
    │
    ├── Welcome.cs              # Splash / landing screen
    ├── Login.cs                # Authentication + role routing
    │
    ├── Admin.cs                # Admin dashboard
    ├── ManageUser.cs           # User account management
    ├── Employees.cs            # Employee management
    ├── ARoom.cs                # Room management (Admin)
    │
    ├── Receptionist.cs         # Receptionist dashboard
    ├── RRoom.cs                # Room viewer (Receptionist)
    ├── CheckIn.cs              # Guest check-in
    ├── CheckOut.cs             # Guest check-out
    ├── Payment.cs              # Payment method selection
    │
    ├── Resources/              # Images used by the UI
    └── Properties/             # Resource designer files
