<div align="center">

# 📦 Benz Stock

### Business Inventory Management Application

[![Flutter](https://img.shields.io/badge/Flutter-3.10+-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Dart](https://img.shields.io/badge/Dart-3.0+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](LICENSE)

<p align="center">
  <img src="assets/images/app_icon.png" alt="Benz Stock Logo" width="120" height="120">
</p>

**A comprehensive business management solution for small and medium enterprises to manage inventory, sales, customers, and generate detailed reports.**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Architecture](#-architecture) • [Installation](#-installation) • [Developer](#-developer)

---

</div>

## ✨ Features

<table>
<tr>
<td width="50%">

### 📊 Dashboard
- Real-time business statistics
- Today's & monthly sales overview
- Low stock alerts
- Quick actions for common tasks
- Getting started guide for new users

### 📦 Inventory Management
- Add, edit, delete products
- Track stock levels
- Low stock threshold alerts
- Category management
- Stock ledger history

### 👥 Customer Management
- Customer database
- Balance tracking (credit/debit)
- Transaction history
- Click-to-call phone numbers
- Customer ledger reports

</td>
<td width="50%">

### 💰 Sales & Billing
- Create sales with multiple items
- Walk-in & registered customers
- Payment tracking (full/partial)
- Invoice generation (PDF)
- Sales history with filters

### 📈 Reports & Analytics
- Sales reports with charts
- Stock reports
- Payment reports
- Date range filtering
- Visual analytics with FL Chart

### 🔐 Admin Features
- User management (web panel)
- KYC verification system
- Subscription management
- Block/unblock users
- Developer settings

</td>
</tr>
</table>

---

## 🛠 Tech Stack

<div align="center">

| Category | Technology |
|----------|------------|
| **Framework** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) |
| **Language** | ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) |
| **Backend** | ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| **Database** | ![Firestore](https://img.shields.io/badge/Cloud_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| **Auth** | ![Firebase Auth](https://img.shields.io/badge/Firebase_Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| **State Management** | ![Riverpod](https://img.shields.io/badge/Riverpod-0553B1?style=flat-square&logo=riverpod&logoColor=white) |
| **Navigation** | ![GoRouter](https://img.shields.io/badge/GoRouter-02569B?style=flat-square&logo=flutter&logoColor=white) |
| **Charts** | ![FL Chart](https://img.shields.io/badge/FL_Chart-FF6B6B?style=flat-square&logo=chart.js&logoColor=white) |
| **PDF** | ![PDF](https://img.shields.io/badge/PDF_Generation-E53935?style=flat-square&logo=adobe-acrobat-reader&logoColor=white) |

</div>

### 📦 Dependencies

```yaml
# Core
flutter_riverpod: ^2.6.1      # State Management
go_router: ^14.6.2            # Navigation
rxdart: ^0.28.0               # Stream Combining

# Firebase
firebase_core: ^3.8.1
firebase_auth: ^5.3.4
cloud_firestore: ^5.6.0
google_sign_in: ^6.2.2

# UI Components
fl_chart: ^0.69.2             # Charts & Graphs
google_fonts: ^6.2.1          # Typography
flutter_slidable: ^3.1.1      # Swipe Actions
intl: ^0.20.1                 # Internationalization

# Utilities
pdf: ^3.11.2                  # PDF Generation
printing: ^5.14.2             # PDF Printing
url_launcher: ^6.2.6          # External Links
shared_preferences: ^2.3.4    # Local Storage
connectivity_plus: ^6.1.1     # Network Status
uuid: ^4.5.1                  # Unique IDs
```

---

## 🏗 Architecture

```
lib/
├── 📁 core/
│   ├── 📁 constants/         # App constants
│   ├── 📁 router/            # GoRouter configuration
│   ├── 📁 services/          # Invoice service, etc.
│   └── 📁 theme/             # App theme (light/dark)
│
├── 📁 data/
│   └── 📁 models/            # Data models (Firestore)
│       ├── customer_model.dart
│       ├── product_model.dart
│       ├── sale_model.dart
│       └── payment_model.dart
│
├── 📁 domain/
│   └── 📁 entities/          # Business entities
│       ├── app_user.dart
│       ├── business.dart
│       ├── customer.dart
│       ├── product.dart
│       └── sale.dart
│
├── 📁 presentation/
│   ├── 📁 providers/         # Riverpod providers
│   │   └── auth_provider.dart
│   │
│   └── 📁 screens/           # UI Screens
│       ├── 📁 admin/         # Admin panel (web)
│       ├── 📁 auth/          # Login, Register
│       ├── 📁 customers/     # Customer management
│       ├── 📁 dashboard/     # Main dashboard
│       ├── 📁 home/          # Home with navigation
│       ├── 📁 kyc/           # KYC verification
│       ├── 📁 products/      # Product management
│       ├── 📁 reports/       # Analytics & reports
│       ├── 📁 sales/         # Sales management
│       └── 📁 profile/       # User profile
│
├── firebase_options.dart     # Firebase config
└── main.dart                 # App entry point
```

---

## 📱 Platforms

| Platform | Status | Notes |
|----------|--------|-------|
| 📱 **Android** | ✅ Supported | Primary platform |
| 🌐 **Web** | ✅ Supported | Admin panel only |
| 🍎 **iOS** | 🔄 Planned | Future release |

---

## ⚙️ Installation

### Prerequisites

- Flutter SDK 3.10+
- Dart SDK 3.0+
- Firebase project setup
- Android Studio / VS Code

### Setup Steps

```bash
# 1. Clone the repository
git clone https://github.com/MADxGUNMAN/benz-stock.git
cd benz-stock

# 2. Install dependencies
flutter pub get

# 3. Configure Firebase
# Add your google-services.json to android/app/
# Add your GoogleService-Info.plist to ios/Runner/

# 4. Run the app
flutter run

# 5. Build release APK
flutter build apk --release

# 6. Build for web (admin panel)
flutter build web
```

---

## 🔒 Security Features

- 🔐 **Firebase Authentication** - Email & Google Sign-In
- 📋 **KYC Verification** - User verification before access
- 👮 **Role-based Access** - Admin & User roles
- 🚫 **User Blocking** - Block malicious users
- 📅 **Subscription System** - Time-limited access control

---

## 📊 Business Model

| Plan | Price | Duration | Features |
|------|-------|----------|----------|
| **Standard** | ₹1,000 | 1 Year | Full app access |

---

## 🎨 Theme

The app supports both **Light** and **Dark** themes with a modern, professional design:

- **Primary Color**: `#6366F1` (Indigo)
- **Secondary Color**: `#8B5CF6` (Purple)
- **Accent Color**: `#EC4899` (Pink)

---

## 📈 Performance Optimizations

- ✅ Combined StreamBuilders using RxDart
- ✅ Lazy loading for report tabs
- ✅ Skeleton loading states
- ✅ Efficient Firestore queries
- ✅ Optimized widget rebuilds

---

## 👨‍💻 Developer

<div align="center">

<img src="https://avatars.githubusercontent.com/MADxGUNMAN" alt="Developer" width="150" style="border-radius: 50%;">

### **Ansari Souaib S**

*Full Stack Developer | Flutter & Firebase Expert*

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MADxGUNMAN)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ansarisouaib)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/sohaib_.908)
[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://twitter.com/MADxGUNMAN)
[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white)](https://ansarisouaib.in)

📧 **Contact**: [WhatsApp](https://wa.me/6359463987)

</div>

---

## 📄 License

```
Copyright © 2025 Ansari Souaib S. All rights reserved.

This software is proprietary and confidential. Unauthorized copying,
distribution, or use of this software, via any medium, is strictly prohibited.
```

---

<div align="center">

### Made with ❤️ in India

**Version 1.0.2** | Built with Flutter 💙

</div>
