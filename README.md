# 🛒 E-Commerce ASP.NET Core Web API

A modular, RESTful backend API for an E-Commerce platform built with **ASP.NET Core Web API**, **Entity Framework Core**, and **SQL Server**. It covers the full order lifecycle—from customer management and shopping carts to payments, cancellations, automated refunds, and verified product reviews.

---

## ✨ Key Features

- **Customer & Address Management** – Registration, profile updates, and multiple shipping addresses per customer.
- **Product Catalog** – Category and product management with stock tracking (`StockQuantity`).
- **Shopping Cart** – Add, update, and remove cart items with real-time pricing calculation.
- **Order Processing** – Order placement, status tracking, and automatic stock deduction.
- **Payment Module & Background Service** – Online/COD payment processing, email notifications (`EmailService`), and automated handling of pending payments via `PendingPaymentService`.
- **Order Cancellation** – Customer cancellation requests, admin approval workflow, automatic stock restoration, and email alerts.
- **Refund Module & Background Service** – Eligible refund tracking, simulated payment gateway integration, manual admin reprocessing, and automated retry for pending/failed refunds every 5 minutes via `RefundProcessingBackgroundService`.
- **Verified User Feedback** – Customers can rate (1–5) and review only products from **Delivered** orders, preventing duplicate or fake reviews. Includes average rating calculation.
- **Standardized Responses** – Consistent `ApiResponse<T>` wrapper across all endpoints.

---

## 🛠️ Tech Stack

| Category            | Technology                                                                    |
| ------------------- | ----------------------------------------------------------------------------- |
| **Framework**       | ASP.NET Core Web API (.NET)                                                   |
| **ORM**             | Entity Framework Core                                                         |
| **Database**        | SQL Server                                                                    |
| **API Docs**        | Swagger / OpenAPI                                                             |
| **Architecture**    | N-Layer (Controllers → Services → DbContext) with DTOs & Dependency Injection |
| **Background Jobs** | `BackgroundService` (`IHostedService`)                                        |

---

## 📁 Project Structure

```text
ECommerceApp/
├── Controllers/          # REST API endpoints (Customers, Products, Orders, Payments, Cancellations, Refunds, Feedback, etc.)
├── Data/                 # ApplicationDbContext & EF Core configurations
├── DTOs/                 # Request & Response Data Transfer Objects grouped by module
│   ├── CancellationDTOs/
│   ├── FeedbackDTOs/
│   └── RefundDTOs/
├── Models/               # Domain entities & enums (OrderStatus, PaymentStatus, RefundStatus, etc.)
├── Services/             # Business logic & background services
│   ├── EmailService.cs
│   ├── PendingPaymentService.cs
│   └── RefundProcessingBackgroundService.cs
├── appsettings.json      # Database & SMTP configuration
└── Program.cs            # DI container & middleware pipeline
```

---

## 🔗 Core API Endpoints Overview

### Cancellations (`/api/Cancellations`)

- `POST /RequestCancellation` – Submit a cancellation request for a `Processing` order.
- `GET /GetAllCancellations` – Retrieve all cancellation requests.
- `GET /GetCancellationById/{id}` – Get details of a specific cancellation.
- `PUT /UpdateCancellationStatus` – Admin endpoint to approve/reject cancellations and restore stock.

### Refunds (`/api/Refunds`)

- `GET /GetEligibleRefunds` – List approved cancellations (non-COD) awaiting refund initiation.
- `POST /ProcessRefund` – Initiate and process a refund via the simulated payment gateway.
- `PUT /UpdateRefundStatus` – Manually complete a `Pending` or `Failed` refund.
- `GET /GetRefundById/{id}` – Retrieve a specific refund record.
- `GET /GetAllRefunds` – Retrieve all refund records.

### Feedback (`/api/Feedback`)

- `POST /SubmitFeedback` – Submit a rating and comment for a delivered product.
- `GET /GetFeedbackForProduct/{productId}` – Get all reviews and the calculated `AverageRating` for a product.
- `GET /GetAllFeedback` – Retrieve all feedback entries (Admin).
- `PUT /UpdateFeedback` – Update an existing review (owner only).
- `DELETE /DeleteFeedback` – Delete a review (owner only).

> **Note:** Additional CRUD endpoints for Customers, Addresses, Categories, Products, ShoppingCart, Orders, and Payments are available interactively via Swagger UI.

---

## 🚀 Getting Started

### Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB, Express, or full instance)
- Visual Studio / VS Code

### Setup & Run

1. **Clone the repository**

   ```bash
   git clone [https://github.com/Akbarshoh2602/ECommerceApp.git](https://github.com/Akbarshoh2602/ECommerceApp.git)
   cd ECommerceApp
   ```

2. **Configure the database connection**  
   Update `EFCoreDBConnection` in `appsettings.json` with your SQL Server connection string.

3. **Apply EF Core migrations**

   ```bash
   dotnet ef database update
   ```

4. **Run the application**

   ```bash
   dotnet run
   ```

5. **Open Swagger UI**  
   Navigate to `https://localhost:<port>/swagger` to explore and test all endpoints.

---

## 👨‍💻 Author

**Akbarshoh Xaydarov**  
GitHub: [@Akbarshoh2602](https://github.com/Akbarshoh2602)
