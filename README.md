# Levra — Rookhill Bakehouse Sales Dashboard

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/levra-sales-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

Standalone runnable frontend reconstructed from the uploaded 5.1-second, 720 × 1280, 30 fps screen recording.

## Run locally
1. Extract `levra-sales-dashboard.zip`.
2. Open `index.html` in Chrome, Safari, Firefox or Edge.
3. No npm install or build step is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Screens observed

The product is branded **Levra**, with the business label **Rookhill Bakehouse**. The top navigation includes Overview, Sales, Orders, Catalogue, Customers, Payments and Reports. The interface uses a charcoal/near-black background, warm yellow highlights, dark green/blue/brown metric cards and compact bakery operations tables.

### Overview
Greeting: “Good afternoon, Noor”. Visible summary cards:
- Taking today — £4,025; +8.7% versus last week.
- Collect to pack — 5; next at 15:00; 1 ready on the shelf.
- Cakes this week — 8; 3 new orders; £327 booked.
- Owed by cafés — £11,532; 2 invoices overdue.

Panels:
- Takings — £27,453 over 30 days; 7 days / 30 days / 90 days controls and comparison line chart.
- Next up today — collections, cakes and the wholesale run in time order.

### Catalogue / Products
The recording shows Products, Categories and Bake plan sub-navigation. Products header says 24 products across 6 categories. Filters: All, Breads, Viennoiserie, Cakes & tarts, Savoury, Coffee & drinks and Pantry. Sort controls include Selling, A–Z and Margin. Product cards include price, category margin, units sold, today's revenue and an availability toggle.

Readable examples:
- Ham & comté toastie — £6.90.
- Flat white — £3.40.
- Butter croissant — £2.90.
- Pain au chocolat — £3.20.
- Sausage roll — £3.90.
- Rookhill sourdough — £5.20.
- Cardamom bun — £3.60 (Sold out).
- Cinnamon knot — £3.30.
- Leek & gruyère tart — £5.80.
- Almond croissant — £3.80.

### Orders — Click & collect
Subtitle: “Paid online, packed at the shop, waiting on the shelf at the customer slot.”
Filters visible: To do, New, Packing, Ready, Collected, Cancelled, All. Shop selector: Every shop. Table columns: Order, Collect, Shop, Bag, Paid, Status. Sample visible customers include Marek Novak, Chiara Conti, Ingrid Byrne, Sami Iqbal, Saoirse Hassan and Grace Doyle.

### Orders — Cake orders
The board shows 8 orders and £537 booked. Five columns:
- Ordered
- Baking
- Decorating
- Ready
- Collected

Visible cards include Tarte tatin, Raspberry pavlova, Number cake 7, Cardamom bun tower, Basque cheesecake, Carrot cake sheet, Lemon & elderflower two tier, Chocolate fudge 8 inch and Lemon tart 10 inch.

### Orders — Wholesale round
Header says 6 cafés today, 5 delivered; trade is 72% of counter price. The screen includes:
- Today's run, from the bakery at Rookhill Lane, with timed café drops and delivered values.
- Standing orders by weekday for Brindle Coffee, Little Ash Café, The Rooding Room, Halden Hotel, Moss & Pine Deli and Kiln Yard Studios.
- This week at trade balances.

### Readable original code fragment
The code preview in the recording is titled `src/motion.ts`. The following 16 lines are legible and transcribed from the screen. The fragment uses GSAP to animate a clipping pill between navigation targets:

```ts
export function slidePill(pill: HTMLElement, target: HTMLElement) {
  const box = pill.parentElement!;
  const W = box.offsetWidth, H = box.offsetHeight;
  const to: Edges = {
    l: target.offsetLeft, t: target.offsetTop,
    r: W - (target.offsetLeft + target.offsetWidth),
    b: H - (target.offsetTop + target.offsetHeight),
  };
  const st = host.__st ?? { ...prev };
  const [lead, trail] = to.l > prev.l ? ['r', 'l'] : ['l', 'r'];
  const paint = () => gsap.set(pill, { clipPath: clip(st) });
  gsap.to(st, { [lead]: to[lead], duration: 0.36,
    ease: 'power3.out', onUpdate: paint });
  gsap.to(st, { [trail]: to[trail], duration: 0.55,
    ease: 'power3.inOut', onUpdate: paint });
}
```

The preview is readable at this resolution, but the video does not show declarations for `Edges`, `host`, `prev`, `clip`, or the surrounding navigation component. They are not claimed to be extracted.

## Implemented interactions
- Switch between Overview, Sales, Orders, Catalogue, Customers, Payments and Reports.
- Catalogue category filtering, product search and active/hidden availability toggles.
- Add products locally and export product CSV.
- Click & collect order filters, search, shop selector and status progression (New → Packing → Ready → Collected).
- Create local demo click & collect orders and export order CSV.
- Cake orders kanban with drag-and-drop between Ordered, Baking, Decorating, Ready and Collected.
- Create cake orders.
- Wholesale route list and standing-order weekday grid.
- Demo counter sale dialog, customer and invoice creation dialogs.
- Light/dark theme toggle.
- Global search shortcut (Cmd/Ctrl + K).

## Project files
- `index.html` — app shell and views.
- `styles.css` — visual styling, cards, charts, tables, responsive layout.
- `app.js` — demo data, navigation, filters, orders, product actions and CSV export.
- `README.md` — source observations and run instructions.

## Accuracy / limitations
The video shows a running dashboard plus a small code preview, not the full original repository. The 16-line `slidePill` function above is the readable code transcription. The remaining project is a frontend reconstruction from the visible screens and text. Data is sample/demo data; actions modify browser memory only. There is no live POS terminal, payment processor, inventory database, bakery ordering system, accounting integration, or persistent backend. Some product cards and order counts are representative of the UI; the video itself only shows a short subset of the application.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
