# Fan-Out Effect

### ₊⊹ About

Fan-Out Effect is a front-end project featuring three stacked cards labeled Design, Build, and Ship.
When you hover over them, the cards fan out, each rotating and sliding into place.
The animation uses CSS transforms and a custom cubic-bezier transition, which creates a “bouncy” effect.

https://github.com/user-attachments/assets/4d1b75fa-7235-4eff-b1ca-cbaa895c2e7c

---

### ★ Features

- Three stacked cards (Design, Build, and Ship) with a slight rotation in their initial state

- A fan-out effect when hovering over the stack, with each card moving to a different position and angle

- A smooth transition using `cubic-bezier`, which gives the animation a “bouncy” effect

- Earth-toned gradients, one for each card

- Shadows on the cards to add depth

- Each card’s name positioned in the lower-left corner, in white

---

### .ᐟ.ᐟ How It Works

1. **Structure:** The three cards are contained within a `div` called `.stack`, which serves as a positional reference (`position: relative`) and is the same size as a card.

2. **Stacking:** Each `.card` uses `position: absolute` with `top: 0` and `left: 0`, so they all occupy the same space. The `z-index` defines the order: Design is in the back, Build in the middle, and Ship in the front.

3. **Initial State:** Each card is given a different rotation using `transform: rotate()` (-6°, 0°, and 6°), which makes the stack appear slightly open.

4. **Fan effect:** when you hover over `.stack`, the selectors `.stack:hover .c1`, `.c2`, and `.c3` apply `translate()` and `rotate()` to each card. Design moves to the left, Build moves up to the center, and Ship moves to the right.

5. **Animation:** The `transition` property with `cubic-bezier(0.2, 0.9, 0.3, 1.2)` smooths the movement and creates a small “bounce” at the end.

6. **Card text:** The `.card` element uses `display: flex` with `align-items: flex-end`, which positions the name in the lower-left corner.

---

### ⚙️ Tech Stack

- **HTML**
- **CSS**

---

### 🖿 Project structure

```
fan-out-effect/
├── index.html
├── style.css
└── README.md
```

---

### 📖 What i learned

- How to stack elements using `position: relative` on the parent and `position: absolute` on the children

- How to control the stacking order of the cards using `z-index`

- How to use `transform` with `rotate()` and `translate()` to create a fan-out effect

- How to trigger the animation of the children via the parent element’s `:hover` (`.stack:hover .card`)

- How to create a custom `cubic-bezier`
transition to produce a “bouncing” effect

- How to position text inside a card using `display: flex` and `align-items: flex-end`

- How `box-sizing: border-box` prevents `padding` from increasing the card’s size
