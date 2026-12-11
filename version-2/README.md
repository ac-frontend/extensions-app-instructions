# 🧩 Extensions App — Version 2 Instructions

## 👋 Welcome!

In Version 2 you will rebuild the app from components, then make it interactive with state.

## 🎯 Requirements

You will build a React app that:

- Is built from components, in a `components` folder
- Passes data between components with props
- Keeps the extensions in state
- Is deployed to a Netlify URL

**User stories:**

- As a user, I see the same cards as in Version 1, now built from components
- As a user, I can see a toggle on each card that shows whether it is active or inactive
- As a user, I can turn an extension on or off with that toggle
- As a user, I can remove an extension
- As a user, I can show all, only active, or only inactive extensions

## 💎 Demo

The finished app: https://jazzy-gingersnap-f22954.netlify.app/

## 🔗 Resources

- **Finished app:** https://jazzy-gingersnap-f22954.netlify.app/
- **Starter code:** [`extensions-app`](https://github.com/ac-frontend/extensions-app)
- **Pseudo-code worksheet:** `pseudo-code.txt` in this folder
- **Handy guides:** The teaching team at AnnieCannons has provided some [handy guides](https://docs.google.com/document/d/18jxCUA0bebCyYaIHy8aaKMgOQH4w5-b-iCGDWpV4K4M/edit?tab=t.0#heading=h.ykdbmvmlp0ag) to help you use GitHub and other coding tools

## 📝 Tips for building your project

See the tips and the commit message guide in the [main README](../README.md).

## Checkpoint 1: Split Into Components

### 💎 What it should look like

![Twelve extension cards in rows, each with a toggle that is on or off](images/components.png)
**At mobile size**, everything stacks into one column. Your layout has to work at mobile size too.

![The same cards stacked in one column at mobile size, each with its toggle](images/components-mobile.png)

The cards come from components now, and each one has a toggle. The toggle is red with the circle on the right when the extension is active, and grey with the circle on the left when it is not. It does not do anything when you click it yet. That comes in Checkpoint 2.

### ⚙️ Pseudo-code

Fill out Part 1 of the `pseudo-code.txt` file in this folder.

### 🧱 The components to build

Build these three, each in its own file in the `src/components` folder:

| Component | What it does | What it needs from its parent |
| --- | --- | --- |
| `CardList` | Holds the whole list and uses `.map` to make a card for each extension | The extensions |
| `Card` | One extension: its logo, name, description, and its toggle | One extension's information |
| `Toggle` | The on/off switch | Whether that extension is active |

How you pass an extension to `Card` is up to you. One prop holding the whole object, or a separate prop for each piece, are both fine.

### ⚙️ Build

- [ ] The three components above, each in its own file in the `src/components` folder
- [ ] The data lives in one place and reaches the components through **props**
- [ ] No extension data is typed inside a component
- [ ] Every card still shows, with its logo, name and description
- [ ] Every card has a `Toggle` that looks **on** when the extension is active and **off** when it is not
- [ ] The toggle's look comes from **conditional rendering**, not from two different components
- [ ] The layout still works at **mobile size**
- [ ] Comments in your code
- [ ] You committed with meaningful messages, pushed, and deployed

The toggle does not need to do anything when you click it yet. That is Checkpoint 2.

**Bonus:** make the toggle your own with different colors or a different size.

### 🎨 The toggle CSS

Copy this into your `App.css`. We are giving you the styles so you can spend this checkpoint on the React part. Your class names have to match: `toggle`, `on`, `off` and `knob`.

```css
.card-actions { display: flex; justify-content: flex-end; align-items: center; margin-top: 16px; }
.toggle { display: flex; align-items: center; width: 44px; height: 24px; padding: 3px; border: none; border-radius: 999px; cursor: pointer; }
.toggle.on { background: #ee5f54; justify-content: flex-end; }
.toggle.off { background: #a9a9a9; justify-content: flex-start; }
.knob { width: 18px; height: 18px; border-radius: 50%; background: #ffffff; }
```

The circle moves because the container switches between `justify-content: flex-start` and `flex-end`. Change the colors and the size if you want.

---

## Checkpoint 2: Toggle, Remove and Filter

### 💎 What it should look like

![Extension cards, each with a Remove button and a toggle, and All, Active and Inactive filter buttons at the top right](images/toggle-remove-filter.png)
**At mobile size**, everything stacks into one column. Your layout has to work at mobile size too.

![The same app at mobile size, with the filter buttons under the heading and the cards in one column](images/toggle-remove-filter-mobile.png)

Each card has a toggle and a Remove button. The selected filter button looks different from the others.

### ⚙️ Pseudo-code

Fill out Part 2 of the `pseudo-code.txt` file.

### ⚙️ Build

- [ ] The extensions are kept in **state**, starting from `data.js`
- [ ] The `Toggle` from Checkpoint 1 now turns that extension on or off when it is clicked
- [ ] Every card has a Remove button that removes that card
- [ ] **One** `Button` component, used three times, for the All, Active and Inactive filters
- [ ] The selected filter button looks different
- [ ] The layout still works at **mobile size**
- [ ] Comments in your code
- [ ] You committed with meaningful messages, pushed, and deployed

### 📦 A note on packages

You built your toggle from scratch, so you know exactly what it is: a div, a class name and a few lines of CSS.

Other people have built toggles too, and published them for anyone to use. [react-switch](https://www.npmjs.com/package/react-switch) is one of them. You install it with `npm install react-switch`, import it from the package instead of from a file you wrote, and hand it props.

We will work through installing it and swapping it in. Then you decide which one to keep. Both are correct here.

It is worth knowing both sides. A package saves you time and has been tested by a lot of people. It also adds something to your project that you did not write and cannot easily change, and its docs may have been written for an older version of React. Picking between the two is a real part of the job.

---

# 🚀 Roadmap

## 🧱 Components

| Component | Added in | What it does |
| --- | --- | --- |
| `CardList` | Checkpoint 1 | Holds the whole list and uses `.map` to make a card for each extension |
| `Card` | Checkpoint 1 | One extension: its logo, name, description, and its toggle |
| `Toggle` | Checkpoint 1 | The on/off switch |
| `Button` | Checkpoint 2 | Used for Remove and for the three filter buttons |

