# 🧩 Objects and Arrays Assignment

You will practice objects and arrays in your own `extensions-app` project, then commit and push your work to GitHub.

Make sure your project is running with `npm run dev` before you start.

## 1. Make your own data

- In the `src` folder, create a new file called `practice.js`.
- In it, make an array called `favorites` with at least three objects about something you like, like movies, pets, foods or songs.
- Each object needs an `id` and at least three keys in all.
- End the file with `export default favorites;`

It should look something like this, with your own keys and values:

```js
const favorites = [
  {
    id: 1,
    title: "Spirited Away",
    director: "Hayao Miyazaki",
    year: 2001,
  },
  // your other objects go here
];

export default favorites;
```

## 2. Show your data on the page

- In `App.jsx`, import your array at the top: `import favorites from "./practice.js";`
- Keep everything inside one parent element, like a `<div>`.
- Show the first item's name (or title) on the page.
- Show one more property of the first item.
- Show the last item's name on the page.
- Show how many items are in your array with `.length`.

## 3. Change your data

- Add one more object to your array. Save, and watch the number on the page change.
- Add a new key to every object, like `rating`. Show it on the page for the first item.

## 4. Use the Extensions data

- Import the Extensions data: `import data from "./data.js";`
- Show the name of the fourth extension on the page. Remember that the position number starts at 0.
- Show how many extensions there are.
- Do not show `isActive` on the page. A true or false value does not show up in JSX.

## 5. Commit and push

In the terminal, in your `extensions-app` folder, run:

```bash
git add .
git commit -m "Practice objects and arrays"
git push origin main
```

Then open your fork on GitHub and check that your new commit is there.

If you get stuck, post in the help Slack channel.
