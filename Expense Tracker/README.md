# 💰 Smart Expense Tracker – Android Application

A modern and user-friendly Android application designed to help users manage their personal finances efficiently. Track daily income and expenses, manage budgets, monitor savings goals, and analyze spending habits through interactive charts and reports.

## 📱 Project Overview

**Smart Expense Tracker** is a personal finance management application developed using Kotlin and Jetpack Compose. It provides a simple and secure platform for managing financial transactions with Firebase integration.

## ✨ Features

### 🔐 Authentication
- User Registration and Login
- Firebase Authentication
- Forgot Password
- User Profile Management
- Secure Logout

### 📊 Dashboard
- Total Balance Overview
- Total Income and Expenses
- Monthly Savings
- Recent Transactions
- Interactive Financial Charts

### 💵 Income Management
- Add, Edit, and Delete Income
- Multiple Income Categories
- Track Income by Date
- View Income History

### 💸 Expense Management
- Add, Edit, and Delete Expenses
- Categorize Daily Expenses
- Track Payment Methods
- View Transaction History

### 📅 Budget Management
- Set Monthly Budgets
- Category-wise Budget Tracking
- Budget Usage Progress
- Remaining Budget Calculation
- Budget Limit Alerts

### 📈 Reports & Analytics
- Daily, Weekly, Monthly, and Yearly Reports
- Income vs Expense Comparison
- Category-wise Spending Analysis
- Interactive Pie Charts
- Financial Bar Charts
- Export Reports as PDF and CSV

### 🚀 Additional Features
- Transaction Search and Filters
- Dark Mode and Light Mode
- Notifications and Reminders
- Data Backup and Restore
- Recurring Expenses
- Savings Goal Tracking

## 🎨 UI/UX Design

- Modern Material Design 3
- Clean and Minimal Interface
- Premium Financial Dashboard
- Attractive Dashboard Cards
- Smooth Navigation and Animations
- Responsive Android Layouts
- Consistent Colors and Typography

## 🧭 Bottom Navigation

The application includes five main navigation sections:

1. **Home** – Financial overview and dashboard.
2. **Transactions** – View and manage income and expenses.
3. **Add (+)** – Quickly add new transactions.
4. **Reports** – Analyze financial activities.
5. **Profile** – Manage account and application settings.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Programming Language |
| Jetpack Compose | UI Development |
| Material Design 3 | UI Components |
| Firebase Authentication | User Authentication |
| Firebase Firestore | Cloud Database |
| Room Database | Local Database (if implemented) |
| MVVM | Application Architecture |
| Compose Charts | Data Visualization |
| Android Studio | Development Environment |
| Gradle | Build Automation |

## 🗄️ Database Structure

The application uses Firebase Firestore to organize financial information.

**Collections:**
- `Users` – User account information.
- `Income` – Income transaction records.
- `Expenses` – Expense transaction records.
- `Categories` – Income and expense categories.
- `Budgets` – Monthly and category-wise budgets.
- `SavingsGoals` – User savings targets.
- `RecurringTransactions` – Repeated financial transactions.

Each financial record is associated with the authenticated user's UID to maintain data separation.

## 🔒 Security

- Firebase Authentication.
- Firestore Security Rules.
- User-specific financial records.
- Input validation.
- Protection against unauthorized database access.

## 📂 Project Structure

```text
SmartExpenseTracker/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/example/expense_tracker/
│           │       ├── data/
│           │       │   ├── model/
│           │       │   ├── repository/
│           │       │   └── local/
│           │       │
│           │       ├── ui/
│           │       │   ├── screens/
│           │       │   ├── components/
│           │       │   └── theme/
│           │       │
│           │       ├── viewmodel/
│           │       ├── navigation/
│           │       └── MainActivity.kt
│           │
│           └── AndroidManifest.xml
│
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Android Studio
- JDK 17 or compatible version
- Android SDK
- Kotlin
- Firebase Account

### Steps to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/SmartExpenseTracker.git
```

2. Open the project in Android Studio.

3. Create a Firebase project in the [Firebase Console](https://console.firebase.google.com/).

4. Register your Android application in Firebase.

5. Download the `google-services.json` file.

6. Place the file inside the `app/` directory.

7. Enable Firebase Authentication and Firestore Database.

8. Sync the Gradle files.

9. Run the application on an Android emulator or physical device.

## 📦 Build APK

To generate a debug APK:

```bash
./gradlew assembleDebug
```

For Windows:

```bash
gradlew.bat assembleDebug
```

The APK will be generated inside:

```text
app/build/outputs/apk/debug/
```

## 🧪 Testing

Test the following application features:

- User Registration and Login
- Password Reset
- Income CRUD Operations
- Expense CRUD Operations
- Budget Management
- Transaction Filtering
- Financial Reports
- Firebase Data Synchronization
- User Data Security
- Dark and Light Themes

## 🚀 Future Enhancements

- AI-powered spending insights.
- Smart expense predictions.
- Multi-currency support.
- Biometric Authentication.
- Automatic Bank Transaction Tracking.
- Advanced Financial Analytics.

## 👨‍💻 Developer

**Developed by:** Gowtham M