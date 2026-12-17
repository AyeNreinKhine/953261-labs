# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Aye Nrein Khine |
| **Nickname** | Avery |
| **Student ID** | _692115501_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)


## My API

| Request | Answer |
|---|---|
| `GET /api/hello` | 200, welcome message JSON |
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all menu items (or filtered by `?category=`) |
| `GET /api/menu/:id` | 200, single menu item; 404 if not found |
| `POST /api/orders` | 201, created order with calculated total; 400 if invalid `itemId` or `qty` |
| `GET /api/orders` | 200, array of current orders |
| `DELETE /api/orders/:id` | 204, no content on delete; 404 if order id not found |
| `ALL /api/*` | 404, JSON error for unmatched `/api` routes |


## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_
A 400 status code means the client sent an invalid or bad request (such as an unknown menu item ID or a non-positive quantity), whereas a 404 status code means the requested resource or route could not be found. Orders disappear after a server restart because they are stored in memory in a let orders = [] array rather than in a database or file on disk

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
Yes, I used AI: Gemini while I was struggling with Part B's bug 1 and  Part D's Task 8. I used it to debug as it kept showing errors. 
