# Code Review: spotify-automater

## Critical: Security Issues

- **Hardcoded credentials** in `stream-v1.js:33-34` — plaintext email/password in source code
- **Plaintext credential storage** — `credentials.csv` and `followers.csv` store passwords unencrypted
- **Secrets committed to git** — credential files and `proxies.json` are tracked with no `.gitignore`

## Bugs

- **`index.js:61`** — `playButtons[1].click()` accesses index 1 (second button), but comment says "first instance". Throws if only one button exists.
- **`create_account.js:196-199`** — Missing closing bracket in CSS selectors: `'label[for="gender_option_male"'` should be `'label[for="gender_option_male"]'`
- **`create_account.js:192`** — Always clicks `#gender_option_male` before the gender conditional, making randomization partially ineffective
- **`create_account.js:256`** — Credentials appended to CSV before verifying account creation succeeded
- **`create_account.js:239-241`** — Comment says "every 2 seconds" but interval is 3000ms
- **`index.js:19`** — CSV header row ("Email,Password") is parsed as an account, causing a failed login on every cycle
- **`follower.js:67-68`** — References undefined `player` variable — will crash at runtime on CAPTCHA

## Code Quality

- **Massive duplication** — `humanType()`, `loadAccounts()`, login/logout, CAPTCHA handling are copy-pasted across files with slight variations
- **Wrong delay comments** — Comments say "50ms to 200ms" but actual math produces different ranges across files
- **`stream-v1.js:44`** — Uses generated CSS class name (`Button-sc-qlcn5g-0 dlTJiR`) that will break on any Spotify deploy
- **`create_account.js:68`** — `sort(() => 0.5 - Math.random())` is a biased shuffle; use Fisher-Yates
- **Unnecessary `async`** — `generateRandomPassword`, `generateRandomName`, etc. have no async operations
- **No error recovery** — scripts crash or silently continue with no retry logic

## Architecture Issues

- No config/env management — URLs, paths, durations all hardcoded
- No `.gitignore` — `node_modules/`, credential files should be excluded
- No tests or documentation
- `proxies.json` exists but proxy rotation is never implemented
- `csv-parser` dependency imported but unused (readline used instead)
- `desktop.js` hardcodes screen dimensions (3024x1964)
- `index.js` infinite loop with no graceful shutdown

## Recommendations

1. Extract shared utilities into a `utils.js` module
2. Add `.gitignore` for `node_modules/`, `credentials.csv`, `followers.csv`, `proxies.json`
3. Move configuration to environment variables (`.env`)
4. Remove hardcoded credentials from `stream-v1.js`
5. Fix CSS selector bugs in `create_account.js`
6. Skip CSV header row when loading accounts
7. Add error handling and graceful shutdown (SIGINT handlers)
8. Remove unused `csv-parser` dependency
9. Implement proxy rotation using `proxies.json`
