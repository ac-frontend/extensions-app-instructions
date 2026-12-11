# 🧩 Extensions App — Version 1 Instructions

## 👋 Welcome!

In Version 1 you will start the Extensions Manager. You will get the extension data onto the page, first as one card, then as all of them.

## 🎯 Requirements

You will build a React app that:

- Shows extension data from `data.js`
- Is styled with CSS Flexbox
- Is deployed to a Netlify URL

**User stories:**

- As a user, I can see a card with an extension's logo, name and description
- As a user, I can see a card for every extension, not just one

## 💎 Demo

The finished app: https://jazzy-gingersnap-f22954.netlify.app/

## 🔗 Resources

- **Finished app:** https://jazzy-gingersnap-f22954.netlify.app/
- **Starter code:** [`extensions-app`](https://github.com/ac-frontend/extensions-app)
- **Pseudo-code worksheet:** `pseudo-code.txt` in this folder
- **Handy guides:** The teaching team at AnnieCannons has provided some [handy guides](https://docs.google.com/document/d/18jxCUA0bebCyYaIHy8aaKMgOQH4w5-b-iCGDWpV4K4M/edit?tab=t.0#heading=h.ykdbmvmlp0ag) to help you use GitHub and other coding tools

## 📝 Tips for building your project

See the tips and the commit message guide in the [main README](../README.md).

---

# 🚀 Roadmap

## Checkpoint 1: One Extension Card

### 💎 What it should look like

![One extension card on a dark blue page](images/one-card.png)

Your colors, spacing and fonts can be different. Make it your own.

### ⚙️ Fork and clone the starter repo

1. Fork the [`extensions-app`](https://github.com/ac-frontend/extensions-app) repo. Use this [fork and clone guide](https://docs.google.com/document/d/18jxCUA0bebCyYaIHy8aaKMgOQH4w5-b-iCGDWpV4K4M/edit?tab=t.55gk3qetux2a#heading=h.wbbot8ebr58a).
2. Clone **your fork** into your `dev` folder.
3. Open your `extensions-app` folder in VS Code.

### ⚙️ Review your starter files

Before you write code, look through what is already there. Pay attention to `src/data.js`, `public/assets`, and `package.json`.

### ⚙️ Run your code for the first time

1. In the terminal, make sure you are in the `extensions-app` folder.
2. Run `npm install`, then `npm run dev`.
3. Open the `localhost` link in your browser.

### ⚙️ Pseudo-code

1. Copy the `pseudo-code.txt` worksheet from this folder into your own project. Put it in the main folder, next to `package.json`.
2. Fill out **Part 1**.
3. Commit and push it to GitHub. Your pseudo-code is part of your project, so we can see it in your repo.

### ⚙️ Build the page

- [ ] A heading that says **Extensions List**
- [ ] Show the **first** extension in the array as a card
- [ ] The logo, name and description come from the data
- [ ] The card is styled with Flexbox
- [ ] Comments in your code

### ⚙️ Commit, push and deploy

Commit your work with a meaningful message and push it to GitHub:

```bash
git add .
git commit -m "Show first extension card"
git push origin main
```

Check that your Netlify site shows your latest work. Netlify updates each time you push. If your project is not on Netlify yet, use this [Netlify deploy guide](https://docs.google.com/document/d/18jxCUA0bebCyYaIHy8aaKMgOQH4w5-b-iCGDWpV4K4M/edit?tab=t.wnjg9gbp4moj#heading=h.3phb49r2zlf8).

---

## Checkpoint 2: Render All Extensions

### 💎 What it should look like

![Twelve extension cards in rows on a dark blue page](images/all-cards.png)
**At mobile size**, everything stacks into one column. Your layout has to work at mobile size too.

![The same cards stacked in one column at mobile size](images/all-cards-mobile.png)

The cards sit in a Flexbox container and wrap onto new rows. Your layout can be different.

- [ ] The heading still says **Extensions List**
- [ ] Part 2 of your pseudo-code is added to your `pseudo-code.txt` file
- [ ] Every extension in `data.js` shows as a card
- [ ] The cards are made with `.map`, not copied and pasted
- [ ] Each card has a **key**
- [ ] There are no errors in the console
- [ ] The cards sit in a Flexbox container and wrap onto new rows
- [ ] The layout still works at **mobile size**
- [ ] Comments in your code
- [ ] You committed with meaningful messages, pushed, and deployed

**Bonus:** show how many extensions there are above the list, using `data.length`.

