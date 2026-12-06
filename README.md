# Robronix SafeBuy

A demo website for **Robronix**, a small student business that sells electronics starter kits and components at the University of Central Punjab (UCP). Built for the **ENT102 Fundamentals of Entrepreneurship** final project: *Cybersecurity for Social Good - Tech for a Safer Community*.

## The problem

Students need parts for their lab projects, but the main component market (Hall Road, Lahore) is around 20 km from the university, and nearby shops charge more. Many students end up buying from unknown online sellers, where they can run into advance-payment scams, fake parts and leaked phone numbers.

## The idea

Robronix SafeBuy is a free student website with three features:

1. **Scam check** - a red flag checklist for any online seller or offer.
2. **Safe ordering** - students order parts or kits with only name, class, semester and phone. They check the parts and pay cash on campus.
3. **Learn and report** - short safety tips and where to report fraud (FIA cybercrime wing).

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Project overview: problem, solution, scam check demo, plan, pitch |
| `store.html` | Online store: search, collections, cart, order message builder |
| `admin.html` | Admin page: stock, demand by month, students by semester, order log |
| `products.js` | All product data (names, prices, stock, images) used by the store and admin |
| `images/` | Product photos named by product id (optional) |

## Run it

**On your computer:** download the folder and double-click `index.html`. No install or server needed.

**On GitHub Pages:**
1. Upload all files to the top level of a public repository.
2. Go to **Settings > Pages**.
3. Choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Edit the products

Open `products.js`. Each item looks like this:

```js
{"id":9,"name":"100w dc to dc 9a buck converter","cat":"power","icon":"🔋","image":"","cost":750,"est":false,"price":870,"market":0,"info":"high current step down","stock":10}
```

- `price` is what students pay. `cost` is the supplier price (used for profit in the admin).
- `est: true` means the cost is an estimate and should be replaced with a real one.
- `market` is the usual price. When it is above `price`, the store shows a sale badge.
- `stock` is the starting quantity.

## Product pictures

The store looks for a picture in this order:
1. The `image` field (a link or a path such as `images/kit.jpg`).
2. `images/<id>.jpg`, for example `images/9.jpg`.
3. The emoji `icon`, if no picture loads.

Use square photos of about 800x800 px, under 300 KB each. File names on GitHub are case-sensitive. Product photos are for demonstration only and belong to their original owners.

## Admin page

Open `admin.html` directly by typing its address. Do not link it from the public pages.

- **Dashboard** - orders, revenue, profit, items to restock.
- **Stock** - edit quantities, see cost, price and profit.
- **Demand by month** - units ordered per month and per item.
- **Students by semester** - orders, revenue and top items for each semester, plus the order list.
- **Log order** - paste the WhatsApp order message and save it.
- **Backup** - export and import orders as JSON.

Notes:
- The site is static (no server). Orders arrive as WhatsApp messages and are logged by hand in the admin.
- Orders and stock changes are saved in your browser only (localStorage). Export a backup often.
- To publish new stock levels, use **download products.js** in the Stock tab and upload that file to GitHub.

## Privacy and limits

- Only **name, class, semester and phone** are collected for an order. No CNIC, card numbers or passwords.
- No accounts and no tracking scripts.
- After handover, use **remove contact** so only semester, items and month remain.
- The admin passcode only hides the screen on one browser. It is **not** real security.
- Never upload real student data to GitHub. `products.js` is public, so remove the `cost` values before publishing if you do not want margins visible.
- This is a demo. Prices are examples based on a supplier price list plus a small margin, and the store does not process real payments.
- SafeBuy reduces risk but cannot guarantee protection from scams.

## Ethics

All examples are fictional. No real accounts, devices or systems are tested in this project.

## Project

- Course: ENT102 Fundamentals of Entrepreneurship, University of Central Punjab
- Instructor: Faiza Khan Burki
- Group members: Bilal and 4 more members (add names here)

## Tech

Plain HTML, CSS and JavaScript. No frameworks, no build step, no external libraries.
