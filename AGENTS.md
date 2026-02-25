# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Desktop Pet — a single-file Python/tkinter app (`pet.py`) that animates a walking duck sprite on the desktop. No third-party dependencies, no build system, no tests.

### System dependency

`python3-tk` must be installed (`sudo apt-get install -y python3-tk`). This is a system package, not a pip dependency — the update script handles it.

### Linux compatibility caveat

`pet.py` uses `wm_attributes('-transparentcolor', 'black')` which is **Windows-only**. On Linux/X11, this attribute raises `_tkinter.TclError`. To run on Linux, launch via a wrapper that patches out the unsupported call:

```bash
python3 -c "
import tkinter as tk
original = tk.Wm.wm_attributes
def patched(self, *args):
    if args and '-transparentcolor' in str(args):
        return ''
    return original(self, *args)
tk.Wm.wm_attributes = patched
exec(open('pet.py').read())
"
```

The black background behind the duck will be visible instead of transparent — this is expected on Linux.

### Running the app

- **Windows (native):** `python pet.py`
- **Linux / Cloud VM:** Use the wrapper above, or see the README.

### Lint / Test / Build

- No linter configured in the repo.
- No automated tests exist.
- No build step required — run `pet.py` directly.
