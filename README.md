# Online-Shop (Go Web Application)

A lightweight and multifunctional e-commerce web application written in pure Go. The project includes an authentication system, product catalog, shopping cart, checkout process, and Telegram bot integration.

---

## Key Features
* **Authentication:** Secure user registration, login, and profile management.
* **Catalog & Products:** Browse and add products.
* **Cart & Checkout:** Add items to the shopping cart and complete orders.
* **Telegram Bot:** Built-in module for notifications and management via bot.
* **Containerization:** Ready-to-use `Dockerfile` for quick deployment.

## Tech Stack
* **Backend:** Go
* **Database:** SQLite
* **Containers:** Docker

---

## Getting Started

1. **Clone the repository**
```bash
git clone https://github.com/MZ-DevCode/Online-Shop.git
cd Online-Shop
```

2. **Install dependencies**
```bash
go mod tidy
```

3. **Build and run**

* **Linux / macOS:**
```bash
go build -o shop ./cmd/main.go
./shop
```

* **Windows (PowerShell / CMD):**
```powershell
go build -o shop.exe ./cmd/main.go
.\shop.exe
```

4. **Open the application**
Navigate to http://localhost:8080 in your browser.

