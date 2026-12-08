<p align="center">
  <img src="https://raw.githubusercontent.com/MazenMohamed20/MazenMohamed20/main/assets/22-repo-al-qalb.png" alt="al-qalb" width="100%">
</p>

# Al-Qalb (هنيّة)

A small Arabic-first React app with a home screen, a Quran reading screen and a page of duas (supplications) for the deceased.

Al-Qalb ("the heart") is a compact personal project generated in Google AI Studio and shaped by hand. It is a prototype with a small amount of content, and the repository is currently in a state that does not build until the folder structure is restored (see below).

## What is in it

- **Home:** the app name, a date line, and a rotating featured dua with a refresh button.
- **Quran:** the text of four short surahs (Al-Fatiha, Al-Ikhlas, Al-Falaq, An-Nas) with a player strip. Only Al-Fatiha has an audio link (an mp3quran.net recitation).
- **Duas:** a featured dua and a short list of others, with share and edit buttons for the interface.

Content is hardcoded in `constants.ts`. The date shown on the home screen is also hardcoded, not computed.

## Stack

React 19, TypeScript, Vite 6, Tailwind CSS 4, Motion (animations), lucide-react icons. `@google/genai` and `express` are listed as dependencies but the components do not call them, and there is no prayer-times feature in the code.

## Repository state

The files were uploaded flat to the repository root. The imports in the code expect this layout:

```
index.html
src/
  main.tsx
  App.tsx
  index.css
  constants.ts
  types.ts
  components/
    Layout.tsx
    Home.tsx
    Quran.tsx
    Duas.tsx
```

Today `App.tsx`, `main.tsx`, `Home.tsx`, `Quran.tsx`, `Duas.tsx`, `Layout.tsx`, `constants.ts`, `types.ts` and `index.css` all sit in the root, and `src` is an empty placeholder file. Moving them into the layout above should let the project build; the author has not verified that.

## Run it (after restoring the layout)

```bash
git clone https://github.com/MazenMohamed20/hania12.git
cd hania12
npm install
npm run dev
```

The dev server runs on port 3000. `env.example` shows `GEMINI_API_KEY` and `APP_URL` variables inherited from the AI Studio template; the current screens do not need them. `gitignore.txt` should be renamed to `.gitignore`.

## Limitations

- Does not build as uploaded.
- Four surahs only, one audio file, hardcoded date.
- The page title in `index.html` is still the AI Studio default.

## Author

Mazen Mohamed Fayez, [@MazenMohamed20](https://github.com/MazenMohamed20)


