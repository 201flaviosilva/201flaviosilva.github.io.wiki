# PDF CV Version

## Start Page

This version of my CV is simpler and more compact — perfect for sharing as a PDF or handing out in person. Its design is styled to resemble an HTML document, and the color palette was chosen based on the theme I use in VS Code.

It is the home page of the site, and it is available in English and Portuguese.

The project was built entirely with HTML, CSS/SCSS, and a bit of JavaScript for the modal functionality.

![Index](./assets/V-PDF/Index.png)

## Modal

You can open the modal by clicking the computer 💻 icon button in the bottom-right corner. The modal uses the browser's native `<dialog>` element.

After clicking, a modal will appear with several options:
- `Let's play a game` / `Jogar CV Interativo` → Opens an interactive game version of my CV. You can learn more about it [here: V2 Phaser Game](V2-Phaser-Game), or play it directly [here: play the game](https://201flaviosilva.github.io/s/game);
- `GitHub` → Opens my [GitHub page](https://github.com/201flaviosilva);
- `GitLab` → Opens my [GitLab page](https://gitlab.com/201flaviosilva);
- `LinkedIn` → Opens my [LinkedIn profile](https://www.linkedin.com/in/fl%C3%A1vio-silva-2b069b146/);
- `CV em Português` / `English CV` → Starts downloading my CV so you can check it offline or share it with your company.


![Modal](./assets/V-PDF/Modal.png)

## Run Locally

From the root of the repository:

```bash
npm run start:pdf
```

This serves the `PDF/` folder on port 8080, with live reload.