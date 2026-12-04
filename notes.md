## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 80| 102 |
| C3 | 4 | 1 |
| C4 | True | True |
| C5 | False | False |
| Order of D1 to D5 | ... | ... |
## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | double(4) gave undefined | Arrow function had braces but no return | Removed braces so it returns n * 2 |
| 2 | Got [1,10,100,9] | sort() compares as text by default | Added (a, b) => a - b |
| 3 | isPass(50) gave false | Used > instead of >= | Changed to >= |
| 4 | total gave null (NaN) | Loop used <= and read numbers[3] = undefined | Changed to i < numbers.length |
| 5 | Error: reduce of empty array | No starting value, empty array not handled | Added 0 start value and empty check |
| 6 | Both items stayed / ids changed | Used = (assign) instead of comparing | Changed to item.id !== id |
| 7 | Got undefined | forEach returns nothing | Replaced forEach with map |
| 8 | Original changed too: [9,9] | copy = record shares the same object | Used { ...record } to make a real copy |
| 9 | Error: Unexpected token | JSON.parse throws on bad text | Wrapped in try...catch, return [] |
| 10 | "CIT3315" gave true | Regex had no ^ and $ anchors | Changed to /^[A-Z]{3}\d{3}$/ |
