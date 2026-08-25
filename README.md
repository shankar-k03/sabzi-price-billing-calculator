# 🥕 Sabzi Price & Billing Calculator

A simple, responsive web application designed for vegetable and grocery vendors to quickly calculate item prices, create customer bills, manage GST, handle cash/UPI payments, and generate printable receipts.

Built as a practical front-end project using **React, TypeScript, Vite, and Tailwind CSS**.

---

## ✨ Features

### 🧮 Price Calculator

* Calculate prices using per-kg rates
* Support quantities in grams and kilograms
* Display price-per-gram
* Show step-by-step calculation
* Quick weight shortcuts from 50g up to 5kg

### 🛒 Billing & Cart

* Add multiple products to a customer bill
* Increase/decrease item quantities
* Remove individual items
* Automatically calculate subtotal
* GST/tax calculation with quick-select rates
* Calculate final grand total

### 💳 Payment Support

* Cash payment option
* UPI payment option
* Cash tendered and change-due calculation
* Paid/Pending payment status
* UPI QR code generation

### 🧾 Printable Receipt

* Itemized customer receipt
* Console-style receipt
* Copy receipt text to clipboard
* Print-optimized thermal receipt layout
* Browser-based printing

### 💰 Budget-to-Weight Calculator

Enter a budget and product rate to calculate how much quantity the customer can purchase.

### 📊 Weight–Price Reference Matrix

Quickly view prices for different weights based on the selected per-kg rate.

### 🥦 Product Catalog

* Built-in catalog of common vegetables and grocery items
* Search and category filtering
* Add custom products
* Delete custom products
* Custom products are saved using browser `localStorage`

---

## 🛠️ Tech Stack

| Technology        | Purpose                                   |
| ----------------- | ----------------------------------------- |
| React 19          | User interface and component architecture |
| TypeScript        | Type safety and structured data           |
| Vite              | Development and build tooling             |
| Tailwind CSS      | Responsive UI styling                     |
| Lucide React      | Icons                                     |
| localStorage      | Persist custom products and UPI ID        |
| Clipboard API     | Copy bills and receipts                   |
| Browser Print API | Printable receipts                        |
| QR Server API     | UPI QR code generation                    |

---

## 📐 Core Calculations

The application uses a shared calculation logic across its different views.

### Price Per Gram

```text
Price Per Gram = Price Per Kg ÷ 1000
```

### Total Price

```text
Total Price = Price Per Gram × Quantity in Grams
```

### Budget to Weight

```text
Weight = (Budget ÷ Price Per Kg) × 1000
```

### GST

```text
GST Amount = Subtotal × GST Rate ÷ 100
```

### Grand Total

```text
Grand Total = Subtotal + GST
```

### Cash Change

```text
Change Due = Cash Tendered − Grand Total
```

---

## 📂 Project Structure

```text
src/
│
├── components/
│   ├── Header.tsx
│   ├── MarketPresets.tsx
│   ├── VegetableCalculator.tsx
│   ├── BillReceipt.tsx
│   ├── ReverseCalculator.tsx
│   └── PriceMatrix.tsx
│
├── data/
│   └── vegetables.ts
│
├── utils/
│   └── calculator.ts
│
├── App.tsx
├── main.tsx
├── types.ts
└── index.css
```

The project follows a component-based React structure, with shared state managed through the main application and individual components handling their local UI state.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/sabzi-price-billing-calculator.git
```

### 2. Open the project

```bash
cd sabzi-price-billing-calculator
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Open in your browser

Vite will provide a local development URL, usually:

```text
http://localhost:5173
```

---

## 💡 How It Works

The application follows a simple vendor billing workflow:

```text
Select / Enter Product
        ↓
Enter Price Per Kg
        ↓
Enter Required Quantity
        ↓
Calculate Item Price
        ↓
Add Item to Cart
        ↓
Add Multiple Products
        ↓
Calculate Subtotal
        ↓
Apply GST
        ↓
Select Cash / UPI
        ↓
Calculate Payment / Change
        ↓
Generate Receipt
        ↓
Print / Copy Receipt
```

---

## 💾 Data Storage

This application is primarily client-side.

Custom products and the store UPI ID are stored in the browser using `localStorage`.

The active cart is maintained in React state and is cleared when the page is refreshed.

No backend database or user authentication is currently required.

---

## 🔌 External Integration

The application uses a third-party QR code API to generate a QR image from a UPI payment link.

> The QR code represents a payment request. It does not provide payment verification or act as a complete payment gateway.

---

## 📱 Responsive Design

The application is designed to work across:

* 💻 Desktop
* 📱 Mobile
* 📟 Tablet

Tailwind CSS utility classes are used to create the responsive interface.

---

## 🎯 Project Goals

This project was created to demonstrate practical front-end development skills by converting a real-world vegetable/grocery billing workflow into a simple digital tool.

It demonstrates:

* Component-based development
* TypeScript typing
* React state management
* Reusable calculation logic
* Browser APIs
* Responsive UI design
* Local browser storage
* Third-party API integration
* Print functionality
* Real-world problem solving

---

## ⚠️ Current Limitations

* No backend or database
* No user authentication
* Active cart is not saved after page refresh
* No multi-user or multi-store functionality
* UPI payment status is manually controlled
* No automated test suite
* Designed primarily as a client-side application

---

## 🔮 Future Improvements

Planned improvements could include:

* [ ] Add backend and database support
* [ ] Save billing history
* [ ] Add user authentication
* [ ] Add multi-store support
* [ ] Persist active cart
* [ ] Add PDF receipt export
* [ ] Add automated unit tests
* [ ] Integrate real payment verification
* [ ] Add sales analytics dashboard
* [ ] Add inventory/stock management

---

## 👨‍💻 Skills Demonstrated

**Frontend Development**

* React
* TypeScript
* Vite
* Tailwind CSS
* Component architecture

**Programming**

* State management
* Reusable functions
* Type-safe interfaces
* Business logic implementation

**Browser Technologies**

* localStorage
* Clipboard API
* Browser Print API

**Integration**

* Third-party QR API

**Problem Solving**

* Digitalizing a real-world vendor billing workflow
* Price and quantity calculations
* GST calculation
* Payment and change handling
* Receipt generation

---

## 📌 Project Highlights

> 🥕 **Real-world use case** — Designed around a practical vegetable/grocery vendor workflow.

> ⚡ **Fast calculations** — Instantly calculates prices for different weights.

> 🧾 **POS-style billing** — Supports multi-item carts, GST and receipts.

> 💳 **Payment-ready workflow** — Supports cash and UPI payment flows.

> 📱 **Responsive** — Designed for desktop, tablet and mobile browsers.

> 💾 **Browser persistence** — Custom products and UPI ID are retained using localStorage.

---

## 📄 License

This project was created for **learning, portfolio development, and demonstration purposes**.

---

### ⭐ If you found this project useful

Feel free to explore the code, suggest improvements, or use the project as inspiration for your own learning.
