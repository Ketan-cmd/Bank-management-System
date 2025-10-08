# Bank Data Management System

## Overview
The **Bank Data Management System** is a console-based application developed in C++ to manage basic banking operations. This project allows users to create accounts, deposit and withdraw money, and check account information.

## Features
- **Create Account**: Users can create a new bank account with details such as name, father's name, CNIC, phone number, email, and initial deposit.
- **Deposit Amount**: Users can deposit money into their account.
- **Withdraw Amount**: Users can withdraw money from their account, provided they have sufficient balance.
- **Check Account Information**: Users can view their account details, including account number, name, balance, and other personal information.

## How to Run
1. Ensure you have a C++ compiler installed (e.g., `g++`).
2. Compile the program using the following command:
   ```bash
   g++ -o BankManagement project1.cpp
   ```
3. Run the compiled program:
   ```bash
   ./BankManagement
   ```

## File Structure
- `project1.cpp`: Main source code for the application.
- `data.txt`: Stores account information persistently.

## Developer
Developed by **Ketan-cmd**.

## Notes
- Ensure `data.txt` exists in the same directory as the executable to avoid file handling errors.
- The application uses a simple text-based interface for user interaction.

## License
This project is open-source and available under the [MIT License](LICENSE).
