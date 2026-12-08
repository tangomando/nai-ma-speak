# Changelog

Changes in this fork (tangomando/nai-ma-speak) since norswap/nai-ma-speak v0.3.0, gathered for a pull request back
to it.

## Unreleased

### Windows: the strip can now be read

The Windows companion found the strip but never read a frame ("its frames fail their check"). The cause was the game's
HDR output (`HDROutput 1`): a capture of the game comes back brightened, and the strip's four color levels 0, 85, 170,
255 read as 0, 149, 255, 255. The top two ran together, so about a third of the blocks were misread.

- **HDR:** the addon draws the strip, frame and palette, at half brightness, always. A first version dimmed it only
  while the `HDROutput` CVar was on, but HDR is a hidden setting switched from the console, and the strip could stay
  bright after a switch. At half brightness the levels stay apart whether or not the capture brightens them (tested at
  gains 1, 1.75 and 2), and the strip is less glaring. The companion now tells the sync colors by each channel against
  the brightest one, not a fixed level of 128, so the dimmed strip is found. **This needs the addon and the companion
  from the same version**: an older companion does not find the dimmed strip.
- **Blocks read from their inside:** each block is the per-channel median of its inner pixels, leaving out a 1 px
  border, instead of one pixel at its center. Edge blending (scaling, sharpening) and single noisy pixels no longer
  change a block.
- **No more false finds on scenery:** at 4K, colorful scenery passed for the sync blocks as runs of 1 px every few
  seconds, and each false find held the lock for 3 s. Runs under 2 px are no longer taken for the strip.

### Diagnosing an unreadable strip

- `--decode` prints a diagnosis: how each channel's four levels came back, the two palette colors closest together,
  how many data blocks are ambiguous, and the length and checksum read against the one computed. It also writes it to
  `<picture>.decode.txt`, since the Windows release is a windowed program and its printing never reaches a terminal.
- When the strip stays unreadable, the companion logs that diagnosis (colors and counts, no chat) and saves the strip
  as `strip-unreadable.png` beside `translate.log`, once per run. The picture is encoded chat and stays on the player's
  computer.
- When colors run together, the Status line says so and points to the game's HDR option, Windows HDR and the game's
  brightness, contrast and gamma, instead of only "its frames fail their check".

### Overlay

- **Chat to translate:** a picker on the Overlay tab, whether or not the overlay is anchored, shows which chat window
  the game sends to the overlay, or all chat. The companion cannot reach the game, so picking another copies
  `/tr /window <name>` for the player to paste into chat.
- **Scrolling a hand-placed overlay:** the mouse wheel over the chat window the overlay copies (or the tab on show,
  for all chat) scrolls it, as the wheel over its tab already did for an anchored overlay. Clicks pass through the
  overlay to the game, so it cannot take the wheel itself.
- **Background opacity on a chat tab:** an anchored overlay has its own background opacity (`anchored_opacity` in
  `config.json`), none by default as before.
- **Text size, width and height on a chat tab:** each follows the tab, as before, until its box is unticked; then a
  slider sets it, starting from the tab's value (`anchored_font_size`, `anchored_width`, `anchored_height`, 0 to
  follow). A size of its own keeps the tab's bottom-left corner, where chat lines start, and grows up and to the
  right. The reply box is placed by the overlay's fitted size too.
- **A smaller strip:** blocks are 2 physical pixels instead of 4, so the strip is 128 x 18 pixels instead of 256 x 36,
  a quarter of the area, and carries as much per frame. The finder measures the block size, so either size is read;
  placing the overlay on a chat tab uses `strip::BLOCK` and needs the addon and the companion from the same version.
- **Strip cover (Windows):** "Cover the pixel strip", on by default (`cover_strip`), puts a near-black window over the
  strip. It is marked `WDA_EXCLUDEFROMCAPTURE`, so the player sees a plain dark corner while screen captures, the
  companion's own included, still see the strip. The cover opens parked off screen and is moved onto the strip only
  after the system confirms it is left out of captures; this is checked on every pass, so a cover that captures would
  see never hides the strip. It goes away with the strip and while WoW is out of sight. Not on macOS yet
  (`NSWindow.sharingType = .none` would be the counterpart, but ScreenCaptureKit may not honor it).

### Glossary

- **Remembered translations:** each chat line the companion translates is kept in `glossary.json` beside the
  settings (up to 5000 lines of 60 characters or fewer; the least used go first). A line said again is answered from
  there first: at once, with no request to the backend, and across restarts. "Remember translations" on the Overlay
  tab turns it off; test lines are never remembered.
- **Order of lookup:** remembered line (whole line, spaces collapsed), then the in-session cache, then the backend;
  the answer is remembered. Only incoming chat lines use the glossary: explanations, names and replies do not, and
  the 760 terms remain prompt hints and in-game notes, never a stand-in for a translation.
- **In the game's chat:** the companion writes `Glossary.lua` into the addon's folder (found beside the companion,
  in the usual WoW folders, or set on the Overlay tab), at most every 20 s and only when it changed: the 500 terms of
  the slang and place lists in both scripts (760 entries) and the lines seen at least twice. The addon reads it at login
  or `/reload`, and its chat filter adds the English in grey: the whole line's for a remembered line, or else after up
  to 6 WoW terms, longest match first, Latin terms only as whole words. Links, colors and icons are left alone.
- The notes are addon links of kind G, which do nothing when clicked and are stripped from a line before it is copied
  to the overlay, so the translator never sees them. On by default; `/tr /glossary` or the options turn them off.
- The addon ships `Glossary.lua` with the terms and no lines; a test keeps it in step with the slang lists
  (`translate-companion --write-glossary ../addon/Translate/Glossary.lua` rewrites it). **Adding a file to the toc
  needs a full restart of the game client once; `/reload` is not enough for that.**

### Addon

- `/tr /test <count>` sends made-up chat that looks like the real thing: party, guild, say, whisper, raid, a
  numbered channel and yell lines, from Chinese-named players in their class colors, Traditional and Simplified, one
  with an item link (named in the player's own language, as real links are). They were plain "[Test]: 一" lines.
- New command `/tr /window <name>` (or `/tr /window all`): the same setting as "Lines sent to the overlay" in the
  options, matched without regard to case.
- New strip line `W\t<name>`, sent after each `L`: the chat window the addon copies, empty for all chat. Older
  companions ignore it, and an older addon simply never sends it (the picker then says "Not reported yet").

### Translating, never answering

- A reply typed after `/tr` (or a chat line) that was a question or a request ("how are you?", "can you heal?") was
  sometimes answered by the model instead of translated. The text now goes between `<text>` tags, and every
  translating prompt says it is never addressed to the model: translate exactly what it says, keep a question a
  question, add and leave out nothing, never reply in its own words.
- A reply to be put into Chinese that comes back with no Chinese and not as typed ("gg" stays "GG") is the model
  talking: it is asked once more, told what went wrong; if it answers again, nothing is copied and the note says so.

### The game's own messages are not translated

- A battleground message with a Chinese player's name in it ("爐燈 claims the Snowfall graveyard!") was sent for
  translation, and the model wrote out its reasoning about the name instead. The game's own messages (system,
  battleground, loot, creatures; not emotes or your own whispers), and copied lines no player said (no player link),
  are now translated only when mostly Chinese: at least as many Chinese characters as English words. English with a
  Chinese name is shown as it is; a Chinese client's system message is still translated.
- In the same screenshot, instance chat showed no `[T][?]` links: the game did not let the addon read it.

### Lines the game hides from addons

- Raid warnings and instance chat were reported as not translated. Both are on the addon's list and in the copied
  window; inside instances the game gives chat lines to addons as secret values that no addon may read, which fits.
  The addon now counts the lines it skips as secret, by kind, and `/tr /probe` reports them, so this can be confirmed
  in the game.

### Smaller

- The focused-window check goes by the window title, and asks for the program's name only for an untitled window.
  On Windows asking fails for many programs (those run as administrator, those without version information), and
  xcap logged an error four times a second while one had focus.
- macOS-only window listing code is marked so the Windows build has no dead-code warnings.
- README: Windows marked as tested, the HDR note, the new overlay settings, `/tr /window`, and the new troubleshooting.

### Security review

- The companion opens network connections only to the translation backend chosen in the settings (Claude, Google
  Translate, or an OpenAI-compatible address); nothing else: no telemetry, update check or crash report. In the
  Windows build only `ureq` can open a connection. The Claude key goes only to the Claude address, which the settings
  window does not offer to change.
- The addon sends nothing in the game by itself: no addon messages, whispers or mail. `/tr /test` without a count says
  one fixed line in `/say`, only when typed.
- `Glossary.lua` is run by the game and holds other players' chat: every string is escaped (backslash, quote, control
  characters) and the English cannot hold `|`, so a chat line cannot add code or links. A test tries such a line.
- No clipboard reads, no input sent to other programs; the companion launches only itself (Restart).

### Tested

- Windows 11, 4096x2160 at 100%, WoW: Forever with HDR output on, Claude Haiku backend: the strip is read and chat lines
  are translated.
- Switching with `/tr /window`: the game switched to another window and the companion's picker followed.
- Strip cover: the window sits exactly over the strip (0,0, 256x36) with display affinity 0x11, and the strip is
  read through it. A test window marked the same way vanished from a GDI capture of the screen.
- `cargo test --locked` (79 tests, 16 new) and `cargo clippy --all-targets` clean on Windows. Addon tests pass under
  Lua 5.4 with `unpack = table.unpack`; this machine has no Lua 5.1.
- Glossary in the game: after a full client restart, `/tr /glossary test` reported 760 terms loaded and showed the
  sample with its notes.
- **Not yet checked:** a line learned from translation reaching the game's chat, notes on real incoming chat, the
  scrolling of a hand-placed overlay in the game, the always-dimmed strip in the game (the HDR fix was checked with the version that dimmed it
  only under HDR), the macOS build with these changes, and retail.
