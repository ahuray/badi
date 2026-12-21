# Word suggestion

A word suggestion is the grey continuation Badi shows while you type. Tab takes the next word, Ctrl+Right takes all of it, and Escape dismisses it. On an Fcitx field, Ctrl+Shift+Y also takes all of it when a continuation is showing, and otherwise the app receives that key. Ctrl+Shift+Space asks when nothing is showing. On a continuation that is already showing, the same chord in an Fcitx field, Obsidian, or Neovim lists up to four other first words. A digit shows that word's continuation, and in Fcitx a click does too. Escape dismisses the list in Fcitx and Obsidian; in Neovim, leaving Insert mode dismisses it. Pressing the chord again lists the rest. After three new continuations, or when none remain, further presses cycle. Bash does not use that chord: Ctrl-X, then Tab asks, and Ctrl-X, then Tab again accepts the whole continuation.

## Sub-features

- `suggest-show` shows a continuation for the text before the caret.
- `suggest-accept-word` inserts only the next word and keeps the rest available. On an Fcitx field, a second Tab pressed before that rest returns is held for the next word.
- `suggest-accept-all` inserts the whole continuation. Ctrl+Right does this. On an Fcitx field, Ctrl+Shift+Y does it when a continuation is showing.
- `suggest-dismiss` removes the continuation without changing the text.
- `suggest-request` asks for a continuation when automatic suggestions are quiet.
- `suggest-alternatives` on a shown continuation in an Fcitx field, Obsidian, or Neovim lists up to four other first words. A digit shows that word's continuation, and in Fcitx a click does too. Escape dismisses the list in Fcitx and Obsidian; in Neovim, leaving Insert mode dismisses it. Pressing the chord again lists the rest; after three new continuations, further presses cycle. Bash does not offer this.
- `suggest-literal-tab` on an Fcitx field types a real Tab with Ctrl+Shift+Tab and does not accept.

## How to get to it (user POV)

- In an allowed field on Hyprland with Fcitx, type and pause, or press Ctrl+Shift+Space.
- In Bash, press Ctrl-X, then Tab. Ctrl-X, then Tab again accepts the whole continuation. Ctrl-X, then Escape dismisses. Bash does not bind Ctrl+Shift+Space.
- In an Fcitx field, with a continuation already showing, press Ctrl+Shift+Space. Up to four other first words appear as numbered candidates. Press a digit or click a word to show that word's continuation. Escape dismisses the list. Press the chord again to list the rest. After three new continuations, the chord cycles. Tab accepts the next word, and Ctrl+Right or Ctrl+Shift+Y accepts the whole continuation. A second Tab pressed before the remainder returns is held for the next word.
- In Obsidian or Neovim, with a continuation already showing, press Ctrl+Shift+Space. The grey text becomes a numbered list of up to four other first words. Press a digit to show that word's continuation. In Obsidian, Escape dismisses the list. In Neovim, leaving Insert mode dismisses it. Press the chord again to list the rest. After three new continuations, the same chord cycles. Tab and Ctrl+Right accept whatever is showing. A click picks a word only in Fcitx.
- In a Neovim prose buffer, pause while typing, then Tab or Ctrl+Right. Leaving Insert mode dismisses.
- In Obsidian, pause, then Tab or Ctrl+Right (Command+Right on that app's chord).
- In a Xournal++ text cell, Tab asks and Tab again accepts a word.
- On an Fcitx field, Ctrl+Shift+Tab retires the suggestion and the app receives Tab. Where Badi would not take Tab, that chord stays the app's key. Obsidian, Neovim and Bash do not bind that chord.

## Driving it with verify-badi

Preconditions:

- Headless: the Bash grant from the feature index is loaded, and `verify-badi.sh doctor` exited 0 for this run id.
- The phrase fixture only completes `thank you`, `looking forward`, `the next step`, and `please`.
- Desktop entry points need a Hyprland and Fcitx session. They are not driven by the command below.

- **Show and accept on the Bash bridge.** This is the Ctrl-X Tab entry, without a terminal. Run `.cursor/skills/verify-badi/verify-badi.sh drive word-suggestion`. The bridge transcript starts with `READY`, then `SUGGEST` and `INSERT` both decode to ` for your time`, then `DONE`. `status-after-word-suggestion.json` has `sessions` 0 and `commits_applied` one higher than the before file. Exit code of the helper is 0. Evidence is `drive-word-suggestion.txt` and the two status files. That accept is the whole continuation, which is what Bash does.
- **Alternatives.** The phrase fixture's later texts for `thank you`, after ` for your time`, are ` so much` and then ` again`. On Fcitx, Obsidian, and Neovim the numbered list shows the first words `so` and `again`; picking one shows that text. Fcitx picks by a digit or a click. Obsidian and Neovim pick by a digit. The Bash bridge has no alternatives operation, so this drive does not request one. Pressing the chord or a digit needs Fcitx, Obsidian, or Neovim, and a click needs Fcitx. A cloud VM cannot do that.
- **Grey preview in Bash.** When `adapters/shell/build/badi-preview.so` exists, export the run's `instance.env` and run `python3 adapters/shell/test.py`. The PTY shows the grey continuation, the buffer becomes `thank you for your time`, undo restores the prefix, and the script prints that no line was submitted. Building the preview needs Bash headers (`builtins.h`, Ubuntu package `bash-builtins`) and Readline headers (`readline/readline.h`, Ubuntu package `libreadline-dev`). Without them the journey fails on the missing `.so`; do not skip it and cite the bridge instead.
- **Desktop field.** Focus disposable text in an allowed app, type, and accept with Tab, Ctrl+Right, or, on Fcitx, Ctrl+Shift+Y. Capture a screenshot or recording that shows the grey text and the field after accept. `badi debug log --json` is the trace when `badi debug on --text` was turned on for that attempt. A cloud VM has no Hyprland seat and no Fcitx, so it cannot press those keys or show grey text in a window.

## Gotchas

- The bridge proves the authorized insert. It does not paint grey text and it does not press a key. The Bash PTY test paints grey ANSI when `badi-preview.so` is built; it still does not prove a Hyprland pixel or a physical key. `suggest-accept-word`, a held second Tab, Escape, Ctrl+Shift+Space on a shown suggestion, Ctrl+Shift+Y, a digit or click on an alternative list, and Ctrl+Shift+Tab on a real field stay unverified until those entry points are driven.
- A turned-down next word stays out until you ask for it and take it ([Suggestion limits](../../../../broker/README.md#suggestion-limits)). The phrase fixture does not stand in for that memory. It completes a trigger only when the request is English, nothing follows the caret, and the last line with leading whitespace removed matches that trigger, ignoring case. `thank you` matches. `thank you ` with a trailing space does not, and that abstention is the fixture rule.
- `badi length short` does not shorten this fixture. The phrase provider ignores suggestion length, so ` for your time` is still the whole continuation. A shorter grey suggestion is the local model, in [Suggestion length](./suggestion-length.md).
- Tab with no suggestion stays Tab. Do not treat a focused field that ignored Tab as an accepted suggestion.
- The headless instance grants Bash only. Neovim, Obsidian, and Fcitx apps fail closed against it.
- Fcitx `commitString` shows the text was dispatched. It does not show the app applied it, and undo on an IME-parity app may merge with earlier typing.
- A phrase hit is fixture evidence. The local model is a different run.
