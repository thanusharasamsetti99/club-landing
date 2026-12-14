# ByteForge Club landing page

A responsive, static landing page for a college technical club, built with HTML and Tailwind CSS v4. The club, events and contact details are fictional placeholders.

## Build instructions

Requires Node.js 20 or newer.

```bash
npm install
npm run build   # writes the minified dist/styles.css
npm run dev     # optional: rebuild on every change
```

Then open `index.html` in a browser. There is no page JavaScript and no server is needed.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | Page markup and Tailwind classes |
| `src/input.css` | Tailwind entry point, focus styles, reduced-motion rule |
| `dist/styles.css` | Built CSS |
| `screenshots/` | Full-page captures at 320, 768 and 1280 CSS pixels |

## Layout choices

- **Mobile first.** The unprefixed classes describe the narrow layout; `md:` adds the wider one.
- **Breakpoint: `md` = 48rem (768px at default text size).** Event cards and contact details go from one column to two, and the brand and navigation move onto one row. Two columns are kept on wide screens so card text has room to breathe.
- **Grid for cards.** `grid-cols-1 md:grid-cols-2` gives equal-width columns and equal-height cards in each row.
- **Flexbox for navigation.** The links sit in a wrapping flex row, so they move to a new line instead of overflowing. No menu button or JavaScript is needed.
- **Readable type.** Sizes use `rem`, line spacing is relaxed, long paragraphs have a maximum width, and long words may wrap.
- **Semantics.** `header`, `nav`, `main`, `section`, `article`, `address` and `footer`; one `h1`, then `h2` per section and `h3` per event.

## Membership form

This is a **mockup: registration is not saved or sent**. Nothing is persisted until a backend is added, and the page says so next to the fields. The button is `type="button"` and the form has no `action`, so names and email addresses are never put in the URL. A real version would need a submit button, a server endpoint, validation in the browser and on the server, storage, and a privacy notice.

## Accessibility

- Every input has a `<label for>`.
- A skip link is the first item in the tab order.
- Keyboard focus shows a 3px outline (indigo on light areas, amber on the dark footer).
- Smooth scrolling is applied only when the visitor has not requested reduced motion.

## Test results

Automated in headless Chromium with Playwright:

| Check | Result |
| --- | --- |
| Horizontal overflow at 320, 640, 767, 768, 1280px | None |
| Columns for event cards | 1 below 768px, 2 from 768px |
| 640px viewport (equivalent to 200% zoom on a 1280px screen) | No overflow, single column |
| Root text size 200% at 320, 640, 1280px | No overflow |
| Tab order (14 stops) | Follows reading order, outline visible on each |
| Accessibility tree | Banner, navigation "Main", main, named regions, contentinfo; both textboxes named by their labels |
| axe-core at 320 and 1280px | No violations |
| Reduced motion | Smooth scrolling turned off |

These checks do not replace a manual pass. Screen readers and other browsers were not tested.

To check by hand: press Tab through the page; in Chrome DevTools open Elements > Accessibility and enable the full-page accessibility tree; use device mode at 320px; and set browser zoom to 200%.
