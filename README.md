# WiseReceipt

WiseReceipt is a web application that helps users track their spending by scanning receipts, categorizing purchases and visualizing expenses over time.

**[Try the Live Demo](https://wise-receipt-livid.vercel.app/)**

**JavaScript · HTML · CSS · Tesseract.js · Vite · Vercel**

## Why I Built WiseReceipt

As a university student, I found it difficult to keep track of my day-to-day spending and stay within my budget. Small purchases, such as groceries, coffee and eating out, would gradually add up, and I often lost track of where my money was going.

I realized that many other students face the same challenge. I wanted to build a simple tool that would make tracking expenses easier without having to manually record every purchase in a spreadsheet.

This led me to develop WiseReceipt. By combining receipt scanning with automatic categorization and spending summaries, I created an application that helps users understand their spending habits and make more informed budgeting decisions.

Building WiseReceipt also gave me the opportunity to explore optical character recognition (OCR), JavaScript data processing, browser-based storage and web deployment.

## Features

- Scan receipt images using Optical Character Recognition (OCR).
- Automatically extract store names and purchase totals when recognized.
- Suggest spending categories based on the merchant.
- Review and correct receipt information before saving.
- Track monthly and all-time spending.
- Visualize spending by category.
- Search and filter previous expenses.
- Export expense history as a CSV file.
- Save expenses locally using browser storage.

## Screenshots

### Spending Dashboard

View monthly spending, total expenses and a visual breakdown of purchases by category.

![Spending Dashboard](screenshots/dashboard.webp)

### Receipt Scanning

Upload a receipt image and extract purchase information using OCR directly in the browser.

![Receipt Scanning](screenshots/preview.webp)

### Reviewing Receipt Details

Review the store name, purchase amount, date and category before saving. Users can manually correct information when the OCR engine cannot confidently identify a value.

![Receipt Review](screenshots/review.webp)

### Expense History

Browse previous purchases, search by store, filter expenses by category and export records as a CSV file.

![Expense History](screenshots/history.webp)

## Technologies Used

| Technology | Purpose |
|---|---|
| JavaScript | Application logic and expense management |
| HTML | Application structure |
| CSS | Styling and responsive layout |
| Tesseract.js | Optical Character Recognition |
| LocalStorage | Persistent browser-based expense storage |
| Vite | Development server and production builds |
| Vercel | Deployment and hosting |

## How It Works

1. Upload a receipt in JPG, PNG or WebP format.
2. Tesseract.js extracts text from the receipt image.
3. JavaScript processes the extracted text to identify the merchant and purchase total.
4. The application suggests a spending category based on the merchant.
5. The user reviews and saves the expense.
6. The dashboard updates automatically to reflect the new purchase.

## Running Locally

### Prerequisites

- Node.js 20.19+ or 22.12+
- npm

### Installation

Clone the repository.

```bash
git clone https://github.com/RamiB17/WiseReceipt.git
```

Navigate to the project directory.

```bash
cd WiseReceipt
```

Install dependencies.

```bash
npm install
```

Start the development server.

```bash
npm run dev
```

Open the local URL displayed in the terminal.

## Testing

The project includes unit tests for receipt parsing and merchant categorization.

```bash
node --test src/receipt.test.js
```

The tests cover the following scenarios.

- Distinguishing purchase totals from subtotals.
- Recognizing amounts due.
- Handling receipts with missing totals.
- Categorizing unknown merchants.

## Privacy and Data Storage

Receipt processing takes place directly in the browser. Expense records are stored locally using LocalStorage, and receipt images are not permanently saved by the application.

No account is required.

## Limitations

- OCR accuracy depends on receipt quality, lighting and formatting.
- Some receipts require manual corrections.
- Expense records are stored locally and do not synchronize across devices.

## Author

Developed by [Rami Badran](https://github.com/RamiB17)
