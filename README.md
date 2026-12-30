# 🔐 PassGen — Secure Password Generator

---

## ✨ Features

- ⚡ **Instant Password Generation** — generates a secure password on load and on every click
- 🎲 **Scramble Animation** — cinematic character-reveal animation for each new password
- 🔢 **Adjustable Length** — slider from **6 to 64** characters
- 🔠 **Character Set Options** — toggle Uppercase, Lowercase, Numbers, and Symbols independently
- 🛡️ **Strength Meter** — real-time visual strength indicator (Weak → Fair → Strong → Very Strong)
- 📋 **One-Click Copy** — copies to clipboard with an confirmation icon and toast notification
- 🔒 **Guaranteed Complexity** — always includes at least one character from each selected group (Fisher-Yates shuffled)
- 🚫 **No Minimum Lock-out** — prevents unchecking the last remaining character type
- 📱 **Responsive Design** — works beautifully on all screen sizes

---

## 🎨 Design

The password appears on a strip of label-maker tape: raised white characters on blue, with a cut edge. The rest of the card stays plain so the password is the focus.

- **Light and dark themes** follow your system setting
- **Atkinson Hyperlegible Mono** for the password, so `0`/`O` and `1`/`l`/`I` are easy to tell apart
- **Archivo** for the interface. Both fonts load from Google Fonts, with system fallbacks
- **Accessibility:** keyboard-operable options, visible focus, labelled controls and reduced-motion support for transitions

Colours are CSS variables at the top of `style.css`:

| Variable | Light | Dark | Usage |
|---|---|---|---|
| `--bg` | `#dfe3e8` | `#101217` | Page |
| `--surface` | `#f7f8fa` | `#1a1d25` | Card |
| `--tape` | `#1d46b8` | `#2449ad` | Password strip |
| `--accent` | `#1d46b8` | `#8fabff` | Controls, "Very Strong" |
| `--accent2` | `#0b6b78` | `#62cbd8` | "Strong" |
| `--warn` | `#8a5a00` | `#f0bd55` | "Fair" |
| `--danger` | `#b3202a` | `#ff8a90` | "Weak" |

---

## 📁 Project Structure

```
PasswordGenerator/
├── password-generator.html   # Main HTML structure
├── style.css                 # All styles, animations, and CSS variables
└── script.js                 # Password logic, animations, clipboard API
```

---

## 🔧 How It Works

### Password Generation Algorithm

1. **Collect active character sets** from the selected options (Uppercase / Lowercase / Numbers / Symbols)
2. **Guarantee inclusion** — picks at least one character from each active group
3. **Fill remaining length** — randomly samples from the combined charset
4. **Fisher-Yates Shuffle** — shuffles the entire array to eliminate predictable patterns

```js
// Fisher-Yates shuffle
for (let i = pwd.length - 1; i > 0; i--) {
  const j = Math.floor(Math.random() * (i + 1));
  [pwd[i], pwd[j]] = [pwd[j], pwd[i]];
}
```

### Strength Score Calculation

The strength is calculated based on 5 criteria, normalized to a 1-4 scale:

| Criterion | Points |
|---|---|
| Length >= 8 | +1 |
| Length >= 14 | +1 |
| Contains both Uppercase and Lowercase | +1 |
| Contains a digit | +1 |
| Contains a special character | +1 |

### Scramble Animation

Each generated password triggers a frame-by-frame reveal:

- **14 frames** at **40ms intervals** (~560ms total)
- Characters are revealed left-to-right
- Unrevealed positions show random noise from the active charset
- Ends with a **brief flash** on the password tape

---

## 🚀 Getting Started

### Option 1: Open Directly

Download and open `password-generator.html` in any modern browser — no setup required.

### Option 2: Clone and Run

```bash
git clone https://github.com/jagarabari2-hub/PasswordGenerator-.git
cd PasswordGenerator-
open password-generator.html
```

### Option 3: Live Server (VS Code)

1. Install the **Live Server** extension in VS Code
2. Right-click `password-generator.html`
3. Select **"Open with Live Server"**

---

## 🎛️ Usage Guide

| Action | How |
|---|---|
| Generate a password | Click the **Generate** button |
| Change length | Drag the **length slider** (6–64 chars) |
| Toggle character types | Click a tile, or `Tab` to it and press `Space` |
| Copy password | Click the **copy icon** on the right of the password box |

> **Note:** At least one character type must remain active at all times. The last active option cannot be deselected.

---

## 🌐 Browser Support

| Browser | Support |
|---|---|
| Chrome 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Opera 76+ | ✅ Full |

> Uses `navigator.clipboard.writeText()` — requires HTTPS or `localhost` for clipboard access in Chrome.

---

## 🔐 Security Notes

- ✅ All generation is done **client-side** — no passwords are ever sent to a server
- ✅ Uses `Math.random()` for generation — suitable for everyday password use
- ⚠️ For cryptographic-grade generation, consider upgrading to `crypto.getRandomValues()`

### Optional: Upgrade to Crypto API

```js
// Replace Math.random() calls with this for stronger randomness:
const array = new Uint32Array(1);
crypto.getRandomValues(array);
const index = array[0] % charset.length;
```

---

## 🎨 Customization

### Change the Colors

Edit the variables in `:root` in `style.css`. Dark theme values are in the `prefers-color-scheme: dark` block, so change both.

### Extend the Symbol Set

In `script.js`, edit the `CHARS.symbols` string:

```js
const CHARS = {
  symbols: '!@#$%^&*()_+-=[]{}|;:,.<>?'
  // Add more characters as needed
};
```

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

## 📄 License

Distributed under the GPL-3.0 License. See `LICENSE` for more information.

---

## 👤 Author

**jagarabari2-hub**

GitHub: [@jagarabari2-hub](https://github.com/jagarabari2-hub)

---

<p align="center">Made with 💚 and vanilla JavaScript</p>
<p align="center">⭐ Star this repo if you found it useful!</p>
