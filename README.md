<div align="center">

# 🌷 Flowers

*A little garden. A few words. Something to keep.*

![HTML](https://img.shields.io/badge/HTML5-E8B4A8?style=for-the-badge&logo=html5&logoColor=503B38)
![CSS](https://img.shields.io/badge/CSS3-C8D9C0?style=for-the-badge&logo=css&logoColor=344A36)
![JavaScript](https://img.shields.io/badge/JavaScript-F4E1B6?style=for-the-badge&logo=javascript&logoColor=594B30)

![Hand-drawn garden](https://img.shields.io/badge/Animated_Garden-DDE8D5?style=flat-square)
![Light and dark mode](https://img.shields.io/badge/Light_%26_Dark_Mode-E5DAEC?style=flat-square)
![No build required](https://img.shields.io/badge/No_Build_Required-F2D9D9?style=flat-square)

A small website for sharing personal messages with someone special, accompanied by an animated ink garden.

</div>

---

## 01 · Make it personal

Open `notes.js` and replace the example messages with your own.

```js
window.FLOWERS_NOTES = {
  to: "",
  from: "",
  messages: [
    "Happy birthday! 🌷",
    "May your days be filled with happiness.",
    "Wishing you a beautiful year ahead. ♡",
  ],
};
```

| Setting | What it changes |
| :--- | :--- |
| `to` | The recipient's name above the note. |
| `from` | Your name or signature below it. |
| `messages` | The individual notes displayed on the page. |

Leave `to` or `from` empty to hide them. Add new messages to the bottom of the list; the last message is displayed first.

You can write in any language, add emojis and use `\n` for line breaks.

---

## 02 · Make it yours

### Title and heading

Open `index.html` to change the browser title and the visible heading. Keep the existing HTML structure and element IDs intact.

### Typography

Edit the following values near the top of `styles.css`:

```css
:root {
  --message-font: Walkway, sans-serif;
  --message-size: 24px;
  --message-line-height: 1.6;
}
```

### Colors

Change the paper and ink colors in `styles.css` to suit your preferred theme.

```css
/* Light mode */
:root {
  --paper: #f8f7f2;
  --ink: #252622;
}

/* Dark mode */
:root[data-theme="dark"] {
  --paper: #151515;
  --ink: #f3f1e9;
}
```

Keep the text and background colors sufficiently contrasting for readability.

### Images and fonts

Add new images or fonts to `assets/` and reference them in your HTML or CSS. Include any new files in `tools/public-files.cjs` for publishing.

---

## 03 · Add background music

Place two MP4 files with audio in the `assets/` folder:

- `song1.mp4`
- `song2.mp4`

Use songs you have permission to share. Tap **Play** on the website to start the music. The player plays both songs in order and repeats the playlist. Tap **Pause** to pause and **Play** to resume.

Both files are included automatically when the site is published. Music starts on a tap because browsers may block autoplay with sound.

---

## 04 · See it bloom

Save your changes and open `index.html` in a browser. Refresh the page whenever you make an edit.

<div align="center">

🌿

*Every flower begins with a little thought.*

</div>
