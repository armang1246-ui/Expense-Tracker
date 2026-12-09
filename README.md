# 💰 Expense Tracker App

A Flutter-based Expense Tracker application that helps users manage their daily income and expenses. The application uses SQLite for storing transaction records and provides a simple password-based login screen.

## 👨‍💻 Developer

**GitHub:** [armang1246-ui](https://github.com/armang1246-ui)

## 📱 Project Overview

Expense Tracker is a personal finance management application developed using Flutter and Dart. It allows users to record income and expenses, monitor their balance, and manage transaction history.

The application includes a password-only login screen and supports Android Emulator and Web Browser platforms.

## ✨ Features

- **Password Login:** Access the application using a default password.
- **Initial Balance:** Starts with Rs. 50,000.
- **Add Income:** Record your income.
- **Add Expenses:** Record daily expenses.
- **Categories:** Organize transactions by category.
- **Transaction History:** View saved income and expense records.
- **Edit Transactions:** Update existing records.
- **Delete Transactions:** Remove unwanted records.
- **Balance Calculation:** Automatically calculates the current balance.
- **Dark Mode:** Switch between light and dark themes.
- **SQLite Database:** Store transaction records locally.
- **Cross-Platform:** Supports Android and Web with the appropriate database configuration.

## 🔐 Login Details

| Field | Value |
|---|---|
| Login Type | Password Only |
| Password | `Arslan123` |
| Email | Not Required |
| Sign Up | Not Available |

**Note:** The current login is a basic demo password check. It is not a secure authentication system.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Application development |
| Dart | Programming language |
| SQLite | Local database |
| sqflite | SQLite database integration |
| sqflite_common_ffi_web | SQLite support for Web |
| Android Studio | Development environment |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
expense_tracker/
│
├── lib/
│   ├── main.dart
│   │
│   └── DATABASE/
│       └── database_helper.dart
│
├── web/
│   ├── index.html
│   ├── sqlite3.wasm
│   └── sqflite_sw.js
│
├── android/
│
├── pubspec.yaml
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/armang1246-ui/YOUR_REPOSITORY_NAME.git
```

Replace `YOUR_REPOSITORY_NAME` with your actual GitHub repository name.

### 2. Open the Project

Open the project folder in Android Studio or Visual Studio Code.

### 3. Install Dependencies

Run:

```bash
flutter pub get
```

### 4. Run on Android Emulator

Start your Android Emulator and execute:

```bash
flutter run
```

### 5. Run on Web Browser

First, install the Web SQLite package:

```bash
dart pub add sqflite_common_ffi_web
```

Generate the required Web database files:

```bash
dart run sqflite_common_ffi_web:setup
```

Then run the application in Chrome:

```bash
flutter run -d chrome
```

**Important:** Web support requires the SQLite Web database factory to be initialized in `main.dart`. The generated `sqlite3.wasm` and `sqflite_sw.js` files should also be included in the project.

## 🗄️ Database Information

The application uses an SQLite database named:

```text
expense.db
```

The `expenses` table stores the following information:

| Column | Data Type | Description |
|---|---|---|
| id | INTEGER | Unique transaction ID |
| title | TEXT | Transaction title |
| amount | REAL | Transaction amount |
| category | TEXT | Transaction category |
| date | TEXT | Transaction date |
| type | TEXT | Income or Expense |

### Database Operations

- Insert transaction
- Retrieve all transactions
- Update transaction
- Delete transaction

On Android, SQLite data is stored locally on the device. On Web, the Web implementation stores its database in browser IndexedDB.

## 📊 Balance Calculation

The application calculates the current balance using:

```text
Current Balance = Opening Balance + Total Income - Total Expenses
```

Example:

```text
Opening Balance = Rs. 50,000
Total Income    = Rs. 10,000
Total Expenses  = Rs. 5,000

Current Balance = Rs. 55,000
```

## 🎯 Project Objectives

1. Develop a simple personal finance management application.
2. Learn Flutter application development.
3. Understand SQLite database integration.
4. Implement CRUD operations.
5. Practice state management and user interface development.
6. Support Android and Web platforms.

## 🚀 Future Improvements

- User authentication with secure password storage.
- Multiple user accounts.
- Income and expense reports.
- Monthly and yearly financial summaries.
- Charts and graphical analysis.
- Export transactions to PDF or Excel.
- Cloud backup and synchronization.
- Budget management and spending limits.

## ⚠️ Current Limitations

- Login uses a hardcoded demo password.
- There is no email authentication or registration.
- Transaction data is stored locally, not synchronized between devices.
- The opening balance is currently defined in the application code.
- Web SQLite support uses an experimental package.

## 📚 Useful Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Documentation](https://dart.dev/guides)
- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [sqflite Package](https://pub.dev/packages/sqflite)
- [sqflite Web Package](https://pub.dev/packages/sqflite_common_ffi_web)

## 📄 License

This project is developed for educational and learning purposes.

---

**Developed with ❤️ using Flutter and Dart.**

**GitHub Profile:** https://github.com/armang1246-ui
