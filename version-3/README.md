# 🧩 Extensions App — Version 3 Instructions

## 👋 Welcome!

In Version 3 you will let users add extensions, switch between light and dark mode, and load the extensions from an API.

## 🎯 Requirements

You will build a React app that:

- Has a form that adds a new extension
- Has a light and dark mode
- Loads its extensions from an API
- Is responsive and deployed to a Netlify URL

**User stories:**

- As a user, I can add a new extension with a form, and see its card right away
- As a user, I can switch the whole app between light and dark mode
- As a user, I see a loading message while the extensions load, and an error message if they cannot load

## 💎 Demo

The finished app: https://jazzy-gingersnap-f22954.netlify.app/

## 🔗 Resources

- **Finished app:** https://jazzy-gingersnap-f22954.netlify.app/
- **Starter code:** [`extensions-app`](https://github.com/ac-frontend/extensions-app)
- **Pseudo-code worksheet:** `pseudo-code.txt` in this folder
- **Handy guides:** The teaching team at AnnieCannons has provided some [handy guides](https://docs.google.com/document/d/18jxCUA0bebCyYaIHy8aaKMgOQH4w5-b-iCGDWpV4K4M/edit?tab=t.0#heading=h.ykdbmvmlp0ag) to help you use GitHub and other coding tools

## 📝 Tips for building your project

See the tips and the commit message guide in the [main README](../README.md).

## Checkpoint 1: Add Extension Form

### 💎 What it should look like

![A form with Name, Description and an Active checkbox above the extension cards](images/add-form.png)
**At mobile size**, everything stacks into one column. Your layout has to work at mobile size too.

![The same form at mobile size, with the fields stacked](images/add-form-mobile.png)

Fill out Part 1 of the `pseudo-code.txt` file before you start.

- [ ] A form with a name, a description and an Active checkbox
- [ ] The form is a component with **controlled inputs**
- [ ] Submitting adds a new card without reloading the page
- [ ] The form clears after it is submitted
- [ ] Name and description are required
- [ ] The new card works with the toggle, remove and filter
- [ ] Comments in your code
- [ ] You committed with meaningful messages, pushed, and deployed

---

## Checkpoint 2: Light and Dark Mode

### 💎 What it should look like

Dark mode:

![The app in dark mode with a nav bar and a button in the top right](images/dark-mode.png)
**At mobile size**, everything stacks into one column. Your layout has to work at mobile size too.

![The app in dark mode at mobile size](images/dark-mode-mobile.png)

Light mode:

![The same app in light mode](images/light-mode.png)

- [ ] A `NavBar` component with the app name and a button
- [ ] The button switches between light and dark mode, and its icon shows which mode you will switch to
- [ ] The whole app changes: page, nav bar, form, buttons and cards
- [ ] The current mode is kept in **state**
- [ ] Comments in your code
- [ ] You committed with meaningful messages, pushed, and deployed

---

## Checkpoint 3: Load From an API and Finish

### 💎 What it should look like

The app looks the same as Checkpoint 2. The difference is that the extensions now come from the API, with a loading message first.

Fill out Part 2 of the `pseudo-code.txt` file before you start.

- [ ] The extensions are loaded from the API when the page opens, not imported from `data.js` (API link: https://raw.githubusercontent.com/ac-frontend/extensions-app-instructions/main/version-3/data.json)
- [ ] A loading message shows while they load
- [ ] An error message shows if they cannot load
- [ ] No errors in the browser console
- [ ] The app looks good at **mobile size**
- [ ] Your repo has a `README.md` with the app name, what it does, a screenshot and the link to your live site
- [ ] The code is clean: no unused files, comments where they help
- [ ] You committed with meaningful messages, pushed, and deployed

---

# 🚀 Roadmap

## 🧱 Components

At the very least, add these:

- **`ExtensionForm`**: the form that adds an extension
- **`NavBar`**: the app name and the light/dark button

