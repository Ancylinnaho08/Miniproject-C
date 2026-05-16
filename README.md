# Bank Management System in C

## Overview

This project is a simple **Bank Management System** developed in **C language** using **file handling concepts**.
It allows users to create bank accounts, deposit and withdraw money, delete accounts, and view account details.
All account information is stored permanently in a binary file (`bank.dat`).

---

## Features

* Create a new bank account
* Deposit money
* Withdraw money
* Delete an account
* View a particular account
* View all accounts
* File handling using binary files
* Menu-driven program

---

## Technologies Used

* C Programming
* Structures
* File Handling (`fopen`, `fread`, `fwrite`, `fseek`)
* Binary Files

---

## File Used

* `bank.dat` → Stores all customer account details permanently.

---

## Structure Used

```c
struct clientData {
    unsigned int acctNum;
    char name[30];
    double balance;
};
```

### Structure Members

| Member    | Description     |
| --------- | --------------- |
| `acctNum` | Account number  |
| `name`    | Customer name   |
| `balance` | Account balance |

---

## Functions Used

| Function          | Purpose                         |
| ----------------- | ------------------------------- |
| `menu()`          | Displays menu options           |
| `createAccount()` | Creates a new account           |
| `deposit()`       | Deposits money                  |
| `withdraw()`      | Withdraws money                 |
| `deleteAccount()` | Deletes an account              |
| `viewAccount()`   | Displays single account details |
| `viewAll()`       | Displays all accounts           |

---

## How the Program Works

1. Program opens or creates `bank.dat`
2. User selects an option from the menu
3. Corresponding operation is performed
4. Data is updated in the file permanently
5. Program continues until user selects Exit

---

## Sample Menu

```text
===== BANK SYSTEM =====
1. Create Account
2. Deposit
3. Withdraw
4. Delete Account
5. View Account
6. View All
7. Exit
```

---

## Sample Output

```text
Enter account number: 1
Enter name: John
Enter initial balance: 5000

Account created successfully
```

```text
Enter amount to deposit: 1000
Deposit successful! Balance: 6000.00
```

---

## Concepts Covered

* Structures in C
* File handling
* Random file access
* Binary file operations
* Functions
* Menu-driven programming

---

## Advantages

* Simple and easy to understand
* Permanent data storage
* Efficient account management
* Beginner-friendly project

---

## Limitations

* Supports only 100 accounts
* No password/security system
* Name input supports only single word

---

## Future Enhancements

* Add login authentication
* Support full names with spaces
* Add transaction history
* Improve user interface
* Add interest calculation feature

---

## Conclusion

This project demonstrates how **file handling and structures** can be used in C to build a basic banking application. It is useful for beginners to understand real-time data storage and management concepts in C programming.
