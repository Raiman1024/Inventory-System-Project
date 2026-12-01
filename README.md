# Inventory System Project

A web app for running the daily paperwork of a trading or supply business: stock, purchasing, client orders, deliveries, invoices, payables and collections. It runs on Google Apps Script, keeps its records in Google Sheets and saves its files in Google Drive, so there is no server to host and no database to install.

![Dashboard in dark mode](screenshots/dashboard-dark.jpg)

## Features

### Dashboard
- Counts of clients, suppliers, and open and completed orders
- Records that need attention, grouped by age (critical, urgent, follow-up)
- Open work by type, and the share of client P.O.s completed
- Notifications, search across the app, and light and dark themes

### Inventory
| Module | What it does |
|---|---|
| Inventory Summary | Live stock per item, with normal, low and out-of-stock status |
| Stock In / Stock Out | Record items by SKU and serial number, with a scan log |
| Item Database | Items with photo, barcode (CODE128) and stock limits |

### Finance
| Module | What it does |
|---|---|
| Client Database | Clients, sites, TIN, terms and documents |
| Supplier Database | Suppliers, products, terms and documents |
| Supplier Purchase Request | Requests from pending to completed, with file attachments |
| Supplier Purchase Order | Orders with document sets (S.I., D.R., C.R., check voucher, 2307) |
| Collection Status | Client invoices still to be collected |
| Payables Status | Supplier bills by due date |
| Sales Invoice Files | Create, edit and print sales invoices or save them as Excel, with VAT and withholding tax |

### Operation
| Module | What it does |
|---|---|
| Client Purchase Order | Client orders, items and totals |
| Client PO Status | Order, document and delivery tracking for each client P.O. |
| Delivery Receipt Files | Create, edit and print delivery receipts or save them as Excel, with serial numbers |

### Technical
| Module | What it does |
|---|---|
| RMA Monitoring | Returned units, diagnosis and printable RMA forms |
| DEMO Monitoring | Units lent to clients, their movements and release forms |

### Administration
| Module | What it does |
|---|---|
| Access Management | Gives each user their modules and role |
| Archive Engine | Moves completed records to archive tabs and saves a CSV copy in Drive |
| Maintenance mode | Pauses the app for everyone except Admins |

## Screenshots

| Sign in | Light mode |
|---|---|
| ![Sign-in screen](screenshots/sign-in.jpg) | ![Dashboard in light mode](screenshots/dashboard-light.jpg) |

| Client purchase orders | Create a delivery receipt |
|---|---|
| ![Client purchase orders](screenshots/client-purchase-orders.jpg) | ![Delivery receipt form with live preview](screenshots/create-delivery-receipt.jpg) |

![Sales invoice form with live preview](screenshots/create-sales-invoice.jpg)

All names and numbers in the screenshots are made-up sample data.

## How it works

```
Browser (Index.html)
      |
      |  google.script.run
      v
Apps Script (Code.gs) ----> Google Sheets   records, 28 tabs
      |
      +-------------------> Google Drive    uploads, forms, archive copies
```

**Built with:** Google Apps Script, Google Sheets, Google Drive, HTML, CSS and plain JavaScript.

**Libraries, loaded from a CDN:** SweetAlert2, Chart.js, xlsx-js-style, JSZip, JsBarcode, Font Awesome, and the Inter and Poppins fonts.

## Project files

| File | Purpose |
|---|---|
| `Code.gs` | Server code: sign-in, records, uploads, documents and archiving |
| `Index.html` | The whole interface: pages, styles and browser code |
| `templates/` | Excel templates for the delivery receipt and the sales invoice |
| `screenshots/` | Images used in this README |

## Setup

You need a Google account. Use one that can edit both the spreadsheet and the Drive folder below.

1. **Create a blank Google Sheet** for the records and a **Google Drive folder** for the files.
2. **Create a project** at [script.google.com](https://script.google.com).
3. Paste `Code.gs` into `Code.gs`. Add an HTML file named exactly `Index` and paste `Index.html` into it.
4. **Set your links** at the top of `Code.gs`:

   ```js
   const MAIN_SPREADSHEET_LINK = "your spreadsheet link";
   const MAIN_DRIVE_FOLDER_LINK = "your Drive folder link";
   ```

5. **Upload the two templates** to the Drive folder without converting them to Google Sheets. Keep their names:
   - `DR SAMPLE FILE ALIGNMENT.xlsx`
   - `SALES INVOICE FOR MULTIPLE D.R. FORMAT.xlsx`
6. In the editor, run `setupSpreadsheet` once and allow the permissions. It adds all 28 tabs and never deletes anything.
7. **Deploy > New deployment > Web app.** Set **Execute as** to *Me*, and choose who can open it.
8. Open the app link and create your account.
9. In the spreadsheet's **Registration** tab, change your **Designation** to `Admin`, then sign in again.

**Optional:** run `installPayablesStatusDailyTrigger` once to update payables every morning at about 6 AM.

### Updating

Paste the new code, save, then go to **Deploy > Manage deployments > Edit > New version > Deploy**. The app link stays the same.

## Settings

All in `Code.gs`, except the last one.

| Setting | Required | Purpose |
|---|---|---|
| `MAIN_SPREADSHEET_LINK` | Yes | The spreadsheet used as the database |
| `MAIN_DRIVE_FOLDER_LINK` | Yes | The folder for every upload and generated file |
| `DR_TEMPLATE_LINK`, `SI_TEMPLATE_LINK` | No | Templates, if they have other names |
| `DR_PREVIEW_FORM_LINK` | No | Picture of the blank delivery receipt form |
| `RMA_LOGO_LINK` | No | Logo on the RMA forms |
| `RMA_ID_PIC_FOLDER_LINK` | No | Folder of ID photos for the RMA forms |
| `APP_NAME` | No | Browser tab title and email sender name |
| `COMPANY_NAME`, `COMPANY_ADDRESS`, `COMPANY_PHONE`, `CONTACT_EMAIL`, `CONTACT_PHONE` | No | Details printed on the forms |
| `--app-name` (in `Index.html`) | No | Name on the sign-in screen and sidebar |

The app opens only the spreadsheet and folder set here, and refuses Drive files outside that folder.

## Users and access

- Anyone with the app link can create an account. A new account sees only the Dashboard.
- An **Admin** gives each user their modules in **Access Management**.
- Admin sign-in is checked on the server for changing access, archiving, maintenance mode, and deleting purchase requests, purchase orders and client P.O. records.
- **Forgot password** emails a 6-digit code that lasts 10 minutes. A sign-in token lasts 12 hours.

## Archiving

In **Archive Engine**, choose a module and a date range. Completed records are moved to that module's archive tab, and a CSV copy is saved in:

```
Drive folder / Archive / <module> / <month>
```

The copy is saved first. If it can't be saved, nothing is archived.

## Security notes

Read these before using the app with real records.

- **Keep your links out of the repository.** Leave `MAIN_SPREADSHEET_LINK` and `MAIN_DRIVE_FOLDER_LINK` blank in any code you push.
- **Keep the spreadsheet set to Restricted.** Passwords are stored in its Registration tab and are not encrypted.
- **Share the app link only with people who should use it.** Outside the Admin actions above, most functions do not check the sign-in again on the server.
- **Some files are shared by link.** Photos and generated forms are set to *Anyone with the link: Viewer* so the app can show them.
