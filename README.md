# pi-tmux-image

View images and browse PDFs in [Pi](https://pi.dev) inside tmux. Open the viewer to zoom and pan.

## Demo

Image display, zoom/pan and PDF viewing (1 min 16 sec). View fullscreen for clearer text.

https://github.com/user-attachments/assets/30a2393a-9f01-4958-9c75-bd5237e9594e

## Setup

Requires **interactive Pi inside tmux**, **Ghostty ≥1.0, Kitty ≥0.28 or Rex ≥1.0**,
truecolor and local images enabled. Use one tmux layer and one attached client.
**Rex support is experimental:** inline image display is confirmed with Rex
server 1.0.1 / Mac app 1.0.0, tmux 3.8 and Pi 1.8.0. Viewer controls, resizing
and reconnect behavior still need visual verification.
For PDFs, install **Poppler** with `pdfinfo` and `pdftoppm` on Pi's PATH.
Leave Pi's `terminal.images` at its normal `auto`; forcing `kitty` is unsupported.

Enable passthrough and install:

```sh
tmux set-option -g allow-passthrough on
pi install git:github.com/micha/pi-tmux-image
```

For future sessions, add `set -g allow-passthrough on` to `~/.tmux.conf`.
For a first install, run `/reload` inside Pi. When updating an already-loaded
version, restart Pi and resume the session: `/reload` can retain imported module
code (observed on Pi 1.0.3 and 1.8.0).

## Use

```text
/tmux-image /path/to/image.png
/tmux-pdf /path/to/document.pdf
/tmux-image view
```

Use `/tmux-image view` to open stored images/PDFs, or ask the assistant to display a file.
Run `/tmux-image` by itself to list subcommands, or type it followed by a space
and press Tab.
Paths are relative to Pi's working directory; spaces need no quotes. Use `./` if a
relative path begins with a subcommand as its first word.

- `+` / `-`: zoom; `0`: fit and recenter.
- `h` / `j` / `k` / `l`: pan left / down / up / right.
- PDFs: `n` / PageDown: next; `p` / PageUp: previous; `g`, page number, Enter to jump.
- Escape closes (or cancels a page jump).

In **fullscreen mode**, click an image to open, wheel to zoom, drag to pan.
Regular mode is keyboard-only. If images disappear, run `/tmux-image refresh`.
Use `/tmux-image stats` for local graphics diagnostics.
Viewing uses stored copies, not live files. PDF zoom adds no extra detail.
Closing or changing pages can require a fresh upload of the cached image; pan and zoom reuse the current upload.

## PDFs and privacy

The transcript shows **only page 1**; browse other pages in the viewer.

- **Up to 32 MiB:** Keep automatically stores the captured original in the session.
  Above that, choose **Keep / Temporary / Cancel**.
- **Temporary:** browsing is lost on reload, switching sessions or exit; the preview remains in history.
- **Keep:** sessions, copies and exports can carry the **whole PDF**, including unseen pages.
  Large documents can increase memory use and slow saving/loading.

Local viewing is independent of `images.blockImages`: it blocks model access, **not storage**.
Original PDF bytes and later pages are not sent to the model.

## Remote clipboard

Press **Ctrl+V** or run `/tmux-image paste` in interactive Pi inside tmux with
**Ghostty ≥1.4**. Ghostty may ask for clipboard permission. Copy and paste images
**one at a time**, waiting for each dialog to finish. You can stage up to **4 still,
noninterlaced PNGs, 8 MiB each and 16 MiB total**. Your next interactive prompt
attaches them in paste order after any existing attachments. Nothing is submitted
automatically. Use `/tmux-image paste clear` to remove all pending PNGs.

- **Stay in the same focused pane; do not type while the dialog is open.**
- **Ctrl+C** cancels the current import, not earlier pastes, but keeps waiting.
  It does not cancel terminal permission/read; resolve that before leaving or restarting Pi.
- **Ctrl+Q twice** warns, then leaves anyway; late replies may enter your draft.
  Escape keeps the dialog open. New reads stay blocked while unresolved.

The paste shortcut opens the PNG dialog, with no native/text-paste fallback. **Cmd+V remains
ordinary terminal text paste.** Submitted images use normal Pi storage/model
policy; `images.blockImages` blocks model access, not storage.

### Shortcut preferences

Run `/tmux-image configure`, select **view**, **refresh**, **stats**, **paste**, or
**configure**, then type a shortcut such as `ctrl+shift+v` or `f8`. Press **Tab**
for suggestions, use ↑/↓ and Enter to fill one, then press Enter to save. Submit
an empty binding to remove it, or press Escape to go back without saving.
Suggestions and saves reject keys already assigned to Pi or another tmux-image
command, except for paste's intentional Ctrl+V overlap with Pi's native paste.

Bindings are saved in `tmux-image-shortcuts.json` in Pi's agent directory. Run
`/reload` in each instance using that directory after finishing any clipboard read
and submitting or clearing staged PNGs. The old `PI_TMUX_IMAGE_PASTE_SHORTCUT`
environment variable is no longer used.

Shortcuts are only registered inside tmux with a valid pane context. Only paste
has a default (**Ctrl+V**); removing it restores Pi's native key handling.
`/tmux-image paste` still works without a shortcut.

Pi's native Ctrl+V overlap warning is separate. Optionally **merge** this into your
agent directory's `keybindings.json` to retain native paste on an unused alternative
key (or use `[]` to disable it); the extension never edits `keybindings.json`:

```json
{ "app.clipboard.pasteImage": "alt+v" }
```

Check `/hotkeys` and host conflict warnings if a key does not activate; reserved
bindings and other extensions may take precedence. Do not use command-plus-Enter
terminal macros to paste into a draft.

[Details, limits and verification](docs/clipboard-paste.md).

More: [PDF caveats](docs/pdf-document-viewer.md) · [terminal compatibility](docs/capabilities.md).
