# 💕 Will You Be My Valentine?

A cute, interactive Valentine's Day website where the "No" button runs away! Perfect for sending to your special someone.

**[Live Demo →](https://YOUR-USERNAME.github.io/valentine/)**

## ✨ Features

- 💖 Beautiful animated card with floating hearts
- 🏃 The "No" button escapes when you try to click it (works on mobile too!)
- 🎉 Confetti explosion when they say "Yes"
- 📱 Fully responsive — works on phones, tablets, and desktops
- 🎨 Easy to customize colors, image, and text

## 🚀 How to Use (Free Hosting!)

1. **Fork** this repository (click the Fork button above)
2. Go to your fork's **Settings → Pages**
3. Under "Source", select **Deploy from a branch** → `main` → `/ (root)`
4. Click **Save** — your site will be live at `https://YOUR-USERNAME.github.io/valentine/`
5. Send the link to your valentine! 💌

## 🎨 Customize It!

Open `index.html` and look for the sections marked with comments:

### Change Colors
Find the `:root` CSS variables at the top:
```css
:root {
    --primary: #e63946;        /* Main color */
    --primary-light: #ffccd5;  /* Light tint */
    --primary-dark: #c1121f;   /* Hover color */
    --bg: #fff0f3;             /* Background */
    --text: #3d0814;           /* Text color */
}
```

### Change the Image
Replace the `src` URL in the `<img>` tag:
```html
<img src="YOUR-IMAGE-URL-HERE" alt="Valentine">
```
> Tip: You can add your own photo to the repo and use `"photo.jpg"` as the path.

### Change the Text
Edit the `<h1>` and `<p>` tags:
```html
<h1>Will You Be My Valentine?</h1>
<p>I had to ask... 💕</p>
```

## 📄 License

MIT — Feel free to fork, customize, and share the love! 💕
