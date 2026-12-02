# Ethereal Dreamscape — Personal Digital Love Experience

A clean, minimalist, editorial personal website crafted with React, TypeScript, Tailwind CSS, Framer Motion, and Lucide icons.

---

## 1. Running the Project Locally

Make sure [Node.js](https://nodejs.org/) (v18 or newer) is installed, then open this folder in **Visual Studio Code** and run:

```bash
npm install
npm run dev
```

*(On Windows PowerShell if script execution is restricted, use `npm.cmd install` and `npm.cmd run dev`.)*

Open the local URL shown in your terminal (typically `http://localhost:5173`).

---

## 2. Where to Edit Text, Names, and Messages

**All personal content lives in one single file:**

[`src/config/siteConfig.ts`](src/config/siteConfig.ts)

Inside `siteConfig`, you can edit:
- **Names & Page Title**: `siteTitle`, `partnerName`, `senderName`
- **Welcome Screen**: `welcome.eyebrow`, `welcome.heading`, `welcome.subtitle`, `welcome.enterLabel`
- **Navigation Links**: `navigation.brand`, `navigation.links`
- **Personal Letter**: `letter.heading`, `letter.salutation`, `letter.paragraphs`, `letter.closing`, `letter.signature`
- **Little Things**: `littleThings.items` (add, remove, or edit numbered items)
- **Open When... Letters**: `openWhen.cards` (add, remove, or customize each prompt, mood label, message paragraphs, and sign-off)
- **Final Surprise**: `finalSurprise` (button label, revealed heading, message paragraphs, and signature)

Save the file and the browser updates immediately.

---

## 3. Where to Replace Gallery Images

1. Put your own photos (`.jpg`, `.png`, or `.webp`) inside the [`public/images/`](public/images) folder.
2. Open [`src/config/siteConfig.ts`](src/config/siteConfig.ts) and update `memories.items`.
3. For each memory, update:
   - `image`: e.g. `"/images/paris-morning.jpg"`
   - `alt`: short description for accessibility
   - `title`, `date`, and `caption`
   - `aspect`: `'portrait'` (4:5), `'landscape'` (4:3), or `'square'` (1:1) to maintain the editorial layout rhythm

---

## 4. Where to Change the Countdown Date

Open [`src/config/siteConfig.ts`](src/config/siteConfig.ts) and look for the `countdown` section:

```ts
countdown: {
  ...
  targetDate: '2027-02-14T19:00:00',
  dateDisplayLabel: 'February 14, 2027 · Evening',
  completedHeading: 'The moment is finally here',
  completedMessage: 'No more counting down. Today belongs entirely to us.',
}
```

Use an ISO date-time string (`YYYY-MM-DDTHH:mm:ss`). When that date arrives, the countdown automatically transitions to `completedHeading` and `completedMessage`.

---

## 5. How to Change Colours and Fonts

### Colours
Open [`src/index.css`](src/index.css) and edit the `@theme` block at the top:

```css
--color-dream-lavender: #E9DDFE;
--color-blush-pink: #F8DDEB;
--color-cloud-blue: #DDEBFF;
--color-vanilla-cream: #FFF3DF;
--color-soft-violet: #C9B8F0;
--color-muted-purple: #8F78B9;
--color-dream-white: #FFFAFF;
```

### Fonts
1. Replace or update the Google Fonts `<link>` in [`index.html`](index.html).
2. Update `--font-serif`, `--font-sans`, and `--font-hand` in [`src/index.css`](src/index.css).

---

## 6. Building and Publishing the Website

To create an optimized production bundle:

```bash
npm run build
```

This outputs static files into the `dist/` folder. You can deploy the project for free on:
- **Vercel**: Push this folder to a GitHub repository, import it at vercel.com, and click **Deploy** (Vite is auto-detected).
- **Netlify**: Drag and drop the `dist/` folder at app.netlify.com/drop, or connect your GitHub repo (`npm run build`, publish directory `dist`).
- **Cloudflare Pages / GitHub Pages**: Build command `npm run build`, output directory `dist`.

---

## Project Structure

```text
├── index.html                  # Fonts & document metadata
├── public/
│   └── images/                 # Your gallery photos
└── src/
    ├── config/
    │   └── siteConfig.ts       # All editable messages, dates, & photo entries
    ├── components/
    │   ├── DreamBackdrop.tsx   # Pastel atmospheric gradient & subtle particles
    │   ├── Navbar.tsx          # Minimal floating navigation & progress line
    │   ├── Reveal.tsx          # Reduced-motion-safe entrance animations
    │   ├── WelcomeSection.tsx
    │   ├── PersonalLetterSection.tsx
    │   ├── MemoriesSection.tsx
    │   ├── LittleThingsSection.tsx
    │   ├── OpenWhenSection.tsx
    │   ├── CountdownSection.tsx
    │   └── FinalSurpriseSection.tsx
    ├── App.tsx                 # Main page composition
    ├── index.css               # Design tokens (palette, fonts, motion)
    └── main.tsx
```
