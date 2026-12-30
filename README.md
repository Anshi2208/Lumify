# 📱 Lumify: Scrolling Text Display

Lumify is a small web app that turns your screen into a glowing, scrolling sign. Type a message, pick a color, and it scrolls across the full screen. It works well for events, pickups, announcements or getting someone's attention across a room.

🌐 **[Live demo](https://anshi2208.github.io/Lumify/)**, with nothing to install

---

## ✨ Features

- 🔤 Your own message, shown in large text on one line
- 🎨 Any text color, with a matching glow
- 🖥️ Fullscreen display, in browsers that support it
- 🔁 Continuous scrolling from right to left
- 📱 Works on phones and computers

---

## 🚀 How to use it

1. Enter your message.
2. Choose a text color.
3. Click **Next** to start the display.
4. Click or tap anywhere on the display to go back and edit your message.

---

## 🔁 How it works

- The message starts just past the right edge of the screen and moves left with a CSS `translateX` transform.
- `requestAnimationFrame` updates the position on every frame, which keeps the motion smooth.
- When the whole message has left the screen, it starts again from the right.

To change the scrolling speed, edit this line in `script.js`. A larger number scrolls faster.

```javascript
position -= 2; // speed
```

---

## 🛠️ Built with

HTML, CSS and vanilla JavaScript, hosted on GitHub Pages.

| File | What it does |
| --- | --- |
| `index.html` | The message form and the display screen |
| `style.css` | Layout, text size and glow |
| `script.js` | Fullscreen mode, screen switching and scrolling |

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).
