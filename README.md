# Calculator

A simple, full-viewport web calculator built with vanilla HTML, CSS, and JavaScript.

## Features

- **Basic arithmetic**: Addition (`+`), subtraction (`-`), multiplication (`*`), and division (`÷`).
- **Decimal & double-zero input**: Dedicated `.` and `00` buttons for quick entry.
- **Display controls**: Clear all (`C`) and backspace (`clearInput()`) to remove the last character.
- **Error handling**: Displays `Error` when an invalid expression is evaluated.
- **Full-viewport dark UI**: Responsive CSS Grid keypad (`4 × 5`) occupying `70vh` below a right-aligned `30vh` read-only display, with a highlighted `=` button spanning two rows.
- **Custom favicon**: Includes `favicon.png` for the browser tab icon.

## Project Structure

```text
Calculator/
├── index.html     # Calculator layout, button grid, favicon, and Font Awesome CDN link
├── style.css      # Full-viewport dark theme and CSS Grid styling
├── script.js      # Display manipulation and expression evaluation logic
└── favicon.png    # Browser tab icon
```

## Getting Started

No build step or local dependencies are required.

1. Clone the repository:

   ```bash
   git clone https://github.com/Saksham-Sharawat/Calculator.git
   cd Calculator
   ```

2. Open `index.html` in any modern web browser.

> **Note:** The backspace button icon is loaded from the [Font Awesome 7.3.1 CDN](https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.3.1/css/all.min.css), so an internet connection is needed for that icon to appear.

## How It Works

All calculator interactions are handled in `script.js`:

| Function | Description |
| --- | --- |
| `appendToDisplay(input)` | Appends the clicked button value (`0`–`9`, `00`, `.`, `/`, `*`, `-`, `+`) to `#display`. |
| `clearDisplay()` | Clears the entire display (`""`). |
| `clearInput()` | Removes the last character from `#display` using `slice(0, -1)`. |
| `calculate()` | Evaluates the expression in `#display` using `eval()` inside a `try/catch` block, showing `Error` on syntax errors. |

## Known Limitations

- **Pointer/touch input only**: Physical keyboard input is not currently wired up (`#display` is `readonly`).
- **Expression evaluation via `eval()`**: `calculate()` uses JavaScript's built-in `eval()`, which evaluates arbitrary expressions (and displays `undefined` if `=` is pressed when the display is empty). Replacing it with a safe parser is recommended before extending or deploying broadly.
- **External icon dependency**: Requires network access to render the Font Awesome backspace icon.

## Tech Stack

- HTML5
- CSS3 (CSS Grid)
- Vanilla JavaScript (ES6)
- Font Awesome 7.3.1 (CDN, for the backspace icon)
