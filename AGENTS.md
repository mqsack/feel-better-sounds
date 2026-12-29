# Notes for coding agents

Read this before changing anything. The README has the short version for people.

## How it fits together

| | `mqsack/feel-better-sounds` (this repo) | `mqsack/binaural` |
|---|---|---|
| Visibility | Public | Private, invited people only |
| What it is | The live app | The workshop that generates the sounds |
| Holds | `index.html`, `dane.json`, finished MP3s | Python generators, tests, scripts, research notes |
| Result | https://mqsack.github.io/feel-better-sounds/ | MP3s, copied into `audio/` here by hand |

Nothing syncs automatically. The page, track list and sounds are edited **here**. The `web/app`
folder in the private repo is an older copy, so never copy its `index.html` over this one.

This repo is public. Do not commit private notes, credentials, email addresses, local paths, or
anything from the private repo except finished sounds.

## Before you push

- **`main` is the live site.** GitHub Pages deploys every push to it within minutes, with no approval
  step or automated checks. Work on a branch, and merge only when the person you work for says so.
- Pull first. More than one person pushes here.
- Test locally: `python3 -m http.server`, then http://localhost:8000. Open a feeling, a Dane J track and
  power mode, and check that each plays. Opening `index.html` straight from disk does not work.

## How the app works

- One plain HTML file with inline CSS and JavaScript. No framework, build step or server. Keep it so.
- Use relative paths (`audio/x.mp3`, not `/audio/x.mp3`): the site lives in a subfolder.
- **Playback goes through one ordinary `<audio>` element on purpose.** Beats over Dane J's tracks are mixed
  into a single file on the phone first (`trackFile`); a second element was never shown to survive a lock. That is what keeps it playing
  when an iPhone locks. Web Audio stops on lock, so only live power mode uses it. Anything that
  touches playback needs a test on a real iPhone with the screen locked.
- **Test in a normal Safari tab.** In a private tab on iOS, all sound stops on lock, even a plain MP3
  (found 2026-12-22 with `locktest.html`).
- **Frequencies come first on the home screen, with strong tones over quiet soft music.** Dane J's tracks are a
  choice, never the default. Each frequency is one line in `FREQS`: name, left, right, color. Use whole numbers of hertz, because `pairFile` repeats one
  minute of sound. It makes the file on the phone; nothing is downloaded. The names are themes, not promises.
- The mixer pad's `[sound to tones, gentler to stronger]` becomes loudness in `levels()`, which also stops
  clipping. While dragging you hear Web Audio; on letting go, `pairFile` or `trackFile` makes a real file, because
  only a file plays on a locked iPhone. Drift (`DRIFT`) must complete a whole number of waves in ten minutes.
- `current` is the sound on screen and `live` the one you hear. Going back does not stop it: see `mini()`.
- A saved frequency is a mix in `mixes-v1` with an extra `minutes`, and `pad`, `more`, `sound` or `move` if used
  (cleaned by `extras`). `minutes` is what tells it apart from a power mode mix.
- Each feeling in `FEELINGS` has three files, joined on the phone as start + loop x n + end. They are
  48 kHz, 128 kbit/s constant MP3 with no tags, 384 bytes per 24 ms frame, 150 s per period. Do not
  re-encode, trim or tag them: the joins will click. Regenerate them in the private repo.
- The endless (∞) length is start + loop x `ENDLESS` with no end. Near the end the player steps back a whole
  number of 150 s periods, so the beat carries on in step; `loop=true` is the fallback.
- `music.mp3` and `waves.mp3` are power mode backgrounds with loop points in the code. Leave them as is.
- The left and right channels carry different tones. Never convert to mono.
- Favorites (`favs-v1`) and power mode mixes (`mixes-v1`, `mix-v1`) are in each person's browser. Changing
  the keys or their shape loses them. A favorite refers to a track by its `id`, a beat by its place in
  `BANDS` and a strength by its place in `STRENGTH`, so do not rename ids or reorder those lists.
- Shared favorites travel inside the link itself (`#fav=` plus base64 JSON); nothing is uploaded. `readLink`
  treats a link as untrusted: keep its limits on names, tones and levels, and show its text only with
  `textContent`. Links already sent must keep working, so the id and order rule above covers them too.
- iPhone Home Screen apps hold on to an old page, so the app compares itself with the live page whenever it
  is opened (`update`) and reloads if they differ and nothing is playing. No version number to maintain.
- `window.claude` code at the end of the script is for a copy hosted on claude.ai. It does nothing here.

## The player

`player/` is a plain music player for Dane J's whole library, with no beats. It opens from Danesounds (with
`?from=app`, which shows the Back link) and is also an app of its own at `/player/`, with its own icon and
`manifest.json`. It shares no code with `index.html`.

- The MP3s are in three other public repos, `dane-music-1` to `dane-music-3`, because a GitHub Pages site can
  hold 1 GB. `player/library.json` lists albums and tracks: `part` is the repo number, `base` the address
  before it. To move the music to another account, change `base`; to move the player, copy the folder.
- Edit names, order and grouping straight in `library.json`. `kind` is `album`, `jam` or `single`. Albums come
  from Dane's SoundCloud export; dated TMF sessions and "Singles" by year were grouped afterwards.
- Keep the one `<audio>` element, and start the next track directly in its `ended` event: that is what lets it
  go on while an iPhone is locked.
- To take a track down, remove it from `library.json` and delete its MP3 from its `dane-music` repo.

## Thick Calves

A joke section by Dane J, and a permanent part of the app: do not remove it. All of it sits between the two
`THICK CALVES` marks near the end of `index.html`.

## Dane J's tracks

One line in `dane.json` per track, with its file at `audio/dane-<id>.mp3`:

    {"id": "orbital-calm", "title": "Orbital Calm", "file": "Orbital Calm", "for": "calm", "seconds": 1001, "tone": 164.1}

- `for`: `calm`, `sleep`, `rest`, `focus`, `ease` or `mood` shows the track under that feeling and in
  Danesounds. `tunings` shows it in Danesounds only.
- `file` is the original's name, used only by the private repo's script. `seconds` is the length.
- `tone` is the middle pitch in Hz of any beat added on top. The beat is split evenly around it, so 264 with
  Gamma 40 Hz plays 244 left and 284 right. Use a strong note of the track itself, roughly 125 to 265 Hz.
  Tracks tuned to 528 Hz use 264, an octave below. `"beats": true` marks a track that already has beats, so none are preselected.
- To level a track to match the rest (about -21 LUFS), use `binaural/dane.py` in the private repo.
- Keep files under 100 MB, GitHub's limit, and the whole site under 1 GB. Replaced audio stays in the
  git history for good, so do not commit drafts.

## Making your own version

**To try an idea** that may go into the shared app, use a branch. It does not go live:

    git switch -c dane/my-idea
    git push -u origin dane/my-idea

Open a pull request when it is ready to discuss.

**For a custom version of your own**, fork the repo. It gets its own address, and nothing you do there
affects this app:

    gh repo fork mqsack/feel-better-sounds --clone

1. In the fork, open Settings, Pages, and choose Deploy from a branch, `main`, `/ (root)`.
2. It goes live at `https://<your-username>.github.io/feel-better-sounds/`.
3. Change the title in `index.html` and the address in `README.md` so the two are easy to tell apart.
4. To bring in later changes from this repo: `gh repo sync --source mqsack/feel-better-sounds`, run in
   the fork's folder. It stops if the two have diverged; then merge by hand. Do not use `--force`,
   which discards your changes.

A fork of a public repo is public too.

## Wording

Describe sounds as relaxation, not treatment, and make no medical claims. Keep the safety note on the
first screen.
