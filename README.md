# BankSystem

A console banking system in C++, written for a fundamental programming course at university. It models a bank with three kinds of user (admin, employee, client), keeps records in text files, and handles deposits, withdrawals, transfers, visa balances and monthly updates.

## What it does

- Sign in as an admin, an employee or a client, each with its own menu.
- Clients: check balance, deposit, withdraw, transfer money to another client, and see their visa.
- Employees: add and manage clients, review their accounts.
- Admin: manage employees and admins on top of the employee menu, including salary and benefits.
- Monthly update pass: applies interest and benefit calculations per role.
- Input is validated and errors are thrown as `runtime_error`, caught at the top level so the program does not crash.

## Object-oriented structure

| Type | Role |
|---|---|
| `Person` | Abstract base class: id, name, password, and pure virtual `printDetails`, `calculateBenefits`, `applyMonthlyUpdate`, `display`, `updateFile` |
| `Client : Person` | Balance, deposit, withdraw, `transferTo(Client*)`, visa, file save/update |
| `Employee : Person` | Salary, client list, benefits, file save/update |
| `Admin : Employee` | Adds employee and admin management |
| `Visa` | Visa id, balance, transfer count |
| `Transaction` | Struct plus a `TransactionType` enum: deposit, withdraw, transfer out, transfer in, interest |
| `Screens` | Static menu functions for login, client, employee and admin screens |
| `AdminManager`, `RunApp`, `FileHelper` | Admin operations, application loop, and file helpers |

Runtime polymorphism is used throughout: menus hold `Person*` pointers and call the virtual methods, so the same call behaves differently for a client, an employee or an admin. Destructors are virtual so the `delete` calls on those pointers are safe.

## File handling

- Records live in `Clients.txt`, `Employees.txt` and `Admins.txt`.
- New records are appended with `ofstream`.
- Updates rewrite the file: read the original, write to `temp.txt`, then `remove` the original and `rename` the temp file, so a record can be edited without loading everything into memory first.
- Note: `main()` clears the three text files and seeds demo users on every run, so each launch starts from a clean state.

## Build and run

The project is a Visual Studio C++ project (`Banck_System.vcxproj`). Open the solution in Visual Studio and run it, or compile the single source file with any C++17 compiler:

```bash
g++ -std=c++17 Banck_System.cpp -o bank
./bank
```

The login screen reads from standard input; the seed accounts created in `main()` are printed in the source if you want to try it.

Written for a first programming course; kept as evidence of the fundamentals rather than as production code.
