# Employee Management System (C++)

A console-based **Employee Management System** implemented in C++ using core data structures and algorithms, including a **Binary Search Tree (BST)** for employee records, **Dijkstra's shortest path algorithm** for branch routing, and file-based persistence.

## Features
- **Authentication:** Console login screen protecting employee records.
- **CRUD Operations (BST-backed):**
  - Add new employees
  - Search employee by ID
  - Edit employee details
  - Delete employee record
  - Display all employees (in-order traversal)
- **Department Search:** Filter employees by department.
- **Salary Slip Generation:** Pre-configured salary mapping by role (Manager, Team Lead, Senior/Junior Developer, HR, Finance, Sales, Marketing, Intern).
- **Employee Transfer & Branch Visit:** Graph-based shortest-path routing between branches using **Dijkstra's algorithm**.
- **File Persistence:** Loads and saves employee records cleanly via `fstream`.

## Data Structures & Algorithms Used
| Component | Structure / Algorithm |
| :--- | :--- |
| Employee storage & lookup | Binary Search Tree (`BSTNode`) |
| Role-to-salary mapping | `std::unordered_map` |
| Branch network routing | Weighted graph + Dijkstra's algorithm |
| Persistent storage | File I/O (`ifstream` / `ofstream`) |

## Build & Run (Windows / MinGW)
> Note: This program uses Windows console headers (`<conio.h>`, `<windows.h>`).

```bash
g++ -std=c++17 employeemanagement.cpp -o employee_management
./employee_management
```

## Author
**Aar Raisatunnesa Hridika** — [@aar-raisatunnesa-hridika](https://github.com/aar-raisatunnesa-hridika)
