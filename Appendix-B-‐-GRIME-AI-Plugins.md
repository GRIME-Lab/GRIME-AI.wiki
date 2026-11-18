# Appendix B - GRIME AI Plugins

A plugin is a single Python file that GRIME AI discovers at run time and shows either
as a tab in the ML Image Processing dialog or as an entry in **Tools > Plugins**.
Nothing is compiled in, nothing is registered, and GRIME AI does not have to be
rebuilt: dropping the file in the plugins folder is the whole installation.

---

## 1. Where plugins live

The plugins folder sits under the application's user root:

```
Documents\GRIME-AI\plugins\           (Windows)
~/Documents/GRIME-AI/plugins/         (macOS, Linux)
```

**Tools > Plugins > Open Plugins Folder** opens it and creates it if it is missing.

A plugin is either a single `.py` file in that folder, or a folder of its own
holding the `.py` with its `.ui` files, data and anything else it needs. A folder
is the better choice for anything beyond one file: installing is copying one
folder, uninstalling is deleting it, and two plugins cannot collide over a file
name.

```
Documents\GRIME-AI\plugins\
    quick_tool.py                      a single-file plugin
    image_timestamp_sidecar\           a plugin in its own folder
        image_timestamp_sidecar.py
        requirements.txt
```

In a folder, the plugin's entry point is the `.py` named like the folder, else
`plugin.py`, else the only `.py` present. A folder with several `.py` files and
no such name is skipped, so name the entry point one of those two ways. The
plugin's folder is on `sys.path` while it is imported, so it can import its own
modules by name.

Files whose names begin with `_` or `.` are skipped, so helper modules can live
beside a plugin without being loaded as one.
The Tools menu is rebuilt each time it is opened, so a plugin can be added, edited
or removed without restarting GRIME AI. Tab plugins are loaded when the ML Image
Processing dialog opens.

---

## 2. The smallest working plugin

Save this as `hello_plugin.py` in the plugins folder:

```python
from PyQt5.QtWidgets import QWidget, QVBoxLayout, QLabel, QPushButton

PLUGIN = {
    "title":       "Hello Plugin",
    "class":       "HelloWidget",
    "description": "Demonstrates the smallest possible plugin",
    "surface":     "tools",
    "api_version": 2,
}


class HelloWidget(QWidget):

    def __init__(self, parent=None):
        super().__init__(parent)
        layout = QVBoxLayout(self)
        self._label = QLabel("Nothing clicked yet.")
        button = QPushButton("Click me")
        button.clicked.connect(lambda: self._label.setText("Clicked."))
        layout.addWidget(button)
        layout.addWidget(self._label)
```

Open **Tools > Plugins** and "Hello Plugin" is there.

---

## 3. The PLUGIN dictionary

Every plugin file must define a module-level dict named `PLUGIN`. A file without
one is skipped silently, which is how helper files are ignored.

| Key | Required | Meaning |
|---|---|---|
| `title` | yes | Text shown in the menu or on the tab |
| `class` | yes | Name of the `QWidget` subclass in this file |
| `api_version` | yes | `2` for new plugins; `1` is still accepted for older tab plugins |
| `surface` | no | Where the plugin appears, see below. Defaults to `"ml"` |
| `description` | no | One line shown in the menu's status tip |
| `ui` | no | A Qt Designer `.ui` file to load into the widget, named relative to the plugin file |
| `post` | no | List of method names called on the widget after it is built |

### surface

```python
"surface": "tools"            # Tools > Plugins, in its own window
"surface": "ml"               # a tab in the ML Image Processing dialog
"surface": ["tools", "ml"]    # both
```

Leaving `surface` out means `"ml"`, so plugins written before the Tools menu
existed keep appearing exactly where they always did.

Choose `tools` for anything that stands on its own: a converter, a scraper, a
report generator, an inspector. Choose `ml` when the plugin belongs beside the
segmentation and training tabs and is part of that workflow.

---

## 4. Using a Qt Designer file

Building the interface in Designer instead of in code:

```python
PLUGIN = {
    "title":       "Station Report",
    "class":       "StationReportWidget",
    "ui":          "station_report.ui",
    "post":        ["wire_connections"],
    "surface":     "tools",
    "api_version": 2,
}


class StationReportWidget(QWidget):

    def __init__(self, parent=None):
        super().__init__(parent)
        # No layout here: the .ui is loaded onto this widget before post runs.

    def wire_connections(self):
        self.pushButton_Run.clicked.connect(self._run)
```

The `.ui` file goes in the plugins folder beside the `.py`. GRIME AI calls
`loadUi()` on the widget, then calls each method named in `post`, in order. Put
signal connections and any setup that depends on the loaded widgets in a `post`
method, not in `__init__`, because the child widgets do not exist yet when
`__init__` runs.

---

## 5. What the host guarantees

- **Your widget is constructed with a single optional `parent` argument.**
  `YourClass(parent)` must work.
- **A `tools` plugin is wrapped in its own resizable, non-modal window** titled
  with `title`. It does not block the main window, and its size comes from the
  widget's size hint.
- **A failing plugin never takes GRIME AI down.** An exception during discovery,
  import, construction or `post` is caught and logged to the console, and for a
  Tools plugin a message box names the failure. The rest of the application
  carries on.
- **Imports resolve normally.** A plugin is imported from its file path, so
  `from appcore.Texture import GLCMTexture` and any installed package work as
  they do inside GRIME AI.

---

## 6. Using GRIME AI's own code

`appcore` is the import alias for the application package, so a plugin can use
anything GRIME AI ships:

```python
from appcore.Texture import GLCMTexture, GLCM_NEIGHBOR_ANGLES
from appcore.ImageQualityCheck import ImageQualityAnalyzer
from appcore.utils.fft_utils import fft_radial_profile
from appcore.app_identity import PLUGINS_DIR, APP_ID
from appcore.Save_Utils import Save_Utils
```

Prefer these over reimplementing: a plugin that computes texture with
`GLCMTexture` stays consistent with the rest of the application when that code
changes.

### Keeping a plugin runnable outside GRIME AI

Making the host import optional lets the same file run on its own, which is
convenient for development and for users who want the tool without the
application:

```python
try:
    from appcore.app_identity import PLUGINS_DIR
    USER_ROOT = Path(str(PLUGINS_DIR)).parent
except ImportError:
    USER_ROOT = Path(__file__).resolve().parent


if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MyWidget()
    window.show()
    sys.exit(app.exec_())
```

---

## 7. Long work belongs on a worker thread

Anything that loops over images, hits the network, or takes more than a moment
must not run on the GUI thread, or the window freezes and Windows reports the
application as not responding.

```python
from PyQt5.QtCore import QThread, pyqtSignal


class ScanWorker(QThread):
    progress = pyqtSignal(int, int)      # done, total
    row      = pyqtSignal(str, str)      # one result
    finished = pyqtSignal(int)           # summary

    def __init__(self, folder):
        super().__init__()
        self._folder = folder
        self._cancelled = False

    def cancel(self):
        """Stop after the current item; work already done is kept."""
        self._cancelled = True

    def run(self):
        files = sorted(os.listdir(self._folder))
        for i, name in enumerate(files, start=1):
            if self._cancelled:
                break
            # ... do the work ...
            self.row.emit(name, "done")
            self.progress.emit(i, len(files))
        self.finished.emit(i)
```

In the widget:

```python
self._worker = ScanWorker(folder)
self._worker.progress.connect(self._on_progress)
self._worker.row.connect(self._on_row)
self._worker.finished.connect(self._on_finished)
self._worker.start()
```

Rules that matter:

- **Never touch a widget from `run()`.** Emit a signal and update the widget in
  the slot, which runs on the GUI thread.
- **Never raise a dialog from `run()`.** Ask the user before starting the
  worker, or emit a signal and ask in the slot.
- **Give the user a way out.** A Cancel button that calls `cancel()` and a
  worker loop that checks the flag each iteration.
- **Keep partial results.** A cancelled run should write what it produced rather
  than discarding it.

---

## 8. Settings

A plugin that remembers anything between sessions should keep its own file,
named after the plugin, rather than writing into GRIME AI's configuration:

```python
SETTINGS_FILE = str(USER_ROOT / "Settings" / "my_plugin.json")


def load_settings():
    try:
        with open(SETTINGS_FILE, "r") as f:
            return json.load(f)
    except Exception:
        return {}


def save_settings(settings):
    os.makedirs(os.path.dirname(SETTINGS_FILE), exist_ok=True)
    with open(SETTINGS_FILE, "w") as f:
        json.dump(settings, f, indent=4)
```

Two plugins that need to agree on something can share one file, as the ROI
feature extraction and sensor correlation settings do.

---

## 9. Dependencies and downloads

- **Import heavy or optional packages inside the function that uses them,** not
  at module level. Discovery imports every plugin file to read its `PLUGIN`
  dict, so a module-level `import torch` slows down opening the Tools menu, and
  a missing package there keeps the plugin from being listed at all.
- **Handle the missing package,** and say which one it was and what to install.
- **Never download anything without asking.** If a plugin needs model files or
  reference data it does not have, it must tell the user what is missing, that
  the download needs an internet connection, roughly how large it is, and where
  it will be stored, and then let the user decline. Provide an environment
  variable or setting that forbids downloads entirely, for air-gapped and
  container installations.

---

## 10. Checklist before shipping a plugin

- `PLUGIN` dict with `title`, `class`, `api_version`, and the right `surface`
- Widget constructor takes `parent=None` and nothing else
- Signal connections in a `post` method when a `.ui` file is used
- No long work, and no exceptions, on the GUI thread
- Cancel button for anything that loops
- Errors reported in the interface, not only printed
- Optional imports guarded, with a clear message naming the package
- No silent downloads or writes outside the plugin's own folders
- Runs, or at least imports, with a missing dependency so the menu still builds

---

## 11. Worked example

`image_timestamp_sidecar.py` is a full example of a `tools` plugin: a worker
thread with cancel, its own settings file, an optional OCR dependency with
consent before downloading, results in a table, and a `__main__` block so it
also runs standalone. Read it alongside this chapter.

## 12. Distribution

How plugins are distributed has not been decided. For now a plugin is installed
by copying its `.py` file, and any `.ui` file beside it, into the plugins
folder.
