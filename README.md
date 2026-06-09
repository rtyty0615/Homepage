# Homepage

The final milestone project for **The Odin Project's Advanced HTML and CSS** curriculum. This responsive personal portfolio showcases a series of frontend applications while demonstrating mastery over complex layouts, layer staking, and responsive asset selection.

## Responsive Art Direction

Instead of just shrinking a single image to fit smaller screens, this project uses true **Art Direction** via the HTML5 `<picture>` element. The visual assets swap completely depending on the user's device orientation to preserve framing and impact:

- **Mobile & Tablet (`< 1200px`):** Serves **vertical cropped images** (`mountain-vertical-sm.jpg`) to perfectly fit narrow, portrait viewports.
- **Desktop (`≥ 1200px`):** Swaps to wide, **horizontal landscape images** (`mountain-lg.jpg`) to fill wide, expansive screens seamlessly.

```html
<picture>
  <source
    media="(max-width: 1199px)"
    srcset="
      image/mountain-vertical-sm.jpg 480w,
      image/mountain-vertical-md.jpg 800w
    "
  />
  <source
    media="(min-width: 1200px)"
    srcset="image/mountain-lg.jpg 1200w, image/mountain-xl.jpg 1920w"
  />
  <img src="image/mountain-lg.jpg" alt="Two Schnauzers on a mountain" />
</picture>
```

---

## Viewport Breakdown

| Device      | Range               | Layout Strategy                                                                                                                      |
| :---------- | :------------------ | :----------------------------------------------------------------------------------------------------------------------------------- |
| **Mobile**  | `< 768px`           | **Single-Column Flow:** Linear, stacked elements optimized for touch scrolling.                                                      |
| **Tablet**  | `768px` to `1199px` | **Editorial Float & 2-Col Grid:** Text wraps around the profile picture using `float: left`. Projects switch to a 2-column grid.     |
| **Desktop** | `≥ 1200px`          | **Horizontal Flex & 3-Col Grid:** Clean horizontal alignment with wide layout gutters (`gap: 60px`) and a 3-column project showcase. |

---

## Technical Highlights

- **Text Wrapping with Floats:** Leveraged `float: left` and clear-fixing (`.about::after`) on tablet viewports to allow biographical text to seamlessly wrap alongside and beneath the hero image.
- **CSS Grid Track Management:** Implemented multi-column layouts using `grid-template-columns` and explicit `grid-area` mapping to ensure consistent alignment.
- **Layer Stacking Contexts:** Managed advanced element overlapping using `z-index` paired with explicit `position: relative` coordinates to prevent container clipping.

---

## Featured Projects

- **Battleship:** Grid-based logic built using Test-Driven Development (TDD).
- **Weather App:** Dynamic dashboard utilizing asynchronous JavaScript and external APIs.
- **Etch a Sketch:** Interactive drawing pad using dynamic DOM manipulation.
- **Todo List:** OOP-driven productivity app with local storage persistence.
- **Tic Tac Toe:** State-driven game module utilizing JavaScript factory functions.
- **Calculator:** Foundational state engine using precise conditional expression parsing.

---

## Setup

1. Clone the repository:
   ```bash
   git clone [https://github.com/rtyty0615/Homepage.git](https://github.com/rtyty0615/Homepage.git)
   ```
2. Open `index.html` in any browser or run it via a local development server (like VS Code Live Server).
