# Feel better sounds

**Open the app: https://mqsack.github.io/feel-better-sounds/**

**Just the music, all of Dane J's library: https://mqsack.github.io/feel-better-sounds/player/**

Pick a frequency, press play and feel it: a different tone in each ear, over soft music. Drag the dot to blend
the two and set the strength, or stack up to three frequencies. Drift moves through the beat ranges. Below are
longer sessions with music and voice, a power mode for setting your own left and right frequencies, and a
section of music by Dane J. Best on headphones.

App by Matthew Cusack. Music in Danesounds by Dane J, who
keeps all rights to it.

For relaxation, not treatment. Keep the volume low and don't listen while driving. Ask a doctor
first if you have epilepsy or a seizure history.

## Changing it

Anything pushed to `main` is live a few minutes later.

| To change | Edit |
|---|---|
| Words, colours, layout | `index.html` |
| Which Dane J tracks appear, and where | `dane.json` |
| The sounds | the MP3s in `audio/` |

To add a track, put `audio/dane-NAME.mp3` in place and add a line to `dane.json` with `NAME` as its
`id`. `for` is one of `calm`, `sleep`, `rest`, `focus`, `ease`, `mood` or `tunings`, and `seconds`
is its length. `tone` is the pitch for added beats: use one of the track's own notes. Aim for about -21 LUFS so it matches the rest.

The `-start`, `-loop` and `-end` files are cut to join without a gap, so don't re-encode them.

To try changes on your own computer first, run `python3 -m http.server` in this folder and open
http://localhost:8000.

Using a coding agent, or want your own version? See [AGENTS.md](AGENTS.md).
