# WiseReceipt

I kept losing track of how much I spent on groceries, coffee and eating out. I built WiseReceipt so I could scan a receipt and see where my money was going.

[Live demo](https://wise-receipt-livid.vercel.app/)

## Features

- Scan a receipt and review the store name and total
- Correct any details the scanner missed
- See monthly spending and totals by category
- Search past purchases and export them to CSV

Receipts are scanned in your browser. Expenses stay on that device.

## Technologies

JavaScript, HTML, CSS, Tesseract.js and Vite

## How to Run

Install Node.js 22.12 or later and npm, then run

```sh
git clone https://github.com/RamiB17/WiseReceipt.git
cd WiseReceipt
npm install
npm run dev
```

Open the local link shown in the terminal.

## Screenshots

![Spending dashboard](dashboard.webp)

<details>
<summary>Receipt scanning, review and expense history</summary>

![Receipt preview](preview.webp)
![Review receipt details](review.webp)
![Expense history](history.webp)

</details>
