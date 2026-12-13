# SOSync – Smart Emergency Response System

**Java Backend | JDBC | MySQL**

SOSync is a Smart Emergency Response System designed to manage emergency incidents, response units, and hospitals through a centralized application.

This Java console-based backend demonstrates how emergency records can be created, managed, prioritized, and coordinated using Java and a MySQL database.

## Features

### 1. Emergency Management
- Register new emergencies.
- View all emergency records.
- Search emergencies by ID or type.
- Update emergency details and status.
- Delete emergency records.
- Filter emergencies by priority.
- Display critical emergencies first.

### 2. Response Unit Management
- Add response units such as ambulances and fire trucks.
- View registered response units.
- Assign response units to emergencies.
- Update unit availability.

### 3. Hospital Management
- Register hospitals with their locations, capacities, and facilities.
- View all hospitals.
- Search hospitals by name.
- Recommend hospitals based on emergency requirements.

### 4. Additional Functionality
- CSV import and export for emergency records.
- Multithreading using Java Threads.
- Emergency status history.
- Database transactions and rollback handling.
- Custom exception handling.
- Collections, Streams, and PriorityQueue.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Backend application |
| JDBC | Database connectivity |
| MySQL | Relational database |
| MySQL Connector/J | JDBC driver |
| CSV | Data import and export |
| VS Code | Development environment |

## Project Structure

```text
sosync_java1/
│
├── src/
│   └── com/sosync/
│       ├── app/
│       │   └── Main.java
│       ├── dao/
│       │   ├── EmergencyDAO.java
│       │   ├── HospitalDAO.java
│       │   └── ResponseUnitDAO.java
│       ├── exception/
│       │   └── EmergencyNotFoundException.java
│       ├── model/
│       │   ├── Emergency.java
│       │   ├── Hospital.java
│       │   └── ResponseUnit.java
│       ├── thread/
│       │   └── EmergencyNotifier.java
│       └── util/
│           ├── ConsoleUtil.java
│           ├── CSVUtil.java
│           └── DBConnection.java
│
├── lib/
│   └── mysql-connector-j-26.10.0.jar
│
├── sql/
│   └── schema.sql
│
├── emergencies_test.csv
└── README.md
```

## Database Setup

1. Install and start MySQL Server.
2. Open MySQL Workbench or MySQL command line.
3. Execute the SQL script located at:

The script creates the `sosync_java` database and the following tables:

- `emergencies`
- `response_units`
- `hospitals`
- `emergency_assignments`
- `status_history`

## Database Configuration

The database connection is configured in:

```text
src/com/sosync/util/DBConnection.java
```

The application uses the following connection settings:

- Database: `sosync_java`
- Host: `localhost`
- Port: `3306`
- Username: `root`
- Password: Read from the `SOSYNC_DB_PASSWORD` environment variable.

Set your MySQL password in PowerShell before running the application:

```powershell
$env:SOSYNC_DB_PASSWORD = "YOUR_MYSQL_PASSWORD"
```

Replace the placeholder with your actual MySQL password.

**Security note:** Never commit your actual database password or private credentials to GitHub.

## How to Run

Open PowerShell in the `sosync_java1` project directory.

### 1. Compile the Java files

```powershell
javac -cp "lib/*" -d bin (Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { $_.FullName })
```

### 2. Run the application

```powershell
java -cp "bin;lib/*" com.sosync.app.Main
```

Make sure MySQL is running and the database password environment variable is set before execution.

## Application Workflow

```text
Register Emergency
        |
        v
Prioritize Emergency
        |
        v
Assign Response Unit
        |
        v
Recommend Suitable Hospital
        |
        v
Update Emergency Status
        |
        v
Maintain Response History
```

## Future Enhancements

- Integration with the SOSync React frontend.
- REST API development.
- Real-time emergency tracking.
- Live GPS integration.
- Secure authentication and role-based access.
- Integration with verified hospital and emergency-service data.

## Project Information

**Project:** SOSync – Smart Emergency Response System  
**Backend:** Java  
**Database:** MySQL  
**Architecture:** DAO-based application structure

---

*SOSync aims to demonstrate how software technologies can support organized emergency management and response coordination.*
