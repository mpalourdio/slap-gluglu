# Slap Gluglu

Mobile-first parody browser game: hit a caricature as many times as possible in 45 seconds, with a slap, toy suction arrows, dachshund poop or trash.
Live at https://mpalourdio.github.io/slap-gluglu/

## Structure

- `index.html`: the whole game (HTML, CSS, inline SVG caricature, vanilla JS). No dependency, no build step, no test suite or linter.
- `preview.png`: 1200x630 social preview image, referenced by the Open Graph tags.
- `.github/workflows/main.yml`: on push to `main`, copies the listed files to `dist/` and deploys them to `gh-pages`. Any new file the site needs must be added to its `cp` command.

## Conventions

- Keep everything in `index.html`, without third-party scripts, trackers or external assets.
- User-facing text is in French; code and comments are in English.
- The character stays a drawn SVG caricature: never embed a real photo.
- `QUOTES` holds only real, verbatim quotes checked in a published article. Keep the article URL in a comment above them, and the context and date in the entry. Never invent or paraphrase one.

## Things to know

- The JS relies on the SVG ids `head`, `calm`, `ouch`, `cheekL`, `cheekR`, `hand`, `stuck`, `flying` and `pow`. If the face moves, also adjust `animateHand` and the rotation origin in `shakeHead`.
- Projectiles are SVG shapes in `<defs>`, drawn around their impact point. A new one needs an entry in `WEAPONS`, a button in `#weapons`, a sound in `playHit` and an animation in `animateHit`. Keep them cartoonish: no realistic weapon, no blood.
- `#stuck` is inside the head so that objects follow it; `#flying` is outside. Each is capped at `MAX_STUCK`.
- Quotes whose source ends with `2026` are shown first (`showQuote`).
- Hits use `pointerdown`, not `click`, so that alternating hands count without delay. Presses less than `TOGETHER_MS` apart count as one hit, so that several fingers at once don't inflate the score.
- Sound is synthesized with Web Audio and must be unlocked from a user gesture (`initAudio`).
- `SITE_URL` in the JS and the Open Graph tags both hold the public URL: change them together.
- Facebook ignores prefilled text, and Instagram has no web URL to prefill a post, hence the copy to clipboard.
- `preview.png` is a render of the caricature: regenerate it when the drawing changes.

## Checking a change

Play a full game in a browser at 375x667, then check 320x568 and landscape: hit count, each projectile, quote bubble, results screen, share links, replay. Sound, vibration and the native share sheet need a real phone.
