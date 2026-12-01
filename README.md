# Inventory System Project

A web app for running the daily paperwork of a trading or supply business: stock, purchasing, client orders, deliveries, invoices, payables and collections. It runs on Google Apps Script, keeps its records in Google Sheets and saves its files in Google Drive, so there is no server to host and no database to install.

**To start using it, see [How to run it](#how-to-run-it).**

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

## How to run it

The app runs on Google's servers, so there is nothing to install. Opening `Index.html` on your computer won't work, because the page needs Apps Script to reach the records.

### What you need

- A Google account that can edit both the spreadsheet and the Drive folder below
- A web browser
- The files in this repository (**Code > Download ZIP**)

### 1. Prepare Google Drive

1. Create a blank **Google Sheet**. It will hold the records.
2. Create a **Drive folder**. It will hold the uploads and generated files.
3. Upload both files from `templates/` into that folder. Keep them as `.xlsx`, with the same names:
   - `DR SAMPLE FILE ALIGNMENT.xlsx`
   - `SALES INVOICE FOR MULTIPLE D.R. FORMAT.xlsx`

### 2. Add the code

1. Go to [script.google.com](https://script.google.com) and select **New project**.
2. Open `Code.gs`, delete what is there, and paste in this repository's `Code.gs`.
3. Select **+ > HTML**, name the file `Index`, delete what is there, and paste in `Index.html`.
4. At the top of `Code.gs`, paste your two links between the quotes:

   ```js
   const MAIN_SPREADSHEET_LINK = "your spreadsheet link";
   const MAIN_DRIVE_FOLDER_LINK = "your Drive folder link";
   ```

5. Save.

### 3. Set up the spreadsheet

1. In the editor's toolbar, choose `setupSpreadsheet` and select **Run**.
2. Allow the permissions. If Google says it hasn't verified the app, select **Advanced**, then **Go to** your project.
3. Check the spreadsheet. It should now have 28 tabs. Running this again never deletes anything.

### 4. Deploy

1. Select **Deploy > New deployment**, then choose **Web app** as the type.
2. Set **Execute as** to *Me*.
3. Set **Who has access** to the people who will use it. *Anyone* lets people open the sign-in page without a Google account.
4. Select **Deploy** and copy the **Web app** link. This is the app.

### 5. Sign in as the first Admin

1. Open the app link and select **Create an account**.
2. In the spreadsheet's **Registration** tab, change your **Designation** to `Admin`.
3. Sign in. You now see every module.
4. When other people create their accounts, give them their modules in **Access Management**.

### 6. Start using it

1. Add your clients, suppliers and items first. The other forms pick from them.
2. Record incoming items in **Stock In**.
3. Create purchase requests, purchase orders and client P.O.s as they come.

**Optional:** in the editor, run `installPayablesStatusDailyTrigger` once to update payables every morning at about 6 AM.

### Try a change before going live

Select **Deploy > Test deployments** and open the link ending in `/dev`. It always runs the last saved code, and only people who can edit the project can open it. It uses the same spreadsheet and folder as the live app, so what you save there is real.

### Put an update live

Save the new code, then go to **Deploy > Manage deployments > Edit > New version > Deploy**. The app link stays the same. Refresh the page with Ctrl + F5.

### If something goes wrong

| Message or problem | What to do |
|---|---|
| *No spreadsheet is set up yet* | Fill in `MAIN_SPREADSHEET_LINK` in `Code.gs` |
| *No Google Drive folder is set up yet* | Fill in `MAIN_DRIVE_FOLDER_LINK` in `Code.gs` |
| *Could not load the D.R. template file* or *Sales Invoice template file* | Check that the template is in the Drive folder, is still `.xlsx` and has the right name |
| *The archive copy could not be saved in Google Drive* | Give the account that deployed the app Editor access to the Drive folder |
| *Your sign-in has expired* | Log out and sign in again. A sign-in lasts 12 hours |
| You see only the Dashboard | An Admin has to give your account its modules |
| The app still shows the old version | Deploy a **New version**, then press Ctrl + F5 |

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
