# Card Input Validation Demo

Explore how a checkout form formats a number, checks its checksum and validates an expiry date.

**HTML · CSS · JavaScript**

## How it works

The browser detects likely card brands, runs the Luhn check and displays a masked value. The interface also stores a check history and theme preference locally.

## Run locally

Run this command from the project folder, then open [index.html](http://127.0.0.1:8080/index.html).

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

## What to check

Use payment-provider test numbers only. Change one digit and compare the validation result. Try an expired date and then clear the site data.

## Scope and limitations

A checksum cannot establish account ownership, available funds or fraud risk. Never enter a real card number into this demo.
