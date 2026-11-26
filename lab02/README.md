# 953261 Lab 2 — Kad Café (Modern JavaScript)

| | |
|---|---|
| **Name** | Sirawat  Potha |
| **Nickname** | PermpooH |
| **Student ID** | 692115038 |
| **Section** | 701 |

## How to run

```bash
cd lab02
npm run warmup   # Part B
npm test         # Part C
npm start        # Part D — the daily report
```

## My own function (Part D)

Function: cheapDrinks(menu, maxPrice)
What it returns: An array of formatted menu lines (e.g., "Thai Iced Tea — 45 THB") for available drinks priced at or below maxPrice, sorted from cheapest to most expensive.
Array methods used: filter (to keep only available drinks within the budget), toSorted (to sort by price ascending without mutating menu), and map (with menuLine to format each item into text).

## What I learned today

I learned to choose each array method based on what I want back: map transforms every item into a new array of the same length, filter keeps all items matching a condition, find returns only the first matching item, and reduce combines all items into a single value like a total price. Chaining these methods together replaces manual for loops and avoids mutating the original data.

## AI-use statement

Used AI tutor to walk through Lab 2 steps and verify array method concepts.
