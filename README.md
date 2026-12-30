# WiseReceipt

WiseReceipt is a spending tracker that lets you scan a receipt, check the details and save the purchase in your browser.

[Try WiseReceipt](https://wise-receipt-livid.vercel.app/)

## Why I built it

As a student, I found it hard to keep track of small purchases. A coffee here and lunch there would add up, and by the end of the month I wasn’t sure where my money had gone. I wanted a quicker way to keep track than typing every purchase into a spreadsheet.

## Features

- Scan a receipt or enter an expense by hand
- Review the store name, total, date and category before saving
- Compare this month’s spending with your overall total
- See how much you spend on groceries, eating out and other categories
- Search by store, filter by category and export expenses to CSV

## What I worked on

I used Tesseract.js to read the text on a receipt and wrote the JavaScript that looks for the store name and total. I also added category suggestions based on the store.

Some receipts are hard to read. If the app can’t find the total, it asks you to enter it yourself. You can also correct any other details before saving.

## Technologies

- HTML, CSS and JavaScript
- Tesseract.js for reading receipts
- Browser storage for saved expenses
- Vite and Vercel

## How to run it

Open the [live demo](https://wise-receipt-livid.vercel.app/). Choose a receipt photo, click **Scan receipt**, check the details and click **Save expense**. You can also try it without a photo by filling out the form yourself.

No account is needed. Your expenses stay in the browser you used to save them.

To run the project on your computer, download or clone this repository and open the WiseReceipt folder in VS Code. With npm installed, run the following in the terminal.

```sh
npm install
npm run dev
```

Open the local link shown in the terminal.

## Screenshots

![Spending dashboard](dashboard.webp)

![Receipt preview](preview.webp)

![Review receipt details](review.webp)

![Expense history](history.webp)
