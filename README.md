# 2×2 Quadrant Chart

A browser-based tool for building and sharing a labeled 2×2 matrix — useful for visualizing trade-offs, comparing options, or framing a discussion. Fill it in, export a PNG, paste into Slack.

## How to run

Open `index.html` directly in your browser. No server, no install.

## How to use

**Edit labels**
- Click any column header (e.g. "Pairing", "Agentic") to rename it
- Click any row header (e.g. "Prod", "YOLO") to rename it
- Click the small "2×2" in the top-left corner to give the chart a title

**Edit quadrant content**
- Click the text area below each image placeholder to type notes
- Text supports line breaks (Shift+Enter)

**Add images**
- Click the dashed image box in any quadrant
- A file picker opens — choose any image from your computer
- The image is embedded directly (no upload, works offline)

**Export**
- Click **Export PNG** to download a clean `quadrant-chart.png`
- Paste directly into Slack, Notion, Google Docs, etc.

## What it illustrates

Using browser-native APIs (`contenteditable`, `FileReader`, `html2canvas`) to build a lightweight, zero-dependency diagramming tool. Everything lives in one HTML file.
