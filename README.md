# PrintGuard

A secure PDF viewer with direct printing via QZ Tray. Renders PDFs in a dashboard UI, prevents browser print dialogs, and sends jobs straight to the printer.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| [QZ Tray](https://qz.io/download/) | Desktop app that bridges browser → printer |
| A web server | Required — PDF.js won't load files over `file://` |
| `sample.pdf` | Place in the same directory as `index.html` |

---

## Setup

### 1. Install & Run QZ Tray

1. Download from [qz.io/download](https://qz.io/download/)
2. Install and launch the application
3. QZ Tray runs in the system tray/menu bar in the background

### 2. Serve the Files

Use any local HTTP server. With Node.js (already required for this project):

```bash
cd /path/to/printguard
npx serve .
```

Or install `serve` globally once:

```bash
npm install -g serve
serve .
```

Then open: [http://localhost:3000](http://localhost:3000)

### 3. Add Your PDF

Place your PDF file in the project directory and name it `sample.pdf`. The viewer will automatically load it.

---

## Using the App

### Viewing
- The viewer shows the **first 2 pages** as a preview
- Use the **zoom in / zoom out** buttons in the top bar to adjust the view
- Pages are shown with a subtle "CONFIDENTIAL" watermark (view only — not printed)

### Printing
1. Click the **Print** button in the top-right corner (or press `Ctrl+P` / `Cmd+P`)
2. If QZ Tray is not running → an install guide modal will appear
3. If no printers are found → a troubleshooting modal will appear
4. Otherwise → the print dialog opens:
   - Select a **printer** from the dropdown
   - Set the number of **copies**
   - Click **Print**
5. All pages are rendered and sent directly to the printer — no browser dialog

---

## Verifying a Successful Print

### In the app
The print modal shows status messages:
- `Rendering pages...` — converting PDF pages to images
- `Sending to printer...` — transmitting to QZ Tray
- `Sent to printer successfully!` — job was accepted ✓
- `Print failed: <reason>` — error details shown in red

### Via terminal (CUPS)

Check recently completed jobs:
```bash
lpstat -W completed -o <PrinterName>
```

Watch for jobs in real time while printing:
```bash
lpstat -o <PrinterName>
```

View full job history in CUPS web UI:
```
http://localhost:631/jobs?which_jobs=completed
```

---

## Virtual Printer (Testing Without a Physical Printer)

A virtual printer can be used to test the full print flow without paper.

### Create (macOS)

```bash
lpadmin -p "VirtualTestPrinter" -E -v "file:///dev/null" -m "drv:///sample.drv/generic.ppd"
```

Jobs sent to this printer are silently discarded — perfect for testing.

### Verify it exists

```bash
lpstat -p VirtualTestPrinter
# Expected: printer VirtualTestPrinter is idle. enabled since ...
```

### Remove when done

```bash
lpadmin -x "VirtualTestPrinter"
```

---

## Error Reference

| Error | Cause | Fix |
|---|---|---|
| "QZ Tray Not Installed" | QZ Tray is not running or not installed | Install from [qz.io/download](https://qz.io/download/) and launch it |
| "No Printer Found" | QZ Tray is connected but no printers are registered | Check system printer settings or create a virtual printer |
| "Failed to load document" | `sample.pdf` not found | Make sure the file exists in the same directory and you're serving over HTTP |
| Print fails with a QZ error | Misconfigured printer or QZ Tray version mismatch | Restart QZ Tray and try again |

---

## Project Structure

```
printguard/
├── index.html    # Single-file app (viewer + print UI)
├── sample.pdf    # Your PDF document (add this yourself)
└── README.md     # This file
```
