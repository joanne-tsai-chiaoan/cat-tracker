# Agent instructions

A cat health diary for the phone (React, no server). Live at `cat.joannetca.com`. This repository is public: do not write private data in it.

| Task | Command |
|---|---|
| Run | `npm run dev` |
| Check | `scripts/check` |
| Browser test | `npm run test:e2e` |
| Deploy | Push to `main`. GitHub Pages publishes it if all tests pass |

## Rules

1. **Do not break saved data.** Users have records in `localStorage` (keys that start with `cat_`) and in the hidden app folder of their Google Drive (`cat-tracker.json`). Do not rename the keys or the file. A change of the format must still read the old one.
2. **All reads and writes go through `storage.js`.** `localStorage` comes first, and Google Drive is only a copy for sync.
3. **All UI text is in `i18n.js`**, in Traditional Chinese and English.
4. **Do not commit `dist/`.** GitHub builds it.
5. Write commit messages and code comments in ASD-STE100 English. Do not add a co-author.

`docs/retrospective.md` tells the reasons for the design and the bugs that we had. Read it before you change the sync or the page height on iOS.
