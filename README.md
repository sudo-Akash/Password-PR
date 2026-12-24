# Password PR

**Password PR** is a zero-backend, single-file password strength analyzer and generator that runs entirely in your browser. Nothing you type or generate is sent, stored, or logged.

> **Status:** Early single-file prototype (`index3.html`). Built as a lightweight, auditable client-side tool.

---

## Features

- **Client-Side Analysis Only:** Runs locally in the browser with no accounts, analytics, or backend storage.
- **Pattern-Aware Strength Estimation:** Uses [`zxcvbn`](https://github.com/dropbox/zxcvbn) (instead of naive regex rules) to evaluate dictionary words, sequences, keyboard patterns, and common substitutions.
- **Crack-Time Breakdown:** Displays estimated guesses and crack times across four scenarios:
  - Online, throttled (`100 guesses/hour`)
  - Online, unthrottled (`10 guesses/second`)
  - Offline, slow hash (`10,000/second`)
  - Offline, fast hash (`10 billion/second`)
- **Masked Pattern Inspection:** Highlights detected pattern tokens while masking them by default until you toggle **Show**.
- **Unbiased Password Generator:** Generates passwords between 8–64 characters using `window.crypto.getRandomValues()` with rejection sampling and configurable character sets (lowercase, uppercase, numbers, symbols).
- **Accessible, Zero-Build UI:** Single self-contained HTML file with inline CSS and JavaScript, keyboard focus styles, and `aria-live` status regions.

---


## How It Works

### Strength Scoring
- Input is evaluated locally using `zxcvbn` (`v4.4.2`).
- Effective guess entropy is approximated as `Math.log2(r.guesses)` rather than raw character-set math.
- All feedback strings and detected pattern tokens are rendered using `textContent` to avoid DOM XSS.

### Password Generation
- Uses `window.crypto.getRandomValues()` with rejection sampling (`randInt`) to eliminate modulo bias.
- Ensures at least one character from each selected character class is included in the generated output.

---

## Security & Hardening Notes

Because there is no backend or database, there is no server-side credential vault to breach. Current client-side hygiene includes:

- `<meta name="referrer" content="no-referrer">`
- `autocomplete="off"`, `autocapitalize="off"`, `autocorrect="off"`, and `spellcheck="false"` on the password input
- Safe DOM rendering via `textContent`

### Planned Hardening (v1 Roadmap)
- [ ] Pin **Subresource Integrity (SRI)** (`integrity` + `crossorigin="anonymous"`) on the `zxcvbn` CDN script — or vendor it locally
- [ ] Add strict HTTP security headers (`Content-Security-Policy`, `X-Content-Type-Options`, `frame-ancestors 'none'`) when deployed to a static host
- [ ] Fix the strength meter display so a score of `0` renders zero filled bars instead of one
- [ ] Surface a clear notice when inputs exceed the 100-character `zxcvbn` evaluation slice
- [ ] Guard the **Copy** button when the password field is empty

---

## Disclaimer

Password PR is a personal educational and portfolio project. Do not rely on any web-based tool for high-stakes secrets you aren't comfortable entering into your browser; always pair strong, unique passwords with a reputable password manager and multi-factor authentication (MFA).

---

## License

MIT — feel free to inspect, fork, and adapt.



