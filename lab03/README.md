# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

|                      |                     |
| -------------------- | ------------------- |
| **Name**       | _Sirawat  Potha_ |
| **Nickname**   | _Pooh_            |
| **Student ID** | _692115038_       |
| **Section**    | 701                 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

`fetch` needs `await` twice because the first `await` only waits for the server's response headers and status code (so we can check `res.ok`), while `await res.json()` waits for the full response body to download and parse into JavaScript data. While waiting for the API, the page displays `"Loading menu…"` in the status area. If the menu request fails, it shows a red error message instead of crashing

## AI-use statement

Used Gemini as an AI tutor to walk through the Lab 3 steps explain async/await and `Promise.all` concepts, and verify DOM rendering logic.
