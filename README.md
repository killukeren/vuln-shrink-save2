# File picker suppression gap: save and directory pickers

Chrome 158.0.8127.89 (Official Build) 64-bit, Windows 11.
Commit 1de57fa19722fa6d6841d4f596c394d015580656-refs/branch-heads/8127_36.

`showOpenFilePicker` is suppressed when the top-level popup window shrinks below
400x300. `showSaveFilePicker` and `showDirectoryPicker` are not. The dialog stays
on screen, the handle is delivered, and the attacker page can write to, or read
from, what the user picked.

## Files

- `poc/control-open/` - control: `showOpenFilePicker` in the same flow. Dialog is
  suppressed, promise rejects with `AbortError`:
  `File chooser dialog was suppressed because the top-level window size is smaller than the minimum required size (400x300).`
- `poc/save/` - `showSaveFilePicker`. Dialog survives, file written and read back.
- `poc/dir/` - `showDirectoryPicker`. Dialog survives, folder contents enumerated.
- `exfil.py` - stdlib catcher that records what the attacker page received.

## Run

    python -m http.server 8080
    python exfil.py 9999

Open the index page from the http server on localhost, click anywhere, then click
the button in the popup.

Sequence in the popup: opener navigates to google.com, the picker opens over it,
300ms later the popup shrinks to 100x100. Console prints `outer after=178x100`.
Pick a file or folder. The handle is accepted by the attacker origin, and
`exfil.log` records the name, bytes written or read back, and folder entries.

## Reference

- Issue 479258455 (fixed)
- Fix 8594882: `[FileChooser]: Fix and re-enable ShowOpenFileThenResizeSmall on Mac`
  This fix and its test cover `showOpenFilePicker` only.
