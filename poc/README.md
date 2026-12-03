# vuln-shrink-save2

PoC for Chrome VRP: `showSaveFilePicker` / `showDirectoryPicker` miss the <400x300 suppression added for `showOpenFilePicker`.

## Repro
Serve this folder on localhost, open the index page in Chrome 158+ (Windows 11 x64).

- Save: `index-shrink-save2.html` -> `popup-shrink-save2.html`
  Click the button. Opener navigates to google.com, save dialog opens, popup shrinks to 100x100 (`outer after=178x100`). Dialog stays large over google.com. Save succeeds.
- Directory: `index-shrink-dir.html` -> `popup-shrink-dir.html`
  Same flow. Directory dialog stays, folder contents become readable.

`showOpenFilePicker` in the same shrink flow prints: `File chooser dialog was suppressed because the top-level window size is smaller than the minimum required size (400x300).` and rejects with `AbortError`.

## Reference
- Issue: 479258455
- Fix: 8594882 (`ShowOpenFileThenResizeSmall`, covers open only)
