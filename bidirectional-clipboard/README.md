# Bidirectional Clipboard: Mac ↔ reMarkable Paper Pro Move

> **What this is:** A human-readable architecture note and **AI-agent-ready build spec** for a local, zero-cloud **4-quadrant bidirectional clipboard** between a computer and a reMarkable tablet:
> - **Tablet → Computer (Image — `Lasso-to-Clipboard`):** Circle any handwritten sketch or note with the native lasso tool, tap one button, and press `⌘V` / `Ctrl+V` inside any AI chat or desktop app—without leaving your draft or exporting a whole page.
> - **Tablet → Computer (Text — `Universal Copy Mirror`):** Select text in any PDF, EPUB, or Notebook and tap the **native `Copy` button**—the tablet keeps its normal local clipboard while silently mirroring the copied plain text to your computer clipboard (zero extra buttons).
> - **Computer → Tablet (Image & Text — `Paste from Computer`):** Copy an image or plain text on your computer, tap **Share → Paste Mac** inside a native Notebook, and insert it straight onto the page as a movable native image or normal-sized body text.
>
> **Why a blueprint instead of a one-click plugin:** This workflow pairs two pure-QML device patches (XOVI) with a lightweight local HTTP bridge on your computer. Because it depends on your LAN IPs, SSH keys, OS clipboard API, and reMarkable hardware model, a hardcoded package breaks immediately on someone else's machine. Hand this document to any modern AI coding agent and it can adapt and build a working version for your exact setup.

---

## Quick Start: Use With an AI Coding Agent

If you use **Claude Code, Cursor, Codex, Antigravity**, or another terminal-capable AI coding agent:

1. Attach this Markdown file (or paste its contents) into your agent session.
2. Send this prompt:

```text
Read the attached Bidirectional Clipboard blueprint. Before writing any code or running commands, ask me 4 short questions to map my environment:
1. My reMarkable model and firmware version
2. My computer OS (macOS / Windows / Linux)
3. Whether Developer Mode, Wi-Fi SSH, and XOVI + qt-resource-rebuilder are already set up
4. My computer's LAN IP and reMarkable's LAN IP (and whether I also want USB-C 10.11.99.2 fallback)

After I answer, adapt this blueprint to my setup and guide me step by step through Phases 1–4, verifying each checkpoint before moving to the next.
```

3. Answer the agent's 4 questions and follow its checkpoints.

---

## 1. Interaction Design & Boundaries

### Direction A1 — Tablet → Computer Image (Lasso-to-Clipboard)
1. Circle any handwritten sketch, diagram, or note using the native **Select (lasso)** tool.
2. Tap the **Send to Computer** button (`screen_share` icon) added to the floating lasso menu.
3. The selection box and floating menu hide automatically; the computer captures that exact region in full-color RGB PNG and writes it to the OS clipboard.
4. A brief toast (`Copied to clipboard` / retry) appears on the tablet.
5. On your computer, press `⌘V` (or `Ctrl+V`) inside your active AI chat or document. Your typed draft stays intact, and the sketch attaches as a previewable image.

### Direction A2 — Tablet → Computer Text (Native `Copy` Mirror)
1. Select text anywhere on the tablet—PDF, EPUB, or native Notebook text—and tap the **built-in `Copy` button**.
2. Native on-device copy works untouched, while a background `Connections` listener on `xochitl`'s global `Clipboard.textChanged` singleton asynchronously `POST`s `Clipboard.textString` to `/clip-text` on your computer.
3. On your computer, press `⌘V` / `Ctrl+V` immediately. If your computer is offline/away, the background request fails silently with zero UI lag.
   - *Design trade-off:* Mirroring native `Copy` avoids adding another button to the narrow PDF/Notebook selection bar and works like Apple Universal Clipboard, at the cost of overwriting your computer's clipboard even when copying text strictly for tablet-internal pasting. If you prefer explicit isolation, add a dedicated button in `PdfTextSelectionHandler.qml` / `TextSelectionMenu.qml` instead.

### Direction A2 — Tablet → Computer Text (Native Copy Mirror)
┌─────────────────────────────────────┐         ┌──────────────────────────────────────────┐
│  reMarkable Tablet (com.remarkable) │         │  Computer (Local HTTP Bridge :19280)     │
│                                     │         │                                          │
│  1. Select text in PDF/EPUB/Notebook│         │                                          │
│  2. Tap native "Copy" button        │         │                                          │
│  3. Clipboard.textChanged fires     │         │                                          │
│  4. POST /clip-text { text } ───────┼────────►│  5. Lock + 1.5s dedup guard              │
│     (silent async; zero UI lag)     │         │  6. Write UTF-8 to OS clipboard          │
└─────────────────────────────────────┘         └──────────────────────────────────────────┘

Direction B — Computer → Tablet (Paste Image or Plain Text)
1. Copy any image (PNG/TIFF screenshot, web image, diagram) or plain text on your computer.
2. On the tablet, open **Share → Paste Mac** inside a native Notebook.
3. The tablet calls `GET /mac-clip` on the local bridge:
   - **If your clipboard holds an image:** The bridge flattens transparency onto white (for clean e-ink rendering), scales it down to fit the tablet's 226-DPI scene safe box (`700 × 1160 px` on Paper Pro Move), streams the PNG over SSH to `/tmp/mac_clip.png`, and the tablet inserts it as a native movable/resizable scene image—auto-selecting it so you can drag or resize immediately.
   - **If your clipboard holds plain text:** The bridge returns UTF-8 text; the tablet focuses (or creates) the root text document, switches the paragraph style to **Paragraph** (standard body size, avoiding oversized heading text), and inserts the text cleanly with the system's built-in `NotoSansSC` / Latin fonts.

### Deliberate Boundaries
- **LAN-only, zero cloud:** No third-party servers, no reMarkable Cloud sync round-trip.
- **No auto-send:** Captured sketches land in your computer clipboard so you keep full control over where they go.
- **Atomic clipboard updates:** If capture or encoding fails, your existing computer clipboard is never wiped.
- **Zero extra device binaries:** Both tablet patches are pure QML (`.qmd`), requiring no cross-compiled C/Go daemon on the tablet.

---

## 2. Architecture & Data Flow

```text
Direction A — Tablet → Computer (Lasso-to-Clipboard)
┌─────────────────────────────────────┐         ┌──────────────────────────────────────────┐
│  reMarkable Tablet (XOVI + QML)     │         │  Computer (Local HTTP Bridge :19280)     │
│                                     │         │                                          │
│  1. Circle area with Lasso tool     │         │                                          │
│  2. Tap "Send to Computer" icon     │         │                                          │
│  3. Hide selection box & menu       │         │                                          │
│  4. Wait 220ms for e-ink clear      │         │                                          │
│  5. POST /clip?x=&y=&w=&h= ─────────┼────────►│  6. SSH into tablet (key-based, no pass) │
│                                     │         │  7. Locate & read xochitl framebuffer    │
│                                     │         │     via /proc/<pid>/smaps & /mem         │
│                                     │         │  8. BGRA → RGB, crop (x,y,w,h), PNG      │
│                                     │         │  9. Write PNG to OS clipboard            │
│ 11. Show toast ("Copied" / retry) ◄─┼─────────┤ 10. Return JSON { ok: true, ... }        │
└─────────────────────────────────────┘         └──────────────────────────────────────────┘

Direction A2 — Tablet → Computer Text (Native Copy Mirror)
┌─────────────────────────────────────┐         ┌──────────────────────────────────────────┐
│  reMarkable Tablet (com.remarkable) │         │  Computer (Local HTTP Bridge :19280)     │
│                                     │         │                                          │
│  1. Select text in PDF/EPUB/Notebook│         │                                          │
│  2. Tap native "Copy" button        │         │                                          │
│  3. Clipboard.textChanged fires     │         │                                          │
│  4. POST /clip-text { text } ───────┼────────►│  5. Lock + 1.5s dedup guard              │
│     (silent async; zero UI lag)     │         │  6. Write UTF-8 to OS clipboard          │
└─────────────────────────────────────┘         └──────────────────────────────────────────┘

Direction B — Computer → Tablet (Paste Image or Plain Text)
┌─────────────────────────────────────┐         ┌──────────────────────────────────────────┐
│  reMarkable Tablet (ShareMenu.qml)  │         │  Computer (Local HTTP Bridge :19280)     │
│                                     │         │                                          │
│  1. Tap Share → "Paste Mac"         │         │                                          │
│  2. Close Share menu                │         │                                          │
│  3. GET /mac-clip ──────────────────┼────────►│  4. Read OS clipboard (PNG / TIFF / Text)│
│                                     │         │  5a. Image: flatten alpha on white,      │
│                                     │         │      fit ≤700×1160px, stream over SSH  │
│                                     │         │      to /tmp/mac_clip.png              │
│  6. Receive JSON { kind, ... } ◄────┼─────────┤  5b. Text: return UTF-8 string directly  │
│  7a. Image: insertImageFileAsScene  │         │                                          │
│      Item + selectImageAtPoint      │         │                                          │
│  7b. Text: focusRootDocument →      │         │                                          │
│      cycleParagraphStyle(2) →       │         │                                          │
│      replaceText                    │         │                                          │
└─────────────────────────────────────┘         └──────────────────────────────────────────┘
```

---

## 3. Verified Baseline & Real-World Gotchas

Everything below was built and verified on real hardware:
- **Tablet:** reMarkable Paper Pro Move (`chiappa`, `aarch64`, firmware `3.30.0.117`)
- **Tablet Mod Stack:** Developer Mode + Vellum + XOVI + `qt-resource-rebuilder` + firmware-matched `hashtab`
- **Computer:** macOS (Apple Silicon), Python 3 + `Pillow`, LaunchAgent running in the logged-in GUI (`Aqua`) session

> **Important for AI Agents — Do NOT copy hardware constants blindly across models:**
> The framebuffer geometry below is verified for **Paper Pro Move (`chiappa`)**. If the user has a **reMarkable 2** or full-size **Paper Pro**, probe their device's resolution, pixel format, and `/proc/<pid>/maps` layout in Phase 1 before writing the capture code.

### Gotcha A — Framebuffer Geometry, VMA Merging & Guard Pages (Paper Pro Move)
- **Geometry:** `FB_WIDTH = 954`, `FB_HEIGHT = 1696`, `FB_STRIDE_PX = 960`, pixel format `BGRA` (4 bytes/pixel), payload `960 * 1696 * 4 = 6,512,640` bytes (`0x636000`), page-aligned glibc `mmap` allocation `FB_MAPPING_SIZE = 6,516,736` bytes (`0x637000`).
- **Convert `BGRA` → `RGB`:** Drop the alpha channel (`img.convert("RGB")`) before encoding PNG. DRM framebuffers often carry dummy alpha bytes that make RGBA PNGs render completely transparent in chat apps.
- **Why `/proc/<pid>/maps` heuristics break across restarts:** `libepaper.so` allocates two `0x637000` software framebuffers via glibc `malloc` (backed by anonymous `mmap`). Linux's `vma_merge()` freely merges adjacent anonymous `rw-p` VMAs—into `0x837000` (merged with `0x200000`) or `0xc6e000` (`2 × 0x637000`), and not always directly adjacent to `/dev/dri/card0`. Worse, `xochitl` has 16+ `/dev/dri/card0` mappings, and a later one can be followed immediately by a sparse `64.5 MB` anonymous arena (`Rss: 152 kB`, `VmFlags: ... gu ...` guard pages) whose `/proc/<pid>/mem` read fails with kernel `EIO` (`Input/output error`).
- **Root-level locator (used below):**
  1. Parse `/proc/<pid>/smaps` and keep only anonymous `rw-p` VMAs with `size >= 0x637000`, **`Rss >= 6364 kB`** (fully resident in RAM—eliminates sparse arenas), and **no `gu` flag in `VmFlags`** (eliminates guard-page `EIO`).
  2. Probe the first 16 bytes at each candidate VMA's `start` and `end - 0x637000` (covering unmerged, head-merged, tail-merged, and double-FB merges) for the glibc `mmap` chunk header (`prev_size == 0`, `IS_MMAPPED` bit `0x2` set, `chunk_size` in `[0x636000, 0x637000]`).
  3. Slice BGRA pixels starting at offset `+16` (`raw[16 : 16 + needed]`) to skip the 16-byte glibc chunk header cleanly, and aggregate errors across all candidate hosts so a USB-C fallback timeout never hides the primary LAN error.

### Gotcha B — Native Notebook Insertion APIs (`xochitl 3.30.0.117`)
- **Finding `SceneController` from `ShareMenu.qml`:** Walk up to the window root (`while (r && r.parent) r = r.parent`) and depth-first search children for an item whose `.controller` exposes `typeof item.controller.insertImageFileAsSceneItem === "function"`.
- **Inserting images:**
  - Call `ctrl.insertImageFileAsSceneItem("file:///tmp/mac_clip.png", Qt.point(0, 750))` to center the image in the viewport.
  - Wait `250ms` and call `ctrl.selectImageAtPoint(Qt.point(0, 750), 0)` so the newly inserted image is selected and immediately draggable/resizable.
  - **Flatten alpha onto white on the computer side:** Transparent PNGs from web/macOS screenshots look broken or dark on e-ink unless composited onto `(255, 255, 255)` before sending.
  - **Scale to 226-DPI scene units, not raw physical pixels:** reMarkable's Notebook scene coordinate system runs at a universal `226 DPI` across models. On Paper Pro Move (`954 × 1696 @ 264 PPI`), the full screen is only **`~817 × 1452` scene units** (`954 × 226 / 264 ≈ 817`). Because `insertImageFileAsSceneItem` maps image pixels roughly `1:1` into scene units, even an `860 px` wide image fills 100% of the viewport width; capping the bounding box to **`700 × 1160 px`** (~85% width × ~80% height) keeps pasted images comfortably inside the screen without manual shrinking.
- **Inserting plain text & avoiding oversized heading text:**
  - `xochitl`'s native Notebook text engine does **not** expose an arbitrary `setFontSize(pt)` API; font size is tied to discrete `scene::ParagraphStyle` types (`Title`, `Subheading`, `Subheading2`, `Paragraph`, `Bulletpoint`, `CheckboxUnchecked`, `NumberedList`), where `ParagraphStyle.fontSize()` is read-only.
  - On a blank Notebook page, `createRootDocument()` + `focusRootDocument(Qt.point(0, 300))` often starts on a heading style. Waiting `200ms`, calling **`ctrl.cycleParagraphStyle(2)`** (`Paragraph` body style in `3.30.0.117`), waiting `120ms`, and then calling `ctrl.replaceText(txt, 0, 0, 0)` reliably lands normal body-sized text (with built-in `NotoSansSC` CJK support).
  - *Warning:* Passing `1` to `cycleParagraphStyle` switches to a heading/subheading style, NOT body text.

### Gotcha C — QML Injection Points, Global `Clipboard` Singleton & Dual-Instance Pitfall
- **Global `Clipboard` singleton (Direction A2):** `xochitl`'s unified `Clipboard` singleton (`textChanged` signal + `textString` property/method) lives in **`com.remarkable 1.0`**. Inside `ShareMenu.qml` (which is under `/qt/qml/xofm/libs/toolbar/qml/`), `Clipboard` is `undefined` unless you add **`IMPORT com.remarkable 1.0`** at the top of the `AFFECT` block (before `TRAVERSE`).
- **`qmldiff` parser limitation on `target:` bindings:** `qmldiff` rejects inline `!==` expressions inside QML property assignments (e.g., `target: typeof Clipboard !== "undefined" ? Clipboard : null`). Instead, bind `target: item.clipTarget` and assign `clipTarget` inside `Component.onCompleted`.
- **`ShareMenu.qml` dual instantiation & `NSPasteboard` race:** `xochitl` instantiates `ShareMenu.qml` **twice** per document view. Both instances receive `Clipboard.textChanged` simultaneously and send two `POST /clip-text` requests milliseconds apart. Always guard `write_text_to_clipboard()` on the computer side with a mutex (`threading.Lock`) and a short identical-text dedup window (~1.5s) so concurrent JXA `NSPasteboard` writes never collide.
- **Lasso menu (Direction A1):** `/qml/common/SceneSelectionHandler.qml` → `Item#selectionRoot > SelectionContextualMenu#tools`, insert before `ArkControls.ContextualMenu.Button#selectionDelete`.
  - Map selection bounds to root screen coordinates with `selectionRoot.mapToItem(null, ...)`.
  - Hide `selectionRoot.controlsAreVisible = false; selectionRoot.tinted = false;` and wait **`220ms`** before calling `POST /clip` so the floating menu and tint do not appear in the screenshot.
  - Mount the toast `Rectangle` under `Item#selectionRoot` (not inside `tools`) and keep `visible: false` until `XMLHttpRequest.DONE`.
  - Do not rely on `xhr.timeout` in Qt QML; use a dedicated QML `Timer` (~10s) calling `xhr.abort()`.
- **Share menu (Direction B):** `/qt/qml/xofm/libs/toolbar/qml/ShareMenu.qml` → `ToolbarTool#root > ColumnLayout`, insert after `SendByEmailButton`. Close the foldout immediately (`root.foldout.visible = false; root.selected = false;`) before calling `GET /mac-clip`.
- **Icons:** `ArkImageProvider` only loads built-in `qrc:/ark/icons/*` assets (e.g., `qrc:/ark/icons/screen_share`).

### Gotcha D — Tablet Persistence & Firmware Updates
- **Disable Auto-Update:** Set `AutoUpdate=false` in `xochitl.conf`. An OTA update switches root partitions and invalidates your XOVI `hashtab`.
- **Autostart persistence:** `/etc` on reMarkable is a volatile memory overlay by default. Any `xovi-autostart.service` must be persisted to the real root partition and ordered after `xochitl-home-ready.target` (because encrypted `/home` mounts after early boot).

### Gotcha E — Computer Clipboard, LaunchAgent & OS Adaptation
- **macOS `NSPasteboard` via JXA (`osascript -l JavaScript`):** Zero external Python packages (no `pyobjc`).
  - Writing PNG: `pb.setDataForType(data, $.NSPasteboardTypePNG)` (macOS synthesizes TIFF alongside it for Electron/browser/native `⌘V`).
  - Reading clipboard: check `$.NSPasteboardTypePNG`, then `$.NSPasteboardTypeTIFF`, then `$.NSPasteboardTypeString`.
  - **JXA syntax trap:** Zero-argument Objective-C methods are property accesses in JXA. Write `pb.clearContents;` — **NOT** `pb.clearContents()`.
  - **GUI session & SSH key:** A macOS LaunchAgent in `~/Library/LaunchAgents/` runs in the user's `Aqua` session and can access `NSPasteboard`, but cannot unlock Keychain-protected SSH keys. Use a dedicated passphrase-less SSH key (`IdentitiesOnly=yes`).
- **Windows / Linux adaptation (for the AI Agent):**
  - Keep the exact same HTTP contract (`POST /clip?x=&y=&w=&h=` and `GET /mac-clip`).
  - Swap only the clipboard read/write helpers:
    - **Windows:** PowerShell `System.Windows.Forms.Clipboard::SetImage` / `GetImage` / `GetText`.
    - **Linux:** `wl-copy` / `wl-paste` (Wayland) or `xclip` (X11).

### Gotcha F — Network & Multi-Environment Notes
- **Primary (verified):** Static/reserved home LAN IPs (`<HOST_IP>:19280` ↔ `<DEVICE_IP>`). Put your primary active host IP first in the QMD host array—an unreachable first IP adds ~6 seconds of TCP timeout before falling back.
- **Optional multi-network design (untested extension for travel):**
  - **Computer → Tablet:** Read `self.client_address[0]` from the incoming HTTP request as the first SSH target before falling back to static IPs (automatically handles `10.11.99.1` over USB-C, LAN IP at home, or hotspot IP on the road).
  - **Tablet → Computer:** Ordered fallback list: `10.11.99.2` (USB-C direct, immune to hotel/cafe AP isolation) → Home LAN IP → `<mac-hostname>.local` (mDNS on personal hotspot; verify `.local` resolution on device first).

---

## 4. Agent Execution Roadmap

Agents should execute this in 4 gated phases, confirming each checkpoint before moving on.

### Phase 1 — Environment Probe
1. Confirm tablet model, firmware version, and Wi-Fi SSH reachability (`BatchMode=yes`, passphrase-less key).
2. Confirm Vellum, XOVI, `qt-resource-rebuilder`, and a matching `hashtab` are installed.
3. Confirm computer OS, Python 3 + `Pillow` availability, and static/reserved LAN IPs.
4. **If not Paper Pro Move:** Probe `pidof xochitl` + `/proc/$pid/maps` and verify screen dimensions, stride, and pixel format by dumping one test frame locally.

### Phase 2 — Computer Bridge & Clipboard Verification
1. Create `clipboard_bridge.py` implementing `GET /health`, `POST /clip?x=&y=&w=&h=`, `POST /clip-text`, and `GET /mac-clip`.
2. Start the bridge (and configure auto-start via LaunchAgent / Task Scheduler / systemd user service).
3. Run live local tests from the computer:
   ```bash
   curl -s http://127.0.0.1:19280/health
   curl -s -X POST "http://127.0.0.1:19280/clip?x=100&y=200&w=400&h=400"
   curl -s -X POST http://127.0.0.1:19280/clip-text -H "Content-Type: application/json" -d '{"text":"Hello from Move"}'
   curl -s http://127.0.0.1:19280/mac-clip
   ```
4. **Gate:** Confirm `/clip` puts a crisp PNG in your computer clipboard, `/clip-text` writes UTF-8 text cleanly (and deduplicates rapid duplicate calls), and `/mac-clip` returns `"kind": "text"` for text or pushes `/tmp/mac_clip.png` for images.

### Phase 3 — Tablet QML Patches & Deployment
1. Generate `clip-to-computer.qmd` (Direction A1) and `paste-from-computer.qmd` (Direction B + Direction A2 native `Copy` mirror) with your computer's LAN IP.
2. Upload both to `/home/root/xovi/exthome/qt-resource-rebuilder/`.
3. Restart XOVI / `xochitl` and inspect `journalctl -u xochitl -n 30` to confirm both `SceneSelectionHandler.qml` and `ShareMenu.qml` patch with zero QML errors.

### Phase 4 — End-to-End Device Verification
Test all six cases on the tablet:
1. **Lasso → Computer (normal & zoomed):** Circle colored strokes → tap `screen_share` → confirm toast → `⌘V` into AI chat → verify color, crispness, and no lasso box/menu artifacts.
2. **Tablet Text Copy → Computer:** Select text in a PDF/EPUB or Notebook → tap native **Copy** → press `⌘V` on computer → confirm exact UTF-8 text lands cleanly and bridge logs show `200` (with duplicate instance deduped cleanly, zero `500`s).
3. **Computer Image → Move:** Copy a screenshot or transparent PNG on computer → tap **Share → Paste Mac** → confirm centered white-background image inserts and auto-selects for drag/resize.
4. **Computer Text → Move:** Copy a multi-line paragraph (English or CJK) on computer → tap **Share → Paste Mac** inside a blank Notebook → confirm normal body font size (`Paragraph` style) and clean rendering.
5. **Failure handling:** Stop the bridge → trigger send → confirm timeout/failure toast and untouched computer clipboard (and native `Copy` still works locally without freezing).
6. **Recovery:** Restart the bridge and confirm all four quadrants work immediately.

---

## 5. Sanitized Reference Implementation

> Replace `<HOST_IP>`, `<DEVICE_IP>`, and `<SSH_KEY_PATH>` for your environment. The Python bridge below targets **Paper Pro Move + macOS** and contains **zero printer/CUPS dependencies**.

### A. Computer Bridge (`clipboard_bridge.py`)

```python
#!/usr/bin/env python3
"""
Minimal Bidirectional Clipboard Bridge for reMarkable Paper Pro Move + macOS.
- POST /clip?x=&y=&w=&h=  : Capture tablet framebuffer over SSH, crop, write PNG to macOS clipboard.
- POST /clip-text         : Write mirrored UTF-8 text from tablet native Copy to macOS clipboard.
- GET  /mac-clip          : Read macOS clipboard (image or plain text); push PNG to /tmp/mac_clip.png
                            over SSH or return UTF-8 text JSON.
"""

import json
import os
import subprocess
import tempfile
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from io import BytesIO
from urllib.parse import parse_qs, urlparse
from PIL import Image

HOST = os.environ.get("RM_CLIP_HOST", "0.0.0.0")
PORT = int(os.environ.get("RM_CLIP_PORT", "19280"))
DEVICE_HOSTS = [
    h.strip()
    for h in os.environ.get("RM_SSH_HOSTS", "<DEVICE_IP>,10.11.99.1").split(",")
    if h.strip()
]
SSH_KEY = os.environ.get("RM_SSH_KEY", os.path.expanduser("<SSH_KEY_PATH>"))
COOLDOWN_SECONDS = float(os.environ.get("RM_CLIP_COOLDOWN", "0.8"))
# Max pasted image bounding box in Notebook 226-DPI scene units
# Paper Pro Move physical screen is 954x1696 @ 264 PPI (~817x1452 scene units)
PASTE_MAX_WIDTH = int(os.environ.get("RM_PASTE_MAX_WIDTH", "700"))
PASTE_MAX_HEIGHT = int(os.environ.get("RM_PASTE_MAX_HEIGHT", "1160"))

# Paper Pro Move (chiappa) live framebuffer geometry — probe & adjust for other models
FB_MAPPING_SIZE = 6516736
FB_STRIDE_PX = 960
FB_WIDTH = 954
FB_HEIGHT = 1696

_clip_lock = threading.Lock()
_clip_in_flight = False
_last_clip_ts = 0.0

_clip_text_lock = threading.Lock()
_last_clip_text = ""
_last_clip_text_ts = 0.0

_JXA_SET_PNG_CLIPBOARD = """
ObjC.import("AppKit");
function run(argv) {
  var path = argv[0];
  var data = $.NSData.dataWithContentsOfFile(path);
  if (!data || Number(data.length) === 0) {
    throw new Error("Empty PNG data");
  }
  var pb = $.NSPasteboard.generalPasteboard;
  pb.clearContents;
  var ok = pb.setDataForType(data, $.NSPasteboardTypePNG);
  if (!ok) {
    throw new Error("Failed to write NSPasteboardTypePNG");
  }
  return String(pb.changeCount);
}
"""

_JXA_SET_TEXT_CLIPBOARD = """
ObjC.import("AppKit");
function run(argv) {
  var path = argv[0];
  var str = $.NSString.stringWithContentsOfFileEncodingError(path, $.NSUTF8StringEncoding, null);
  if (str.isNil()) {
    throw new Error("Failed to read UTF-8 text file");
  }
  var pb = $.NSPasteboard.generalPasteboard;
  pb.clearContents;
  var ok = pb.setStringForType(str, $.NSPasteboardTypeString);
  if (!ok) {
    throw new Error("Failed to write NSPasteboardTypeString");
  }
  return String(pb.changeCount);
}
"""

_JXA_READ_CLIPBOARD = """
ObjC.import("AppKit");
function run(argv) {
  var outPath = argv[0];
  var pb = $.NSPasteboard.generalPasteboard;
  var png = pb.dataForType($.NSPasteboardTypePNG);
  if (!png.isNil() && Number(png.length) > 0) {
    png.writeToFileAtomically(outPath, true);
    return JSON.stringify({kind: "image", format: "png"});
  }
  var tiff = pb.dataForType($.NSPasteboardTypeTIFF);
  if (!tiff.isNil() && Number(tiff.length) > 0) {
    tiff.writeToFileAtomically(outPath, true);
    return JSON.stringify({kind: "image", format: "tiff"});
  }
  var str = pb.stringForType($.NSPasteboardTypeString);
  if (!str.isNil()) {
    var text = ObjC.unwrap(str);
    if (text && text.length > 0) {
      return JSON.stringify({kind: "text", text: text});
    }
  }
  return JSON.stringify({kind: "empty"});
}
"""


def _ssh_cmd(host: str, remote_cmd: str, timeout: int = 10, stdin_data: bytes | None = None) -> bytes:
    proc = subprocess.run(
        [
            "ssh",
            "-o", "BatchMode=yes",
            "-o", "IdentitiesOnly=yes",
            "-o", "ConnectTimeout=4",
            "-o", "StrictHostKeyChecking=accept-new",
            "-i", SSH_KEY,
            f"root@{host}",
            remote_cmd,
        ],
        input=stdin_data,
        capture_output=True,
        timeout=timeout,
        check=True,
    )
    return proc.stdout


def _candidate_hosts(preferred_ip: str | None) -> list[str]:
    hosts = []
    if preferred_ip and preferred_ip not in ("127.0.0.1", "::1"):
        hosts.append(preferred_ip)
    for h in DEVICE_HOSTS:
        if h not in hosts:
            hosts.append(h)
    return hosts


def _parse_smaps_candidates(smaps_text: str) -> tuple[str | None, list[tuple[int, int]]]:
    """Return (pid, [(start, end), ...]) of resident, non-guarded anonymous rw-p VMAs."""
    pid = None
    post_dri: list[tuple[int, int]] = []
    pre_dri: list[tuple[int, int]] = []
    saw_dri = False
    min_rss_kb = FB_MAPPING_SIZE // 1024

    cur_range: tuple[int, int] | None = None
    cur_anon_rw = False
    cur_rss_kb = 0
    cur_guarded = False

    def flush():
        if cur_range is None or not cur_anon_rw or cur_guarded:
            return
        s, e = cur_range
        if (e - s) >= FB_MAPPING_SIZE and cur_rss_kb >= min_rss_kb:
            (post_dri if saw_dri else pre_dri).append((s, e))

    for line in smaps_text.splitlines():
        if line.startswith("PID:"):
            pid = line.split(":", 1)[1].strip()
            continue
        if "-" in line[:36] and " " in line and line[0] in "0123456789abcdef":
            flush()
            parts = line.split()
            cur_range = None
            cur_anon_rw = False
            cur_rss_kb = 0
            cur_guarded = False
            if "/dev/dri/card0" in line:
                saw_dri = True
                continue
            if len(parts) == 5 and parts[1] == "rw-p" and parts[4] == "0":
                s, e = [int(x, 16) for x in parts[0].split("-", 1)]
                cur_range = (s, e)
                cur_anon_rw = True
        elif cur_anon_rw:
            if line.startswith("Rss:"):
                parts = line.split()
                if len(parts) >= 2 and parts[1].isdigit():
                    cur_rss_kb = int(parts[1])
            elif line.startswith("VmFlags:"):
                if "gu" in line.split()[1:]:
                    cur_guarded = True
    flush()
    return pid, post_dri + pre_dri


def _probe_fb_chunk_addr(host: str, pid: str, candidates: list[tuple[int, int]]) -> tuple[int, int]:
    """Probe candidate VMAs for glibc mmap'd framebuffer chunk header; return (addr, pixel_offset)."""
    probe_addrs: list[int] = []
    seen: set[int] = set()
    for s, e in candidates:
        for a in (s, e - FB_MAPPING_SIZE):
            if a >= s and a not in seen:
                seen.add(a)
                probe_addrs.append(a)

    if not probe_addrs:
        raise RuntimeError(f"No resident non-guarded candidate VMAs on {host}")

    addr_args = " ".join(str(a // 4096) for a in probe_addrs)
    probe_cmd = (
        f"for sk in {addr_args}; do "
        f"h=$(dd if=/proc/{pid}/mem bs=4096 skip=$sk count=1 2>/dev/null | hexdump -n 16 -v -e '16/1 \"%02x\"'); "
        f"echo $sk:$h; "
        f"done"
    )
    out = _ssh_cmd(host, probe_cmd, timeout=8).decode("utf-8", errors="replace")

    needed = FB_STRIDE_PX * FB_HEIGHT * 4
    fallback_addr: int | None = None
    for line in out.splitlines():
        if ":" not in line:
            continue
        sk_str, hex_hdr = line.split(":", 1)
        if not sk_str.isdigit() or len(hex_hdr) != 32:
            continue
        addr = int(sk_str) * 4096
        hdr = bytes.fromhex(hex_hdr)
        prev_size = int.from_bytes(hdr[0:8], "little")
        chunk_word = int.from_bytes(hdr[8:16], "little")
        is_mmapped = (chunk_word & 0x2) != 0
        chunk_size = chunk_word & ~0x7
        if prev_size == 0 and is_mmapped and needed <= chunk_size <= FB_MAPPING_SIZE:
            return addr, 16
        if fallback_addr is None:
            for s, e in candidates:
                if s == addr and (e - s) == FB_MAPPING_SIZE:
                    fallback_addr = addr
                    break

    if fallback_addr is not None:
        return fallback_addr, 0
    raise RuntimeError(
        f"Could not locate framebuffer header among {len(probe_addrs)} resident VMA probes on {host}"
    )


def capture_screen_rgb(preferred_ip: str | None = None) -> Image.Image:
    errors: list[str] = []
    for host in _candidate_hosts(preferred_ip):
        try:
            smaps_text = _ssh_cmd(
                host,
                "pid=$(pidof xochitl); echo PID:$pid; grep -E '^[0-9a-f]+-[0-9a-f]+ |^Rss:|^VmFlags:' /proc/$pid/smaps",
                timeout=8,
            ).decode("utf-8", errors="replace")

            pid, candidates = _parse_smaps_candidates(smaps_text)
            if not pid:
                raise RuntimeError(f"xochitl PID not found on {host}")

            addr, pixel_offset = _probe_fb_chunk_addr(host, pid, candidates)

            skip_blocks = addr // 4096
            count_blocks = FB_MAPPING_SIZE // 4096
            raw = _ssh_cmd(
                host,
                f"dd if=/proc/{pid}/mem bs=4096 skip={skip_blocks} count={count_blocks} 2>/dev/null",
                timeout=15,
            )
            needed = FB_STRIDE_PX * FB_HEIGHT * 4
            if len(raw) < pixel_offset + needed:
                raise RuntimeError(
                    f"Short framebuffer read from {host}: {len(raw)} < {pixel_offset + needed}"
                )

            img = Image.frombytes(
                "RGBA",
                (FB_STRIDE_PX, FB_HEIGHT),
                raw[pixel_offset : pixel_offset + needed],
                "raw",
                "BGRA",
            ).crop((0, 0, FB_WIDTH, FB_HEIGHT))
            return img.convert("RGB")
        except Exception as exc:
            errors.append(f"{host}: {exc}")

    raise RuntimeError(f"Failed to capture screen: {'; '.join(errors)}")


def crop_to_png(rgb: Image.Image, crop_box: tuple[int, int, int, int] | None) -> tuple[bytes, tuple[int, int]]:
    w, h = rgb.size
    if crop_box is not None:
        rx, ry, rw, rh = crop_box
        x1 = max(0, min(w - 1, rx))
        y1 = max(0, min(h - 1, ry))
        x2 = max(x1 + 1, min(w, rx + rw))
        y2 = max(y1 + 1, min(h, ry + rh))
        target = rgb.crop((x1, y1, x2, y2))
    else:
        target = rgb

    buf = BytesIO()
    target.save(buf, format="PNG", optimize=True)
    png_bytes = buf.getvalue()
    if len(png_bytes) < 24 or not png_bytes.startswith(b"\x89PNG\r\n\x1a\n"):
        raise RuntimeError("Encoded PNG failed validation")
    return png_bytes, target.size


def write_text_to_clipboard(text: str) -> tuple[str, bool]:
    """macOS UTF-8 text clipboard write with mutex + 1.5s dedup guard (handles dual ShareMenu instances)."""
    global _last_clip_text, _last_clip_text_ts
    with _clip_text_lock:
        now = time.monotonic()
        if text == _last_clip_text and (now - _last_clip_text_ts) < 1.5:
            return "deduped", True
        tmp_path = None
        try:
            with tempfile.NamedTemporaryFile(
                mode="w", encoding="utf-8", prefix="rm_clip_text_", suffix=".txt", delete=False
            ) as fp:
                fp.write(text)
                tmp_path = fp.name
            proc = subprocess.run(
                ["/usr/bin/osascript", "-l", "JavaScript", "-e", _JXA_SET_TEXT_CLIPBOARD, tmp_path],
                capture_output=True,
                text=True,
                timeout=8,
                check=True,
            )
            _last_clip_text = text
            _last_clip_text_ts = time.monotonic()
            return proc.stdout.strip(), False
        finally:
            if tmp_path and os.path.exists(tmp_path):
                try:
                    os.unlink(tmp_path)
                except OSError:
                    pass


def write_png_to_clipboard(png_bytes: bytes) -> str:
    """macOS implementation via JXA AppKit NSPasteboard. Swap for Windows/Linux."""
    tmp_path = None
    try:
        with tempfile.NamedTemporaryFile(prefix="rm_clip_", suffix=".png", delete=False) as fp:
            fp.write(png_bytes)
            tmp_path = fp.name
        proc = subprocess.run(
            ["/usr/bin/osascript", "-l", "JavaScript", "-e", _JXA_SET_PNG_CLIPBOARD, tmp_path],
            capture_output=True,
            text=True,
            timeout=8,
            check=True,
        )
        return proc.stdout.strip()
    finally:
        if tmp_path and os.path.exists(tmp_path):
            try:
                os.unlink(tmp_path)
            except OSError:
                pass


def read_clipboard_for_tablet(preferred_ip: str | None = None) -> dict:
    """Read macOS clipboard (image or text) and push PNG to tablet /tmp/mac_clip.png if image."""
    tmp_path = None
    try:
        with tempfile.NamedTemporaryFile(prefix="mac_to_rm_", suffix=".img", delete=False) as fp:
            tmp_path = fp.name
        proc = subprocess.run(
            ["/usr/bin/osascript", "-l", "JavaScript", "-e", _JXA_READ_CLIPBOARD, tmp_path],
            capture_output=True,
            text=True,
            timeout=8,
            check=True,
        )
        info = json.loads(proc.stdout.strip())
        kind = info.get("kind")

        if kind == "image":
            with Image.open(tmp_path) as im:
                if im.mode in ("RGBA", "LA") or (im.mode == "P" and "transparency" in im.info):
                    rgba = im.convert("RGBA")
                    bg = Image.new("RGB", rgba.size, (255, 255, 255))
                    bg.paste(rgba, mask=rgba.split()[3])
                    img = bg
                else:
                    img = im.convert("RGB")
                if img.width > PASTE_MAX_WIDTH or img.height > PASTE_MAX_HEIGHT:
                    img.thumbnail((PASTE_MAX_WIDTH, PASTE_MAX_HEIGHT), Image.Resampling.LANCZOS)
                buf = BytesIO()
                img.save(buf, format="PNG", optimize=True)
                png_bytes = buf.getvalue()
                size = list(img.size)

            last_err = None
            for host in _candidate_hosts(preferred_ip):
                try:
                    _ssh_cmd(host, "cat > /tmp/mac_clip.png", timeout=10, stdin_data=png_bytes)
                    return {
                        "kind": "image",
                        "url": "file:///tmp/mac_clip.png",
                        "size": size,
                        "bytes": len(png_bytes),
                    }
                except Exception as exc:
                    last_err = exc
            raise RuntimeError(f"Failed to push PNG to tablet: {last_err}")

        if kind == "text":
            return {"kind": "text", "text": info["text"], "chars": len(info["text"])}

        return {"kind": "empty"}
    finally:
        if tmp_path and os.path.exists(tmp_path):
            try:
                os.unlink(tmp_path)
            except OSError:
                pass


class ClipboardBridgeHandler(BaseHTTPRequestHandler):
    def _send_json(self, status: int, data: dict):
        body = json.dumps(data, ensure_ascii=False).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def _parse_crop_box(self) -> tuple[int, int, int, int] | None:
        qs = parse_qs(urlparse(self.path).query)
        if not all(k in qs for k in ("x", "y", "w", "h")):
            return None
        try:
            rx = int(round(float(qs["x"][0])))
            ry = int(round(float(qs["y"][0])))
            rw = int(round(float(qs["w"][0])))
            rh = int(round(float(qs["h"][0])))
        except (ValueError, IndexError):
            return None
        return (rx, ry, rw, rh) if rw > 0 and rh > 0 else None

    def do_GET(self):
        if self.path == "/health":
            self._send_json(200, {"ok": True})
            return
        if self.path == "/clip" or self.path.startswith("/clip?"):
            self._handle_clip()
            return
        if self.path == "/mac-clip" or self.path.startswith("/mac-clip?"):
            self._handle_mac_clip()
            return
        self._send_json(404, {"ok": False, "error": "not_found"})

    def do_POST(self):
        if self.path == "/clip-text" or self.path.startswith("/clip-text?"):
            self._handle_clip_text()
            return
        if self.path == "/clip" or self.path.startswith("/clip?"):
            self._handle_clip()
            return
        if self.path == "/mac-clip" or self.path.startswith("/mac-clip?"):
            self._handle_mac_clip()
            return
        self._send_json(404, {"ok": False, "error": "not_found"})

    def _handle_clip_text(self):
        t0 = time.monotonic()
        try:
            length = int(self.headers.get("Content-Length", "0"))
            raw = self.rfile.read(length) if length > 0 else b""
            content_type = (self.headers.get("Content-Type") or "").lower()
            if "application/json" in content_type:
                payload = json.loads(raw.decode("utf-8"))
                text = payload.get("text", "") if isinstance(payload, dict) else ""
            else:
                text = raw.decode("utf-8", errors="replace")
            if not text or not text.strip():
                self._send_json(400, {"ok": False, "error": "empty_text"})
                return
            change_count, deduped = write_text_to_clipboard(text)
            elapsed_ms = int((time.monotonic() - t0) * 1000)
            self._send_json(200, {
                "ok": True,
                "chars": len(text),
                "deduped": deduped,
                "change_count": change_count,
                "elapsed_ms": elapsed_ms,
            })
        except Exception as exc:
            print(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] ERROR (clip-text): {exc}", flush=True)
            self._send_json(500, {"ok": False, "error": str(exc)})

    def _handle_clip(self):
        global _clip_in_flight, _last_clip_ts
        now = time.monotonic()
        with _clip_lock:
            if _clip_in_flight:
                self._send_json(429, {"ok": False, "error": "busy"})
                return
            if now - _last_clip_ts < COOLDOWN_SECONDS:
                self._send_json(429, {"ok": False, "error": "cooldown"})
                return
            _clip_in_flight = True

        t0 = time.monotonic()
        crop_box = self._parse_crop_box()
        client_ip = self.client_address[0] if self.client_address else None
        try:
            rgb = capture_screen_rgb(preferred_ip=client_ip)
            png_bytes, size = crop_to_png(rgb, crop_box)
            change_count = write_png_to_clipboard(png_bytes)
            elapsed_ms = int((time.monotonic() - t0) * 1000)
            with _clip_lock:
                _last_clip_ts = time.monotonic()
            self._send_json(200, {
                "ok": True,
                "mode": "crop" if crop_box else "full",
                "crop": list(crop_box) if crop_box else None,
                "size": list(size),
                "bytes": len(png_bytes),
                "change_count": change_count,
                "elapsed_ms": elapsed_ms,
            })
        except Exception as exc:
            print(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] ERROR (clip): {exc}", flush=True)
            self._send_json(500, {"ok": False, "error": str(exc)})
        finally:
            with _clip_lock:
                _clip_in_flight = False

    def _handle_mac_clip(self):
        t0 = time.monotonic()
        client_ip = self.client_address[0] if self.client_address else None
        try:
            res = read_clipboard_for_tablet(preferred_ip=client_ip)
            elapsed_ms = int((time.monotonic() - t0) * 1000)
            if res["kind"] == "empty":
                self._send_json(404, {"ok": False, "error": "clipboard_empty", "elapsed_ms": elapsed_ms})
                return
            res["ok"] = True
            res["elapsed_ms"] = elapsed_ms
            self._send_json(200, res)
        except Exception as exc:
            print(f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] ERROR (mac-clip): {exc}", flush=True)
            self._send_json(500, {"ok": False, "error": str(exc)})


if __name__ == "__main__":
    server = ThreadingHTTPServer((HOST, PORT), ClipboardBridgeHandler)
    print(f"reMarkable Bidirectional Clipboard Bridge listening on http://{HOST}:{PORT}", flush=True)
    server.serve_forever()
```

### B. Tablet QML Patch — Direction A (`clip-to-computer.qmd`)

```qml
; Lasso-to-Clipboard patch for XOVI qt-resource-rebuilder (verified on Paper Pro Move 3.30.0.117)
; Replace <HOST_IP> with your computer's LAN IP before deploying to:
;   /home/root/xovi/exthome/qt-resource-rebuilder/clip-to-computer.qmd

AFFECT /qml/common/SceneSelectionHandler.qml
    TRAVERSE Item#selectionRoot
        TRAVERSE SelectionContextualMenu#tools
            LOCATE BEFORE ArkControls.ContextualMenu.Button#selectionDelete
            INSERT {
                ArkControls.ContextualMenu.Button {
                    id: selectionSendToComputer
                    objectName: "selection-send-to-computer-button"
                    focusPolicy: Qt.NoFocus
                    type: tools.type
                    iconSource: "qrc:/ark/icons/screen_share"

                    property int cropX: 0
                    property int cropY: 0
                    property int cropW: 0
                    property int cropH: 0
                    property var activeXhr: null

                    Timer {
                        id: selectionClipTimeoutTimer
                        interval: 10000
                        repeat: false
                        onTriggered: {
                            if (selectionSendToComputer.activeXhr) {
                                try { selectionSendToComputer.activeXhr.abort(); } catch (e) {}
                                selectionSendToComputer.activeXhr = null;
                            }
                            clipToast.showMessage(qsTr("Computer unreachable — retry"), 3000);
                        }
                    }

                    Timer {
                        id: selectionClipDelayTimer
                        interval: 220
                        repeat: false
                        onTriggered: {
                            var url = "http://<HOST_IP>:19280/clip"
                                + "?x=" + selectionSendToComputer.cropX
                                + "&y=" + selectionSendToComputer.cropY
                                + "&w=" + selectionSendToComputer.cropW
                                + "&h=" + selectionSendToComputer.cropH;
                            var xhr = new XMLHttpRequest();
                            selectionSendToComputer.activeXhr = xhr;
                            xhr.onreadystatechange = function() {
                                if (xhr.readyState !== XMLHttpRequest.DONE) return;
                                if (selectionSendToComputer.activeXhr === xhr) {
                                    selectionSendToComputer.activeXhr = null;
                                    selectionClipTimeoutTimer.stop();
                                }
                                if (xhr.status === 200) {
                                    var ok = false;
                                    try {
                                        var resp = JSON.parse(xhr.responseText);
                                        ok = !!(resp && resp.ok);
                                    } catch (e) {}
                                    if (ok) {
                                        clipToast.showMessage(qsTr("Copied to clipboard"), 2000);
                                        return;
                                    }
                                }
                                if (xhr.status === 429) {
                                    clipToast.showMessage(qsTr("Busy — retry"), 2200);
                                } else {
                                    clipToast.showMessage(qsTr("Send failed — retry"), 3000);
                                }
                            };
                            xhr.open("POST", url);
                            selectionClipTimeoutTimer.restart();
                            xhr.send();
                        }
                    }

                    onClicked: {
                        var p1 = selectionRoot.mapToItem(null, selection.x, selection.y);
                        var p2 = selectionRoot.mapToItem(null, selection.x + selection.width, selection.y + selection.height);
                        selectionSendToComputer.cropX = Math.round(Math.min(p1.x, p2.x));
                        selectionSendToComputer.cropY = Math.round(Math.min(p1.y, p2.y));
                        selectionSendToComputer.cropW = Math.round(Math.abs(p2.x - p1.x));
                        selectionSendToComputer.cropH = Math.round(Math.abs(p2.y - p1.y));
                        clipToast.visible = false;
                        clipToastHideTimer.stop();
                        selectionRoot.controlsAreVisible = false;
                        selectionRoot.tinted = false;
                        if (selectionSendToComputer.cropW > 4 && selectionSendToComputer.cropH > 4) {
                            selectionClipDelayTimer.restart();
                        }
                    }
                }
            }
        END TRAVERSE
        LOCATE AFTER SelectionContextualMenu#tools
        INSERT {
            Rectangle {
                id: clipToast
                objectName: "clip-to-computer-toast"
                visible: false
                z: 9999
                anchors.horizontalCenter: parent.horizontalCenter
                anchors.top: parent.top
                anchors.topMargin: 96
                width: clipToastLabel.implicitWidth + 44
                height: clipToastLabel.implicitHeight + 24
                radius: 8
                color: "#111111"
                border.color: "#111111"
                border.width: 2

                function showMessage(msg, durationMs) {
                    clipToastLabel.text = msg;
                    clipToast.visible = true;
                    clipToastHideTimer.interval = durationMs || 2000;
                    clipToastHideTimer.restart();
                }

                Text {
                    id: clipToastLabel
                    anchors.centerIn: parent
                    color: "#ffffff"
                    font.pixelSize: 26
                    text: ""
                }

                Timer {
                    id: clipToastHideTimer
                    interval: 2000
                    repeat: false
                    onTriggered: {
                        clipToast.visible = false;
                    }
                }
            }
        }
    END TRAVERSE
END AFFECT
```

### C. Tablet QML Patch — Direction B + Direction A2 (`paste-from-computer.qmd`)

```qml
; Computer -> Tablet Image/Text Paste + Tablet Native Copy -> Computer Text Mirror
; Verified on Paper Pro Move 3.30.0.117
; Replace <HOST_IP> with your computer's LAN IP before deploying to:
;   /home/root/xovi/exthome/qt-resource-rebuilder/paste-from-computer.qmd

AFFECT /qt/qml/xofm/libs/toolbar/qml/ShareMenu.qml
    IMPORT com.remarkable 1.0
    TRAVERSE ToolbarTool#root > ColumnLayout
    ASSERT SendByEmailButton
        LOCATE AFTER SendByEmailButton
        INSERT {
            ToolbarTool {
                id: pasteFromMacShareItem
                objectName: "pasteFromMacShareItem"
                Layout.fillWidth: true
                label: qsTr("Paste Mac")
                iconSource: "qrc:/ark/icons/screen_share"
                property bool busy: false
                property var pendingCtrl: null
                property point pendingImagePos: Qt.point(0, 750)
                property string pendingText: ""
                property string lastMirroredText: ""
                property double lastMirroredTs: 0
                property var clipTarget: null

                function mirrorTextToMac(hosts, idx, txt) {
                    if (idx >= hosts.length) return;
                    var host = hosts[idx];
                    var xhr = new XMLHttpRequest();
                    xhr.open("POST", "http://" + host + ":19280/clip-text");
                    xhr.setRequestHeader("Content-Type", "application/json; charset=utf-8");
                    xhr.onreadystatechange = function() {
                        if (xhr.readyState !== XMLHttpRequest.DONE) return;
                        if (xhr.status === 0) {
                            pasteFromMacShareItem.mirrorTextToMac(hosts, idx + 1, txt);
                            return;
                        }
                    };
                    xhr.send(JSON.stringify({ text: txt }));
                }

                Component.onCompleted: {
                    pasteFromMacShareItem.clipTarget = (typeof Clipboard !== "undefined") ? Clipboard : null;
                }

                Connections {
                    target: pasteFromMacShareItem.clipTarget
                    function onTextChanged() {
                        try {
                            var c = pasteFromMacShareItem.clipTarget;
                            if (!c) return;
                            var raw = (typeof c.textString === "function") ? c.textString() : c.textString;
                            var txt = raw ? String(raw) : "";
                            if (!txt || txt.trim().length === 0) return;
                            var now = Date.now();
                            if (txt === pasteFromMacShareItem.lastMirroredText && (now - pasteFromMacShareItem.lastMirroredTs) < 1500) {
                                return;
                            }
                            pasteFromMacShareItem.lastMirroredText = txt;
                            pasteFromMacShareItem.lastMirroredTs = now;
                            pasteFromMacShareItem.mirrorTextToMac(["<HOST_IP>", "10.11.99.2"], 0, txt);
                        } catch (e) {}
                    }
                }

                Timer {
                    id: selectImageAfterInsertTimer
                    interval: 250
                    repeat: false
                    onTriggered: {
                        var ctrl = pasteFromMacShareItem.pendingCtrl;
                        if (!ctrl) return;
                        try {
                            ctrl.selectImageAtPoint(pasteFromMacShareItem.pendingImagePos, 0);
                        } catch (e) {}
                    }
                }

                Timer {
                    id: pasteTextAfterFocusTimer
                    interval: 200
                    repeat: false
                    onTriggered: {
                        var ctrl = pasteFromMacShareItem.pendingCtrl;
                        if (!ctrl) return;
                        try {
                            // 2 = scene::ParagraphStyle::Type::Paragraph (body text) on 3.30.0.117
                            if (typeof ctrl.cycleParagraphStyle === "function") {
                                ctrl.cycleParagraphStyle(2);
                            }
                        } catch (e) {}
                        pasteTextFinalTimer.restart();
                    }
                }

                Timer {
                    id: pasteTextFinalTimer
                    interval: 120
                    repeat: false
                    onTriggered: {
                        var ctrl = pasteFromMacShareItem.pendingCtrl;
                        var txt = pasteFromMacShareItem.pendingText;
                        if (!ctrl) return;
                        try {
                            ctrl.replaceText(txt, 0, 0, 0);
                        } catch (e) {}
                    }
                }

                function getWindowRoot() {
                    var r = root;
                    while (r && r.parent) r = r.parent;
                    return r;
                }

                function findController(item, depth) {
                    if (!item || depth > 28) return null;
                    try {
                        if (item.controller && typeof item.controller.insertImageFileAsSceneItem === "function") {
                            return item.controller;
                        }
                    } catch (e) {}
                    var kids = item.children;
                    if (kids) {
                        for (var i = 0; i < kids.length; i++) {
                            var found = findController(kids[i], depth + 1);
                            if (found) return found;
                        }
                    }
                    return null;
                }

                function requestMacClip(hosts, idx) {
                    if (idx >= hosts.length) {
                        pasteFromMacShareItem.busy = false;
                        return;
                    }
                    var host = hosts[idx];
                    var xhr = new XMLHttpRequest();
                    xhr.open("GET", "http://" + host + ":19280/mac-clip");
                    xhr.onreadystatechange = function() {
                        if (xhr.readyState !== XMLHttpRequest.DONE) return;
                        if (xhr.status === 0) {
                            pasteFromMacShareItem.requestMacClip(hosts, idx + 1);
                            return;
                        }
                        pasteFromMacShareItem.busy = false;
                        if (xhr.status !== 200) return;

                        var resp = null;
                        try { resp = JSON.parse(xhr.responseText); } catch (e) { return; }
                        var ctrl = pasteFromMacShareItem.findController(pasteFromMacShareItem.getWindowRoot(), 0);
                        if (!ctrl) return;
                        pasteFromMacShareItem.pendingCtrl = ctrl;

                        if (resp.kind === "image") {
                            try {
                                ctrl.insertImageFileAsSceneItem(resp.url, pasteFromMacShareItem.pendingImagePos);
                                selectImageAfterInsertTimer.restart();
                            } catch (e) {}
                        } else if (resp.kind === "text") {
                            pasteFromMacShareItem.pendingText = resp.text;
                            try {
                                if (!ctrl.hasRootDocument && typeof ctrl.createRootDocument === "function") {
                                    ctrl.createRootDocument();
                                }
                                if (typeof ctrl.focusRootDocument === "function") {
                                    ctrl.focusRootDocument(Qt.point(0, 300));
                                }
                            } catch (e) {}
                            pasteTextAfterFocusTimer.restart();
                        }
                    };
                    xhr.send();
                }

                onClicked: {
                    if (busy) return;
                    busy = true;
                    root.foldout.visible = false;
                    root.selected = false;
                    // Put your primary active computer IP first to avoid TCP fallback delay
                    requestMacClip(["<HOST_IP>", "10.11.99.2"], 0);
                }
            }
        }
    END TRAVERSE
END AFFECT
```

---

## 6. Caveats & Security Notes

- **LAN trust model:** The HTTP bridge has no authentication and relies on your local network boundary. Keep it on a trusted home/office LAN and never expose port `19280` to the public internet.
- **Firmware updates:** Re-enabling automatic firmware updates on reMarkable will eventually break XOVI until `hashtab` is rebuilt for the new `xochitl` binary.
- **Warranty / Developer Mode:** Enabling Developer Mode wipes the tablet on first activation and is your responsibility; back up important notebooks first.
