# Moon POS

An advanced, Electron-based Point of Sale (POS) system designed for high-volume restaurant environments. Built with Laravel, React, and Electron to bridge the gap between web management and native hardware integration.

![Laravel](https://img.shields.io/badge/Laravel-11-red)
![Electron](https://img.shields.io/badge/Electron-blue)
![React](https://img.shields.io/badge/React-18-cyan)

## 📋 Demo Credentials

> **Note:** All user accounts and information are for testing purposes only.

| Role            | PIN    |
| :-------------- | :----- |
| **Super Admin** | `8888` |
| **Cashier**     | `7777` |
| **Waiter 1**    | `2222` |
| **Waiter 2**    | `1111` |
| **Waiter 3**    | `3333` |

## 🛠️ Installation

1. **Clone the repository**

```bash
git clone https://github.com/eleanortefera/moonpos.git
cd moonpos
```

2. **Install and run the desktop app**

Download and install the Moon POS Desktop App (.exe) on your system.

## 📱 Usage Guide

### For Waiters

1. **Login:** Enter your 4-digit PIN.
2. **Dashboard:** Click your assigned zone tab (e.g., "Waiter 1").
3. **Open Order:** Click an available table to start an order.
4. **Manage Order:** Click an active table to add items.
5. **Checkout:** Click "Checkout" to print the receipt and mark the order as paid.

   * *Note:* You can also access other waiters' tables to assist them. The receipt will print your name as the server.

### Printing Setup

1. Ensure a thermal printer is installed on your operating system.
2. Sign in as admin and go to **Admin Settings → Printers** to select your default printer.
3. The Electron app will handle printing automatically.

## License

The MIT License (MIT).

## 👨‍💻 Developer

**Developer:** Eleanor Tefera
**Portfolio:** [https://elcreates.com](https://elcreates.com)

*Built with ❤️ using Laravel, React, Inertia, and Electron.*
