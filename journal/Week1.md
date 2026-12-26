## Day 1 — 2026-12-25
- **freeCodeCamp:** JavaScript Data Types & Variables (Intro)
- **Written from memory:** `typeof` checks, Number (int/float), String (`"..."` / `'...'`), Boolean (`true`/`false`), `undefined`, `null`, Object (`{ key: value }`), `Symbol`, `BigInt` (`...n`)
- **Bug / Gotcha:** Mixing up `undefined` (declared with no value yet) and `null` (intentionally empty); also remembering `typeof null` historically returns `"object"` in JS
- **Next fix:** Practice logging values with `console.log()` and checking `typeof` on each data type without guessing

## Day 1 (Part 2) — 2026-12-25
- **freeCodeCamp:** Variables & Naming Guidelines (`let`, initialization, reassignment, rules)
- **Written from memory:** `let age;`, `let age = 25;` (initialization), `age = 30;` (reassignment without re-declaring `let`), `camelCase`, case sensitivity (`age` vs `Age`), valid starts (`letter`, `_`, `$`)
- **Bug / Gotcha:** `=` assigns/initializes rather than checks equality; starting identifiers with digits (`1stPlace`), hyphens (`total-score`), or reserved words (`let`, `const`, `function`, `return`) throws syntax errors
- **Next fix:** Practice spotting shadowing/case bugs (`age` vs `Age`) and renaming vague variables (`x`, `y`) into domain-clear names

## Day 2 — 2026-12-26
- **freeCodeCamp:** Strings & Immutability, String Concatenation (`+`, `+=`, `concat()`), `console.log()`
- **Written from memory:** Matching quotes (`'...'` vs `"..."`), string immutability (`str[0] = "x"` does not mutate in place), `+` / `+=` / `concat()`, comma-separated `console.log(label, value)`
- **Bug / Gotcha:** Mismatched quotes throw a syntax error; forgetting spaces in `+` concatenation produces run-on text (`"JohnDoe"`); functions vs. methods (methods are functions attached to an object/value)
- **Next fix:** Practice building strings with explicit spaces/separators and inspecting multiple values with `console.log()` without relying on guesses