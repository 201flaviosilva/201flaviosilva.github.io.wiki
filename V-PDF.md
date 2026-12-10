# PDF CV Version

## Start Page

This version of my CV is simpler and more compact — perfect for sharing as a PDF or handing out in person. Its design is styled to resemble an HTML document, and the color palette was chosen based on the theme I use in VS Code.

It is the home page of the site, and it is available in English and Portuguese.

The project is plain HTML and CSS/SCSS, with [Alpine.js](https://alpinejs.dev/) (loaded from a CDN, no build step) for the language switch and the modal. It is a single page: the language button switches the text instantly, the choice is remembered, and `?lang=pt` opens the Portuguese version directly.

![Index](./assets/V-PDF/Index.png)

## Modal

You can open the modal by clicking the computer 💻 icon button in the bottom-right corner. The modal uses the browser's native `<dialog>` element; close it with ❌, the `Esc` key or a click outside it.

After clicking, a modal will appear with several options:
- `Let's play a game` / `Jogar CV interativo` → Opens an interactive game version of my CV. You can learn more about it [here: V2 Phaser Game](V2-Phaser-Game), or play it directly [here: play the game](https://201flaviosilva.github.io/s/game);
- `GitHub` → Opens my [GitHub page](https://github.com/201flaviosilva);
- `GitLab` → Opens my [GitLab page](https://gitlab.com/201flaviosilva);
- `LinkedIn` → Opens my [LinkedIn profile](https://www.linkedin.com/in/fl%C3%A1vio-silva-2b069b146/);
- `CV em Português` / `English CV` → Starts downloading my CV so you can check it offline or share it with your company.


![Modal](./assets/V-PDF/Modal.png)

## How to Edit the Text

The CV lives in three files inside `PDF/`:

| File | What it has |
| --- | --- |
| `index.html` | The page structure, plus the text that is the same in both languages (company names, skills, dates, links). |
| `translations.js` | The text that changes between languages: one `en` block and one `pt` block, with the same keys. |
| `app.js` | The language logic. You should not need to touch it. |

**Change text that is the same in both languages** (for example, add a skill): edit it directly in `index.html`.

**Change translated text:** find its key in `translations.js` and change it in both `en` and `pt`.

**Add new translated text:**

1. Add a key to both blocks in `translations.js`:

   ```js
   en: { /* ... */ newRole: "Senior Front-End" },
   pt: { /* ... */ newRole: "Front-End Sénior" },
   ```

2. Show it in `index.html` with `x-text`:

   ```html
   <span class="role" x-text="t.newRole"></span>
   ```

   For an attribute, put `:` in front of it: `:title="t.openModal"`.

Every key must exist in both `en` and `pt`.

## Run Locally

From the root of the repository:

```bash
npm run start:pdf
```

This serves the `PDF/` folder on port 8080, with live reload, and recompiles `PDF/style.scss` into `style.css` every time you save it. Edit the SCSS, not the CSS. Open `http://localhost:8080/?lang=pt` to see the Portuguese version.