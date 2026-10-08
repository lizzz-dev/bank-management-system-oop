# 🏦 Bank Management System — C++ OOP Architecture

<div align="center">

[![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![Paradigm](https://img.shields.io/badge/Paradigm-Object--Oriented_Programming-orange?style=for-the-badge)](#system-architecture)
[![Storage](https://img.shields.io/badge/Persistence-File_Handling_(fstream)-4E73DF?style=for-the-badge)](#file-persistence)
[![Platform](https://img.shields.io/badge/Platform-Windows_Console-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#build--execution)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br />

**A robust, console-based banking management and transaction processing system.**  
*Engineered in modern C++ utilizing clean encapsulation, data abstraction, record management, and persistent file storage.*

[**Explore Code (`src/`) →**](src/bank_management_system.cpp) • [**View Technical Report (`docs/`) →**](docs/bank_management_system_report.docx)

</div>

---

## 📌 Executive Summary

The **Bank Management System** is an Object-Oriented Programming (OOP) software system designed to simulate modern retail banking operations. It demonstrates core software engineering tenets: **encapsulation**, **modular class architecture**, **dynamic memory handling**, and **robust persistent state synchronization** through native C++ file streams (`fstream`).

---

## ✨ Core System Features

* 🔐 **Administrative Authentication**: Secure sign-up and password-protected authentication loop before granting access to core operations.
* 👤 **Account Lifecycle Management**: New account creation with ID generation, holder name, email, contact telephone, and opening balance.
* 💳 **Transaction Processing**: Atomic deposits and balance-verified withdrawals preventing negative overdraft scenarios.
* 🔍 **Multi-Parameter Search**: Instant account lookups by unique Customer ID or Account Holder Name.
* 📝 **In-Place Record Updates**: Administrative modification of contact parameters and account ownership details.
* 🗑️ **Account De-registration**: Safe account termination and memory realignment.
* 💾 **Persistent Disk Storage**: Automated serialization and deserialization to `data.txt`, preserving all account ledgers between runtime sessions.

---

## 🏛️ System Architecture

```mermaid
classDiagram
    class Bank {
        -string username
        -int password
        -int total
        -struct person person[100]
        -const string dataFileName
        +start() void
        +signUp() void
        +login() void
        +choice() void
        +Data() void
        +show() void
        +update() void
        +search() void
        +transactions() void
        +del() void
        +readDataFromFile() void
        +writeDataToFile() void
    }
```

---

## 📂 Project Structure

```text
bank-management-system-oop/
├── docs/
│   └── bank_management_system_report.docx  # Comprehensive academic project report
├── src/
│   └── bank_management_system.cpp         # Complete C++ OOP implementation
├── .gitignore                              # Git exclusion rules for compiled binaries & data
└── README.md                               # Project documentation & portfolio case study
```

---

## 🚀 Build & Execution

### Prerequisites
* GCC / G++ (MinGW on Windows) or MSVC Compiler

### Compilation
```bash
# Clone the repository
git clone https://github.com/lizzz-dev/bank-management-system-oop.git
cd bank-management-system-oop

# Compile the source code
g++ -std=c++11 -O2 src/bank_management_system.cpp -o BankSystem.exe

# Run the executable
./BankSystem.exe
```

---

## 👩‍💻 Author

**Leeza Nawaz**  
*Creative Frontend & AI/Software Engineer*  
* **GitHub**: [@lizzz-dev](https://github.com/lizzz-dev)  
* **Repository**: [lizzz-dev/bank-management-system-oop](https://github.com/lizzz-dev/bank-management-system-oop)
