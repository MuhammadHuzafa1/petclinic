# Junaid Pets Clinic — Management & Billing Suite (Live Demo)

A complete, responsive Veterinary Clinic Management & Point-of-Sale (POS) web application. This standalone frontend build runs entirely in the browser using `localStorage` with pre-loaded sample data, requiring no backend setup.

## Key Features
- **Executive Dashboard:** Real-time KPIs (Total Billed, Cash Collected, Pending Receivables, Registered Patients), animated 7-Day/Monthly/Yearly/Daily revenue trend chart, and department revenue breakdown chart (Chart.js).
- **Multi-Mode Common Billing (POS):** Supports Full Clinic Visit, Medicine Only, Accessories Only, and Medicines + Accessories modes with dynamic rows, consultation toggle, percentage discounts, and Cash/Online payment tracking.
- **Patients & Medical History:** Searchable pet and owner profiles with full previous visit history, one-click repeat billing, and detailed visit review modal.
- **Pending Dues & WhatsApp Integration:** Watchlist for partial/unpaid bills, balance collection modal with split payment tracking, and WhatsApp receipt/reminder sender.
- **Financial Statements & Department Reports:** Filterable Daily, Weekly, Monthly, and Custom date statements plus Treatment, Medicine, and Accessories reports with **CSV export** and **Print/PDF** views.
- **Thermal Receipt Generator:** Print-ready clinic receipts with **Save as PNG Image** (`html2canvas`).
- **Independent Inventory Utility:** Track medicines and accessories stock (quantity, purchase price, MRP, mfg/expiry dates) separately from billing.
- **Backup, Merge & Restore:** Export complete data to JSON, merge missing records, or reset to demo data.
- **UX & Accessibility:** Light/Dark glassmorphism theme toggle, keyboard navigation & shortcuts (`Alt+1..5`, `Ctrl+F`, `Ctrl+G`, arrow navigation), and responsive layout.

## Tech Stack
- **Frontend:** HTML5, CSS3 (Custom Properties, Glassmorphism, Print Styles), Vanilla JavaScript (ES6+)
- **Libraries:** Chart.js 4.4, html2canvas 1.4
- **Storage (Demo Mode):** Browser `localStorage` (original production version uses PHP + JSON/file API backend)

## How to Run Locally
1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
3. Sample clinic data loads automatically. All changes are saved locally in your browser.
