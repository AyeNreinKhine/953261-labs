# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Aye Nrein Khine |
| **Nickname** | Avery |
| **Student ID** | 692115501 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)
![alt text](image.png)
## What I learned today

_Write 2–3 sentences in your own words: why does `fetch` need `await` twice? What does your page show while it waits, and when it fails?_
The first await fetch(...) waits for the HTTP response headers to arrive, while the second await res.json() waits to read and parse the response body as JSON. While the menu is loading, the page displays "Loading menu…" in the status area, and if the request fails, it displays "Sorry, the menu could not be loaded (HTTP 500). Please try again later." in an error box

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
I used Gemini to help when I don't understand the instructions and when I stuck with debugging task 5 in warmup.js