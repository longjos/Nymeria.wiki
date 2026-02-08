<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nymeria APRS Symbol Set — Preview</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600&family=Source+Sans+3:wght@300;400;600;700&display=swap');
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: 'Source Sans 3', sans-serif;
    background: #0e1117;
    color: #c9d1d9;
    padding: 40px;
  }
  h1 { font-size: 2rem; font-weight: 700; color: #e6edf3; margin-bottom: 8px; }
  .subtitle { font-size: 1rem; color: #7d8590; margin-bottom: 40px; font-weight: 300; }
  h2 {
    font-size: 1.1rem; font-weight: 600; color: #e6edf3;
    margin: 40px 0 16px; padding-bottom: 8px; border-bottom: 1px solid #21262d;
  }
  .desc { color: #7d8590; font-size: 0.85rem; margin-bottom: 20px; }
  .symbol-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 4px;
  }
  .symbol-card {
    background: #161b22; border: 1px solid #21262d; border-radius: 8px;
    padding: 16px; display: flex; flex-direction: column; align-items: center;
    gap: 8px; transition: border-color 0.2s;
  }
  .symbol-card:hover { border-color: #388bfd; }
  .symbol-sizes {
    display: flex; align-items: flex-end; gap: 12px; padding: 8px 0;
  }
  .symbol-sizes .size {
    display: flex; flex-direction: column; align-items: center; gap: 4px;
  }
  .symbol-sizes .size span {
    font-family: 'JetBrains Mono', monospace; font-size: 0.6rem; color: #484f58;
  }
  .symbol-name { font-size: 0.8rem; font-weight: 600; color: #e6edf3; text-align: center; }
  .symbol-code {
    font-family: 'JetBrains Mono', monospace; font-size: 0.7rem; color: #7d8590;
    background: #0d1117; padding: 2px 6px; border-radius: 4px;
  }
  .map-sim {
    margin-top: 48px; padding: 32px; background: #1a2332;
    border-radius: 12px; border: 1px solid #21262d;
  }
  .map-sim h2 { margin-top: 0; border: none; padding: 0; margin-bottom: 16px; }
  .map-surface {
    position: relative; width: 100%; height: 500px;
    background: radial-gradient(circle at 30% 40%, #1e3a28 0%, transparent 50%),
      radial-gradient(circle at 70% 60%, #1a2e3e 0%, transparent 50%), #141e2a;
    border-radius: 8px; overflow: hidden; border: 1px solid #21262d;
  }
  .map-surface::before {
    content: ''; position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(56, 139, 253, 0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(56, 139, 253, 0.06) 1px, transparent 1px);
    background-size: 50px 50px;
  }
  .map-surface::after {
    content: ''; position: absolute; inset: 0;
    background:
      linear-gradient(0deg, transparent 48%, rgba(100,110,120,0.15) 48%, rgba(100,110,120,0.15) 52%, transparent 52%),
      linear-gradient(90deg, transparent 28%, rgba(100,110,120,0.1) 28%, rgba(100,110,120,0.1) 32%, transparent 32%),
      linear-gradient(90deg, transparent 68%, rgba(100,110,120,0.1) 68%, rgba(100,110,120,0.1) 72%, transparent 72%);
  }
  .map-marker {
    position: absolute; display: flex; flex-direction: column; align-items: center;
    gap: 2px; transform: translate(-50%, -50%); z-index: 1;
  }
  .map-marker .callsign {
    font-family: 'JetBrains Mono', monospace; font-size: 9px; color: #e6edf3;
    background: rgba(13, 17, 23, 0.85); padding: 1px 4px; border-radius: 3px;
    white-space: nowrap; text-shadow: 0 1px 2px rgba(0,0,0,0.5);
  }
  .map-marker img { filter: drop-shadow(0 1px 3px rgba(0,0,0,0.5)); }
  .bg-comparison {
    display: grid; grid-template-columns: 1fr 1fr; gap: 2px;
    margin-top: 40px; border-radius: 12px; overflow: hidden; border: 1px solid #21262d;
  }
  .bg-panel {
    padding: 32px; display: flex; flex-wrap: wrap; gap: 16px;
    justify-content: center; align-items: center;
  }
  .bg-dark { background: #0e1117; }
  .bg-light { background: #f0f3f6; }
  .bg-panel .panel-label {
    width: 100%; text-align: center; font-size: 0.75rem; font-weight: 600;
    text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 8px;
  }
  .bg-dark .panel-label { color: #484f58; }
  .bg-light .panel-label { color: #8b949e; }
  .bg-panel img { filter: drop-shadow(0 1px 2px rgba(0,0,0,0.3)); }
  .overlay-section { margin-top: 48px; }
  .overlay-grid { display: flex; gap: 16px; flex-wrap: wrap; }
  .overlay-example { position: relative; width: 48px; height: 48px; }
  .overlay-example img { width: 48px; height: 48px; }
  .overlay-char {
    position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    font-family: 'JetBrains Mono', monospace; font-weight: 700; font-size: 18px;
    color: #000; text-shadow: 0 0 3px rgba(255,255,255,0.8); pointer-events: none;
  }
</style>
</head>
<body>

<h1>&#x1F43A; Nymeria APRS Symbol Set</h1>
<p class="subtitle">AI-generated SVG icons for the APRS protocol &mdash; proof of concept</p>

<h2>Symbol Catalog &mdash; Multi-Size Preview</h2>
<p class="desc">Each symbol shown at 24px (typical map pin), 32px, 48px (default), and 64px.</p>
<div class="symbol-grid" id="symbolGrid"></div>

<div class="map-sim">
  <h2>&#x1F4CD; Simulated Map View</h2>
  <p class="desc">Symbols at 28px on a dark map background &mdash; how they'd actually appear in Nymeria's UI.</p>
  <div class="map-surface" id="mapSurface"></div>
</div>

<div class="bg-comparison">
  <div class="bg-panel bg-dark" id="darkPanel"><div class="panel-label">Dark Map Theme</div></div>
  <div class="bg-panel bg-light" id="lightPanel"><div class="panel-label">Light Map Theme</div></div>
</div>

<div class="overlay-section">
  <h2>Overlay Character Test</h2>
  <p class="desc">APRS alternate-table symbols support overlay characters (0-9, A-Z) rendered on top. The icon design needs enough open space and contrast for overlays to be readable.</p>
  <div class="overlay-grid" id="overlayGrid"></div>
</div>

<script>
const SVG = {
  "aircraft-large.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIExhcmdlIEFpcmNyYWZ0ICBTeW1ib2w6IC9eIC0tPgogIDxwYXRoIGQ9Ik0yNCA0bC0zIDE2LTE1IDYgMiAzIDEzLTN2MTBsLTUgNHYzbDUtMiAzIDMgMy0zIDUgMnYtM2wtNS00VjI2bDEzIDMgMi0zLTE1LTYtMy0xNnoiIGZpbGw9IiM2QTlGRDYiIHN0cm9rZT0iIzNBNkE5RiIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KPC9zdmc+Cg==",
  "aircraft-small.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFNtYWxsIEFpcmNyYWZ0ICBTeW1ib2w6IC8nIC0tPgogIDxwYXRoIGQ9Ik0yNCA2bC0yIDE0LTE0IDQgMSAyIDEzLTJ2MTJsLTQgM3YybDQtMS41IDIgMi41IDItMi41IDQgMS41di0ybC00LTNWMjRsMTMgMiAxLTItMTQtNC0yLTE0eiIgZmlsbD0iI0U4QTY0QSIgc3Ryb2tlPSIjQTA2ODIwIiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgo8L3N2Zz4K",
  "ambulance.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEFtYnVsYW5jZSAgU3ltYm9sOiAvYSAtLT4KICA8cmVjdCB4PSI0IiB5PSIxNCIgd2lkdGg9IjMwIiBoZWlnaHQ9IjE4IiByeD0iMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjEuNSIvPgogIDxwYXRoIGQ9Ik0zNCAyMGg2bDQgNnY2SDM0VjIweiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgogIDxyZWN0IHg9IjM2IiB5PSIyMiIgd2lkdGg9IjUiIGhlaWdodD0iNCIgcng9IjEiIGZpbGw9IiNDNUUzRjYiIHN0cm9rZT0iI0Q5NEE0QSIgc3Ryb2tlLXdpZHRoPSIwLjc1Ii8+CiAgPCEtLSBSZWQgY3Jvc3MgLS0+CiAgPHJlY3QgeD0iMTUiIHk9IjE4IiB3aWR0aD0iNCIgaGVpZ2h0PSIxMCIgcng9IjAuNSIgZmlsbD0iI0Q5NEE0QSIvPgogIDxyZWN0IHg9IjEyIiB5PSIyMSIgd2lkdGg9IjEwIiBoZWlnaHQ9IjQiIHJ4PSIwLjUiIGZpbGw9IiNEOTRBNEEiLz4KICA8cmVjdCB4PSI0IiB5PSIzMiIgd2lkdGg9IjQwIiBoZWlnaHQ9IjMiIHJ4PSIxLjUiIGZpbGw9IiNEOTRBNEEiLz4KICA8Y2lyY2xlIGN4PSIxNCIgY3k9IjM3IiByPSI0IiBmaWxsPSIjMzMzIiBzdHJva2U9IiM1NTUiIHN0cm9rZS13aWR0aD0iMSIvPgogIDxjaXJjbGUgY3g9IjE0IiBjeT0iMzciIHI9IjEuNSIgZmlsbD0iIzg4OCIvPgogIDxjaXJjbGUgY3g9IjM4IiBjeT0iMzciIHI9IjQiIGZpbGw9IiMzMzMiIHN0cm9rZT0iIzU1NSIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPGNpcmNsZSBjeD0iMzgiIGN5PSIzNyIgcj0iMS41IiBmaWxsPSIjODg4Ii8+Cjwvc3ZnPgo=",
  "bicycle.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEJpY3ljbGUgIFN5bWJvbDogL2IgLS0+CiAgPGNpcmNsZSBjeD0iMTMiIGN5PSIzMiIgcj0iOCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMkU3RDMyIiBzdHJva2Utd2lkdGg9IjIiLz4KICA8Y2lyY2xlIGN4PSIzNSIgY3k9IjMyIiByPSI4IiBmaWxsPSJub25lIiBzdHJva2U9IiMyRTdEMzIiIHN0cm9rZS13aWR0aD0iMiIvPgogIDxwYXRoIGQ9Ik0xMyAzMmw4LTE2aDhsNiAxNiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMkU3RDMyIiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPHBhdGggZD0iTTIxIDE2bDE0IDE2IiBmaWxsPSJub25lIiBzdHJva2U9IiMyRTdEMzIiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPHBhdGggZD0iTTE4IDEyaDgiIHN0cm9rZT0iIzJFN0QzMiIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8Y2lyY2xlIGN4PSIxMyIgY3k9IjMyIiByPSIyIiBmaWxsPSIjMkU3RDMyIi8+CiAgPGNpcmNsZSBjeD0iMzUiIGN5PSIzMiIgcj0iMiIgZmlsbD0iIzJFN0QzMiIvPgo8L3N2Zz4K",
  "car.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIENhciAgU3ltYm9sOiAvPiAtLT4KICA8cGF0aCBkPSJNMTAgMjhoMjh2LTZsLTQtOEgxNGwtNCA4djZ6IiBmaWxsPSIjRDk0QTRBIiBzdHJva2U9IiM4QjJFMkUiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPHBhdGggZD0iTTE0IDE0bC00IDhoMjhsLTQtOEgxNHoiIGZpbGw9IiNFODcwNzAiIHN0cm9rZT0iIzhCMkUyRSIgc3Ryb2tlLXdpZHRoPSIxIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPHJlY3QgeD0iMTUiIHk9IjE2IiB3aWR0aD0iNyIgaGVpZ2h0PSI1IiByeD0iMSIgZmlsbD0iI0M1RTNGNiIgc3Ryb2tlPSIjOEIyRTJFIiBzdHJva2Utd2lkdGg9IjAuNzUiLz4KICA8cmVjdCB4PSIyNiIgeT0iMTYiIHdpZHRoPSI3IiBoZWlnaHQ9IjUiIHJ4PSIxIiBmaWxsPSIjQzVFM0Y2IiBzdHJva2U9IiM4QjJFMkUiIHN0cm9rZS13aWR0aD0iMC43NSIvPgogIDxyZWN0IHg9IjYiIHk9IjI4IiB3aWR0aD0iMzYiIGhlaWdodD0iNCIgcng9IjIiIGZpbGw9IiM4QjJFMkUiLz4KICA8Y2lyY2xlIGN4PSIxNCIgY3k9IjM0IiByPSI0IiBmaWxsPSIjMzMzIiBzdHJva2U9IiM1NTUiIHN0cm9rZS13aWR0aD0iMSIvPgogIDxjaXJjbGUgY3g9IjE0IiBjeT0iMzQiIHI9IjEuNSIgZmlsbD0iIzg4OCIvPgogIDxjaXJjbGUgY3g9IjM0IiBjeT0iMzQiIHI9IjQiIGZpbGw9IiMzMzMiIHN0cm9rZT0iIzU1NSIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPGNpcmNsZSBjeD0iMzQiIGN5PSIzNCIgcj0iMS41IiBmaWxsPSIjODg4Ii8+Cjwvc3ZnPgo=",
  "digipeater.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIERpZ2lwZWF0ZXIgKHN0YXIpICBTeW1ib2w6IC8jIC0tPgogIDxwb2x5Z29uIHBvaW50cz0iMjQsNCAyOC41LDE3LjUgNDMsMTcuNSAzMSwyNi41IDM1LDQwIDI0LDMxIDEzLDQwIDE3LDI2LjUgNSwxNy41IDE5LjUsMTcuNSIgZmlsbD0iIzRBQzk2RSIgc3Ryb2tlPSIjMkE3QTQyIiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgogIDxjaXJjbGUgY3g9IjI0IiBjeT0iMjIiIHI9IjQiIGZpbGw9IiMyQTdBNDIiIG9wYWNpdHk9IjAuMyIvPgo8L3N2Zz4K",
  "eoc.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEVtZXJnZW5jeSBPcGVyYXRpb25zIENlbnRlciAgU3ltYm9sOiAvbyAtLT4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjI0IiByPSIxOCIgZmlsbD0iI0Q5NEE0QSIgc3Ryb2tlPSIjOEIyRTJFIiBzdHJva2Utd2lkdGg9IjIiLz4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjI0IiByPSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjOEIyRTJFIiBzdHJva2Utd2lkdGg9IjEiLz4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjI0IiByPSI2IiBmaWxsPSIjRDk0QTRBIi8+CiAgPCEtLSBFTSBsaW5lcyByYWRpYXRpbmcgb3V0IC0tPgogIDxsaW5lIHgxPSIyNCIgeTE9IjIiIHgyPSIyNCIgeTI9IjgiIHN0cm9rZT0iIzhCMkUyRSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8bGluZSB4MT0iMjQiIHkxPSI0MCIgeDI9IjI0IiB5Mj0iNDYiIHN0cm9rZT0iIzhCMkUyRSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8bGluZSB4MT0iMiIgeTE9IjI0IiB4Mj0iOCIgeTI9IjI0IiBzdHJva2U9IiM4QjJFMkUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPGxpbmUgeDE9IjQwIiB5MT0iMjQiIHgyPSI0NiIgeTI9IjI0IiBzdHJva2U9IiM4QjJFMkUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+Cjwvc3ZnPgo=",
  "firetruck.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEZpcmUgVHJ1Y2sgIFN5bWJvbDogL2YgLS0+CiAgPHJlY3QgeD0iNCIgeT0iMTYiIHdpZHRoPSIyNiIgaGVpZ2h0PSIxNCIgcng9IjIiIGZpbGw9IiNEOTRBNEEiIHN0cm9rZT0iIzhCMkUyRSIgc3Ryb2tlLXdpZHRoPSIxLjUiLz4KICA8cGF0aCBkPSJNMzAgMjBoOGw2IDZ2NEgzMFYyMHoiIGZpbGw9IiNEOTRBNEEiIHN0cm9rZT0iIzhCMkUyRSIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KICA8cmVjdCB4PSIzMiIgeT0iMjEiIHdpZHRoPSI1IiBoZWlnaHQ9IjQiIHJ4PSIxIiBmaWxsPSIjQzVFM0Y2IiBzdHJva2U9IiM4QjJFMkUiIHN0cm9rZS13aWR0aD0iMC43NSIvPgogIDwhLS0gTGFkZGVyIC0tPgogIDxyZWN0IHg9IjYiIHk9IjEyIiB3aWR0aD0iMjIiIGhlaWdodD0iNCIgcng9IjEiIGZpbGw9IiNFOEM4NEEiIHN0cm9rZT0iI0EwODYyMCIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPGxpbmUgeDE9IjEwIiB5MT0iMTIiIHgyPSIxMCIgeTI9IjE2IiBzdHJva2U9IiNBMDg2MjAiIHN0cm9rZS13aWR0aD0iMSIvPgogIDxsaW5lIHgxPSIxNiIgeTE9IjEyIiB4Mj0iMTYiIHkyPSIxNiIgc3Ryb2tlPSIjQTA4NjIwIiBzdHJva2Utd2lkdGg9IjEiLz4KICA8bGluZSB4MT0iMjIiIHkxPSIxMiIgeDI9IjIyIiB5Mj0iMTYiIHN0cm9rZT0iI0EwODYyMCIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPHJlY3QgeD0iNCIgeT0iMzAiIHdpZHRoPSI0MCIgaGVpZ2h0PSIzIiByeD0iMS41IiBmaWxsPSIjOEIyRTJFIi8+CiAgPGNpcmNsZSBjeD0iMTQiIGN5PSIzNiIgcj0iNCIgZmlsbD0iIzMzMyIgc3Ryb2tlPSIjNTU1IiBzdHJva2Utd2lkdGg9IjEiLz4KICA8Y2lyY2xlIGN4PSIxNCIgY3k9IjM2IiByPSIxLjUiIGZpbGw9IiM4ODgiLz4KICA8Y2lyY2xlIGN4PSIzOCIgY3k9IjM2IiByPSI0IiBmaWxsPSIjMzMzIiBzdHJva2U9IiM1NTUiIHN0cm9rZS13aWR0aD0iMSIvPgogIDxjaXJjbGUgY3g9IjM4IiBjeT0iMzYiIHI9IjEuNSIgZmlsbD0iIzg4OCIvPgo8L3N2Zz4K",
  "gateway.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEdhdGV3YXkgLyBpR2F0ZSAoZGlhbW9uZCkgIFN5bWJvbDogLyYgLS0+CiAgPHBvbHlnb24gcG9pbnRzPSIyNCw0IDQ0LDI0IDI0LDQ0IDQsMjQiIGZpbGw9IiM5QjU5QjYiIHN0cm9rZT0iIzZDMzQ4MyIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjIwIiByPSIzIiBmaWxsPSIjRThFMEYwIiBzdHJva2U9IiM2QzM0ODMiIHN0cm9rZS13aWR0aD0iMSIvPgogIDxwYXRoIGQ9Ik0yNCAyM3Y4IiBzdHJva2U9IiNFOEUwRjAiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPHBhdGggZD0iTTIwIDM0aDgiIHN0cm9rZT0iI0U4RTBGMCIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KPC9zdmc+Cg==",
  "helicopter.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEhlbGljb3B0ZXIgKEFwYWNoZSBzdHlsZSwgc3RyZWFtbGluZWQpICBTeW1ib2w6IC9YICBGYWNpbmcgcmlnaHQgLS0+CiAgPCEtLSBNYWluIHJvdG9yIC0tPgogIDxsaW5lIHgxPSI4IiB5MT0iNyIgeDI9IjQ0IiB5Mj0iNyIgc3Ryb2tlPSIjNUE2RTVBIiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPGVsbGlwc2UgY3g9IjI2IiBjeT0iNyIgcng9IjEuNSIgcnk9IjEiIGZpbGw9IiM1QTZFNUEiLz4KICA8IS0tIFJvdG9yIG1hc3QgLS0+CiAgPGxpbmUgeDE9IjI2IiB5MT0iOCIgeDI9IjI2IiB5Mj0iMTMiIHN0cm9rZT0iIzRBNUE0QSIgc3Ryb2tlLXdpZHRoPSIxLjUiLz4KICA8IS0tIEV4aGF1c3QgLS0+CiAgPHJlY3QgeD0iMjAiIHk9IjEyIiB3aWR0aD0iMyIgaGVpZ2h0PSIxLjUiIHJ4PSIwLjUiIGZpbGw9IiM0NDQiLz4KICA8IS0tIEZ1c2VsYWdlIC0gdGFwZXJzIGRvd24gc2hhcnBseSB0b3dhcmQgdGFpbCAtLT4KICA8cGF0aCBkPSJNNiAyMUw0IDIwLjUgNCAxOS41IDYgMTkgMTAgMTcgMTQgMTVoMjBsNiA0djVsLTIgMy02IDItMTAgMS04LTEtNi0zeiIgZmlsbD0iIzVBNkU1QSIgc3Ryb2tlPSIjM0E0QTNBIiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgogIDwhLS0gVGFuZGVtIGNvY2twaXQgLSBmcm9udCBndW5uZXIgKyByZWFyIHBpbG90IC0tPgogIDxwYXRoIGQ9Ik0zMyAxNWw1IDN2NGwtNCAxLjVoLTJWMTV6IiBmaWxsPSIjOEJDNUEwIiBzdHJva2U9IiMzQTRBM0EiIHN0cm9rZS13aWR0aD0iMC43NSIgb3BhY2l0eT0iMC44Ii8+CiAgPHBhdGggZD0iTTI4IDE1LjVsNC0uNXY4aC0ybC0zLTJ2LTUuNXoiIGZpbGw9IiM4QkM1QTAiIHN0cm9rZT0iIzNBNEEzQSIgc3Ryb2tlLXdpZHRoPSIwLjc1IiBvcGFjaXR5PSIwLjciLz4KICA8IS0tIFRhaWwgYm9vbSAtIHRhcGVycyBmcm9tIGZ1c2VsYWdlIGRvd24gdG8gdGFpbCAtLT4KICA8cG9seWdvbiBwb2ludHM9IjE0LDE5IDYsMTkgNCwxOS41IDQsMjAuNSA2LDIxIDE0LDIyIiBmaWxsPSIjNEE1QTRBIiBzdHJva2U9IiMzQTRBM0EiIHN0cm9rZS13aWR0aD0iMC41IiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPCEtLSBUYWlsIGZpbiAtIHZlcnRpY2FsIHN0YWJpbGl6ZXIgLS0+CiAgPHBhdGggZD0iTTQsMTkuNSBMMiwxNSIgc3Ryb2tlPSIjNUE2RTVBIiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPCEtLSBUYWlsIHJvdG9yIC0tPgogIDxsaW5lIHgxPSIyIiB5MT0iMTMiIHgyPSIyIiB5Mj0iMTciIHN0cm9rZT0iIzVBNkU1QSIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDwhLS0gSG9yaXpvbnRhbCBzdGFiaWxpemVyIC0tPgogIDxsaW5lIHgxPSI1IiB5MT0iMjEiIHgyPSI1IiB5Mj0iMjQiIHN0cm9rZT0iIzVBNkU1QSIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDwhLS0gU3R1YiB3aW5ncyAtLT4KICA8cmVjdCB4PSIyMiIgeT0iMjUiIHdpZHRoPSIxMCIgaGVpZ2h0PSIxLjUiIHJ4PSIwLjUiIGZpbGw9IiM0QTVBNEEiIHN0cm9rZT0iIzNBNEEzQSIgc3Ryb2tlLXdpZHRoPSIwLjUiLz4KICA8IS0tIFB5bG9ucyArIG9yZG5hbmNlIC0tPgogIDxsaW5lIHgxPSIyMCIgeTE9IjI2IiB4Mj0iMjAiIHkyPSIyOSIgc3Ryb2tlPSIjNTU1IiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPGxpbmUgeDE9IjM0IiB5MT0iMjYiIHgyPSIzNCIgeTI9IjI5IiBzdHJva2U9IiM1NTUiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8cmVjdCB4PSIxNyIgeT0iMjguNSIgd2lkdGg9IjUiIGhlaWdodD0iMS41IiByeD0iMC43NSIgZmlsbD0iIzU1NSIvPgogIDxyZWN0IHg9IjMyIiB5PSIyOC41IiB3aWR0aD0iNSIgaGVpZ2h0PSIxLjUiIHJ4PSIwLjc1IiBmaWxsPSIjNTU1Ii8+CiAgPCEtLSBDaGluIHR1cnJldCAtLT4KICA8Y2lyY2xlIGN4PSIzOSIgY3k9IjIzIiByPSIyIiBmaWxsPSIjNDQ0IiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMC43NSIvPgogIDxjaXJjbGUgY3g9IjQwIiBjeT0iMjMiIHI9IjAuNzUiIGZpbGw9IiMyMjIiLz4KICA8IS0tIENoYWluIGd1biAtLT4KICA8bGluZSB4MT0iMzYiIHkxPSIyNC41IiB4Mj0iNDAiIHkyPSIyNC41IiBzdHJva2U9IiM0NDQiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPCEtLSBMYW5kaW5nIGdlYXIgLS0+CiAgPGxpbmUgeDE9IjIzIiB5MT0iMzAiIHgyPSIyMyIgeTI9IjMzIiBzdHJva2U9IiM0QTVBNEEiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPGxpbmUgeDE9IjMyIiB5MT0iMzAiIHgyPSIzMiIgeTI9IjMzIiBzdHJva2U9IiM0QTVBNEEiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPGxpbmUgeDE9IjIwIiB5MT0iMzMiIHgyPSIzNSIgeTI9IjMzIiBzdHJva2U9IiM0QTVBNEEiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KPC9zdmc+Cg==",
  "hospital.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEhvc3BpdGFsICBTeW1ib2w6IC9oIC0tPgogIDxyZWN0IHg9IjYiIHk9IjYiIHdpZHRoPSIzNiIgaGVpZ2h0PSIzNiIgcng9IjQiIGZpbGw9IiNGRkZGRkYiIHN0cm9rZT0iI0Q5NEE0QSIgc3Ryb2tlLXdpZHRoPSIyIi8+CiAgPHBhdGggZD0iTTE3IDE1djE4TTMxIDE1djE4TTE3IDI0aDE0IiBzdHJva2U9IiNEOTRBNEEiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+Cjwvc3ZnPgo=",
  "house-yagi.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEhvdXNlIHdpdGggWWFnaSAgU3ltYm9sOiAveSAtLT4KICA8IS0tIEFudGVubmEgbWFzdCAtLT4KICA8bGluZSB4MT0iMzYiIHkxPSIyIiB4Mj0iMzYiIHkyPSIyMCIgc3Ryb2tlPSIjNjY2IiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPCEtLSBZYWdpIGVsZW1lbnRzIC0tPgogIDxsaW5lIHgxPSIzMCIgeTE9IjQiIHgyPSI0MiIgeTI9IjQiIHN0cm9rZT0iI0Q5NEE0QSIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxsaW5lIHgxPSIzMSIgeTE9IjgiIHgyPSI0MSIgeTI9IjgiIHN0cm9rZT0iI0Q5NEE0QSIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxsaW5lIHgxPSIzMiIgeTE9IjEyIiB4Mj0iNDAiIHkyPSIxMiIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPCEtLSBIb3VzZSAtLT4KICA8cGF0aCBkPSJNMjAgMTZMNCAyOGg0djE0aDI0VjI4aDRMMjAgMTZ6IiBmaWxsPSIjNEE5MEQ5IiBzdHJva2U9IiMyQzVGOEEiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPHJlY3QgeD0iMTUiIHk9IjMyIiB3aWR0aD0iMTAiIGhlaWdodD0iMTAiIHJ4PSIxIiBmaWxsPSIjMkM1RjhBIi8+CiAgPHJlY3QgeD0iOSIgeT0iMjQiIHdpZHRoPSI2IiBoZWlnaHQ9IjUiIHJ4PSIxIiBmaWxsPSIjRThGMEZFIiBzdHJva2U9IiMyQzVGOEEiIHN0cm9rZS13aWR0aD0iMC43NSIvPgo8L3N2Zz4K",
  "house.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEhvdXNlIC8gSG9tZSBTdGF0aW9uICBTeW1ib2w6IC8tIC0tPgogIDxwYXRoIGQ9Ik0yNCA2TDQgMjJoNnYxOGgyOFYyMmg2TDI0IDZ6IiBmaWxsPSIjNEE5MEQ5IiBzdHJva2U9IiMyQzVGOEEiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPHJlY3QgeD0iMTkiIHk9IjI4IiB3aWR0aD0iMTAiIGhlaWdodD0iMTIiIHJ4PSIxIiBmaWxsPSIjMkM1RjhBIi8+CiAgPHJlY3QgeD0iMTIiIHk9IjE4IiB3aWR0aD0iNyIgaGVpZ2h0PSI2IiByeD0iMSIgZmlsbD0iI0U4RjBGRSIgc3Ryb2tlPSIjMkM1RjhBIiBzdHJva2Utd2lkdGg9IjEiLz4KICA8cmVjdCB4PSIyOSIgeT0iMTgiIHdpZHRoPSI3IiBoZWlnaHQ9IjYiIHJ4PSIxIiBmaWxsPSIjRThGMEZFIiBzdHJva2U9IiMyQzVGOEEiIHN0cm9rZS13aWR0aD0iMSIvPgo8L3N2Zz4K",
  "ht-radio.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEhUIC8gSGFuZGhlbGQgUmFkaW8gIFN5bWJvbDogL3UgLS0+CiAgPCEtLSBBbnRlbm5hIC0tPgogIDxsaW5lIHgxPSIyMCIgeTE9IjIiIHgyPSIyMCIgeTI9IjE0IiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPCEtLSBCb2R5IC0tPgogIDxyZWN0IHg9IjE0IiB5PSIxMiIgd2lkdGg9IjIwIiBoZWlnaHQ9IjMwIiByeD0iMyIgZmlsbD0iIzMzMyIgc3Ryb2tlPSIjMWExYTFhIiBzdHJva2Utd2lkdGg9IjEuNSIvPgogIDwhLS0gU2NyZWVuIC0tPgogIDxyZWN0IHg9IjE3IiB5PSIxNSIgd2lkdGg9IjE0IiBoZWlnaHQ9IjgiIHJ4PSIxLjUiIGZpbGw9IiM0QUM5NkUiIHN0cm9rZT0iIzJBN0E0MiIgc3Ryb2tlLXdpZHRoPSIwLjc1Ii8+CiAgPCEtLSBLZXlwYWQgZG90cyAtLT4KICA8Y2lyY2xlIGN4PSIyMCIgY3k9IjI4IiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjI4IiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyOCIgY3k9IjI4IiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyMCIgY3k9IjMyIiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjMyIiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyOCIgY3k9IjMyIiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyMCIgY3k9IjM2IiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjM2IiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8Y2lyY2xlIGN4PSIyOCIgY3k9IjM2IiByPSIxLjUiIGZpbGw9IiM2NjYiLz4KICA8IS0tIFBUVCBidXR0b24gLS0+CiAgPHJlY3QgeD0iMTEiIHk9IjE4IiB3aWR0aD0iMyIgaGVpZ2h0PSIxMCIgcng9IjEiIGZpbGw9IiM1NTUiLz4KPC9zdmc+Cg==",
  "jeep.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIEplZXAgV3JhbmdsZXIgIFN5bWJvbDogL2ogIEZhY2luZyByaWdodCAtLT4KICA8IS0tIEhvb2QgLSBmbGF0LCBsb3dlciB0aGFuIGNhYmluIC0tPgogIDxyZWN0IHg9IjI4IiB5PSIxOCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjgiIHJ4PSIxLjUiIGZpbGw9IiM1QjhDM0UiIHN0cm9rZT0iIzNBNUMyNyIgc3Ryb2tlLXdpZHRoPSIxLjUiLz4KICA8IS0tIENhYmluIC0gdGFsbGVyIGJveHkgc2hhcGUgLS0+CiAgPHJlY3QgeD0iOCIgeT0iMTAiIHdpZHRoPSIyMiIgaGVpZ2h0PSIxNiIgcng9IjEuNSIgZmlsbD0iIzVCOEMzRSIgc3Ryb2tlPSIjM0E1QzI3IiBzdHJva2Utd2lkdGg9IjEuNSIvPgogIDwhLS0gV2luZHNoaWVsZCAtIG5lYXJseSB2ZXJ0aWNhbCwgaWNvbmljIFdyYW5nbGVyIGFuZ2xlIC0tPgogIDxwYXRoIGQ9Ik0yOCAxMWwyIDdoLTJWMTF6IiBmaWxsPSIjQzVFM0Y2IiBzdHJva2U9IiMzQTVDMjciIHN0cm9rZS13aWR0aD0iMC43NSIvPgogIDwhLS0gU2lkZSB3aW5kb3dzIC0tPgogIDxyZWN0IHg9IjE0IiB5PSIxMiIgd2lkdGg9IjYiIGhlaWdodD0iNiIgcng9IjEiIGZpbGw9IiNDNUUzRjYiIHN0cm9rZT0iIzNBNUMyNyIgc3Ryb2tlLXdpZHRoPSIwLjc1Ii8+CiAgPHJlY3QgeD0iMjIiIHk9IjEyIiB3aWR0aD0iNSIgaGVpZ2h0PSI2IiByeD0iMSIgZmlsbD0iI0M1RTNGNiIgc3Ryb2tlPSIjM0E1QzI3IiBzdHJva2Utd2lkdGg9IjAuNzUiLz4KICA8IS0tIERvb3IgbGluZSAtLT4KICA8bGluZSB4MT0iMjAiIHkxPSIxMiIgeDI9IjIwIiB5Mj0iMjYiIHN0cm9rZT0iIzNBNUMyNyIgc3Ryb2tlLXdpZHRoPSIwLjc1Ii8+CiAgPCEtLSA3LXNsb3QgZ3JpbGxlIChzaW1wbGlmaWVkKSAtLT4KICA8bGluZSB4MT0iNDIiIHkxPSIyMCIgeDI9IjQyIiB5Mj0iMjUiIHN0cm9rZT0iIzJENEExQyIgc3Ryb2tlLXdpZHRoPSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8bGluZSB4MT0iNDAiIHkxPSIyMCIgeDI9IjQwIiB5Mj0iMjUiIHN0cm9rZT0iIzJENEExQyIgc3Ryb2tlLXdpZHRoPSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8bGluZSB4MT0iNDQiIHkxPSIyMCIgeDI9IjQ0IiB5Mj0iMjUiIHN0cm9rZT0iIzJENEExQyIgc3Ryb2tlLXdpZHRoPSIxIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8IS0tIFJvdW5kIGhlYWRsaWdodCAtLT4KICA8Y2lyY2xlIGN4PSI0NCIgY3k9IjIyIiByPSIyIiBmaWxsPSIjRkZFMDY2IiBzdHJva2U9IiNDQ0EwMDAiIHN0cm9rZS13aWR0aD0iMC43NSIvPgogIDwhLS0gRmVuZGVyIGZsYXJlcyAtLT4KICA8cGF0aCBkPSJNMTAgMjZjMCAzIDMgNSA2IDUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzNBNUMyNyIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8cGF0aCBkPSJNMzIgMjZjMCAzIDMgNSA2IDUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzNBNUMyNyIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8IS0tIFNwYXJlIHRpcmUgb24gYmFjayAtLT4KICA8Y2lyY2xlIGN4PSI4IiBjeT0iMjEiIHI9IjUiIGZpbGw9IiM0NDQiIHN0cm9rZT0iIzMzMyIgc3Ryb2tlLXdpZHRoPSIxLjUiLz4KICA8Y2lyY2xlIGN4PSI4IiBjeT0iMjEiIHI9IjIiIGZpbGw9IiM2NjYiLz4KICA8IS0tIFJvY2tlciBwYW5lbCAvIHVuZGVyY2FycmlhZ2UgLS0+CiAgPHJlY3QgeD0iMTAiIHk9IjI2IiB3aWR0aD0iMzQiIGhlaWdodD0iMyIgcng9IjEiIGZpbGw9IiMzQTVDMjciLz4KICA8IS0tIEJpZyBvZmYtcm9hZCB0aXJlcyAtLT4KICA8Y2lyY2xlIGN4PSIxNiIgY3k9IjM0IiByPSI2IiBmaWxsPSIjMzMzIiBzdHJva2U9IiM1NTUiIHN0cm9rZS13aWR0aD0iMS41Ii8+CiAgPGNpcmNsZSBjeD0iMTYiIGN5PSIzNCIgcj0iMi41IiBmaWxsPSIjNzc3Ii8+CiAgPGNpcmNsZSBjeD0iMzgiIGN5PSIzNCIgcj0iNiIgZmlsbD0iIzMzMyIgc3Ryb2tlPSIjNTU1IiBzdHJva2Utd2lkdGg9IjEuNSIvPgogIDxjaXJjbGUgY3g9IjM4IiBjeT0iMzQiIHI9IjIuNSIgZmlsbD0iIzc3NyIvPgogIDwhLS0gVHJlYWQgZGV0YWlsIG9uIHRpcmVzIC0tPgogIDxjaXJjbGUgY3g9IjE2IiBjeT0iMzQiIHI9IjQuNSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjNDQ0IiBzdHJva2Utd2lkdGg9IjAuNzUiLz4KICA8Y2lyY2xlIGN4PSIzOCIgY3k9IjM0IiByPSI0LjUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzQ0NCIgc3Ryb2tlLXdpZHRoPSIwLjc1Ii8+Cjwvc3ZnPgo=",
  "motorcycle.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIE1vdG9yY3ljbGUgIFN5bWJvbDogLzwgRmFjaW5nIHJpZ2h0IC0tPgogIDwhLS0gUmVhciB3aGVlbCAtLT4KICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjM0IiByPSI3IiBmaWxsPSJub25lIiBzdHJva2U9IiMzMzMiIHN0cm9rZS13aWR0aD0iMi41Ii8+CiAgPGNpcmNsZSBjeD0iMTIiIGN5PSIzNCIgcj0iMiIgZmlsbD0iIzU1NSIvPgogIDwhLS0gRnJvbnQgd2hlZWwgLS0+CiAgPGNpcmNsZSBjeD0iMzgiIGN5PSIzNCIgcj0iNyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMzMzIiBzdHJva2Utd2lkdGg9IjIuNSIvPgogIDxjaXJjbGUgY3g9IjM4IiBjeT0iMzQiIHI9IjIiIGZpbGw9IiM1NTUiLz4KICA8IS0tIEZyYW1lIC0gbWFpbiB0cmlhbmdsZSAtLT4KICA8cGF0aCBkPSJNMTIgMzRsMTItMTRoNmw4IDE0IiBmaWxsPSJub25lIiBzdHJva2U9IiM4ODgiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgogIDwhLS0gRm9yayB0byBmcm9udCB3aGVlbCAtLT4KICA8cGF0aCBkPSJNMzQgMjJsNCAxMiIgc3Ryb2tlPSIjODg4IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDwhLS0gRW5naW5lIGJsb2NrIC0tPgogIDxyZWN0IHg9IjE2IiB5PSIyNyIgd2lkdGg9IjEwIiBoZWlnaHQ9IjciIHJ4PSIxLjUiIGZpbGw9IiM2NjYiIHN0cm9rZT0iIzQ0NCIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPGxpbmUgeDE9IjE4IiB5MT0iMjkiIHgyPSIxOCIgeTI9IjMyIiBzdHJva2U9IiM1NTUiIHN0cm9rZS13aWR0aD0iMSIvPgogIDxsaW5lIHgxPSIyMSIgeTE9IjI5IiB4Mj0iMjEiIHkyPSIzMiIgc3Ryb2tlPSIjNTU1IiBzdHJva2Utd2lkdGg9IjEiLz4KICA8IS0tIEV4aGF1c3QgcGlwZXMgLS0+CiAgPHBhdGggZD0iTTE2IDMyYy0yIDItMiA0IDAgNGgzIiBmaWxsPSJub25lIiBzdHJva2U9IiNBQTc3MzMiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8IS0tIEZ1ZWwgdGFuayAtLT4KICA8ZWxsaXBzZSBjeD0iMjYiIGN5PSIyMSIgcng9IjUiIHJ5PSIzIiBmaWxsPSIjRDk0QTRBIiBzdHJva2U9IiM4QjJFMkUiIHN0cm9rZS13aWR0aD0iMSIvPgogIDwhLS0gU2VhdCAtLT4KICA8cGF0aCBkPSJNMTggMjJoOGMxIDAgMS41LTEgMS0ybC0xLTFoLThsLTEgMWMtLjUgMSAwIDIgMSAyeiIgZmlsbD0iIzIyMiIgc3Ryb2tlPSIjMTExIiBzdHJva2Utd2lkdGg9IjAuNzUiLz4KICA8IS0tIEhhbmRsZWJhcnMgLS0+CiAgPHBhdGggZD0iTTMzIDE4bDQtNCIgc3Ryb2tlPSIjNjY2IiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPHBhdGggZD0iTTMzIDE4bDIgMiIgc3Ryb2tlPSIjNjY2IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDwhLS0gSGVhZGxpZ2h0IC0tPgogIDxjaXJjbGUgY3g9IjM3IiBjeT0iMjYiIHI9IjEuNSIgZmlsbD0iI0ZGRTA2NiIgc3Ryb2tlPSIjQ0NBMDAwIiBzdHJva2Utd2lkdGg9IjAuNzUiLz4KICA8IS0tIEZlbmRlciBoaW50IC0tPgogIDxwYXRoIGQ9Ik02IDMwYzItMyA1LTQgNy00IiBmaWxsPSJub25lIiBzdHJva2U9IiM0NDQiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KPC9zdmc+Cg==",
  "person.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFBlcnNvbiAvIFdhbGtlciAgU3ltYm9sOiAvWyAtLT4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjEwIiByPSI1IiBmaWxsPSIjRThBNjRBIiBzdHJva2U9IiNBMDY4MjAiIHN0cm9rZS13aWR0aD0iMS41Ii8+CiAgPHBhdGggZD0iTTI0IDE1djE0IiBzdHJva2U9IiNBMDY4MjAiIHN0cm9rZS13aWR0aD0iMyIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPHBhdGggZD0iTTI0IDE5bC05IDgiIHN0cm9rZT0iI0EwNjgyMCIgc3Ryb2tlLXdpZHRoPSIyLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxwYXRoIGQ9Ik0yNCAxOWw5IDgiIHN0cm9rZT0iI0EwNjgyMCIgc3Ryb2tlLXdpZHRoPSIyLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxwYXRoIGQ9Ik0yNCAyOWwtNyAxNCIgc3Ryb2tlPSIjQTA2ODIwIiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPHBhdGggZD0iTTI0IDI5bDcgMTQiIHN0cm9rZT0iI0EwNjgyMCIgc3Ryb2tlLXdpZHRoPSIyLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K",
  "police.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFBvbGljZSAgU3ltYm9sOiAvISAtLT4KICA8cmVjdCB4PSI2IiB5PSI2IiB3aWR0aD0iMzYiIGhlaWdodD0iMzYiIHJ4PSI0IiBmaWxsPSIjMUEzQzZFIiBzdHJva2U9IiMwRDIyNDAiIHN0cm9rZS13aWR0aD0iMS41Ii8+CiAgPCEtLSBTaGllbGQgc2hhcGUgLS0+CiAgPHBhdGggZD0iTTI0IDEwbDEyIDR2MTBjMCA4LTUgMTQtMTIgMTYtNy0yLTEyLTgtMTItMTZWMTRsMTItNHoiIGZpbGw9IiMzQTZBQUYiIHN0cm9rZT0iIzFBM0M2RSIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPCEtLSBTdGFyIC0tPgogIDxwb2x5Z29uIHBvaW50cz0iMjQsMTYgMjUuOCwyMSAzMSwyMSAyNywyNC41IDI4LjUsMzAgMjQsMjcgMTkuNSwzMCAyMSwyNC41IDE3LDIxIDIyLjIsMjEiIGZpbGw9IiNFOEM4NEEiIHN0cm9rZT0iI0EwODYyMCIgc3Ryb2tlLXdpZHRoPSIwLjUiLz4KPC9zdmc+Cg==",
  "powerboat.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFBvd2VyIEJvYXQgIFN5bWJvbDogL3MgLS0+CiAgPHBhdGggZD0iTTYgMzBsNC0xMmgyNGw2IDEySDZ6IiBmaWxsPSIjM0E3QUJGIiBzdHJva2U9IiMxQTRBN0YiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPHBhdGggZD0iTTYgMzBjNCA2IDEyIDggMTggOHMxNC0yIDE4LThINnoiIGZpbGw9IiMxQTRBN0YiIHN0cm9rZT0iIzFBNEE3RiIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPCEtLSBDYWJpbiAtLT4KICA8cmVjdCB4PSIxNCIgeT0iMTYiIHdpZHRoPSIxNCIgaGVpZ2h0PSI4IiByeD0iMiIgZmlsbD0iI0U4RThFOCIgc3Ryb2tlPSIjMUE0QTdGIiBzdHJva2Utd2lkdGg9IjEiLz4KICA8cmVjdCB4PSIxNiIgeT0iMTcuNSIgd2lkdGg9IjQiIGhlaWdodD0iNSIgcng9IjEiIGZpbGw9IiNDNUUzRjYiIHN0cm9rZT0iIzFBNEE3RiIgc3Ryb2tlLXdpZHRoPSIwLjUiLz4KICA8cmVjdCB4PSIyMiIgeT0iMTcuNSIgd2lkdGg9IjQiIGhlaWdodD0iNSIgcng9IjEiIGZpbGw9IiNDNUUzRjYiIHN0cm9rZT0iIzFBNEE3RiIgc3Ryb2tlLXdpZHRoPSIwLjUiLz4KPC9zdmc+Cg==",
  "redcross.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFJlZCBDcm9zcyAgU3ltYm9sOiAvKyAtLT4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjI0IiByPSIxOSIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjIiLz4KICA8cmVjdCB4PSIxOSIgeT0iMTAiIHdpZHRoPSIxMCIgaGVpZ2h0PSIyOCIgcng9IjEuNSIgZmlsbD0iI0Q5NEE0QSIvPgogIDxyZWN0IHg9IjEwIiB5PSIxOSIgd2lkdGg9IjI4IiBoZWlnaHQ9IjEwIiByeD0iMS41IiBmaWxsPSIjRDk0QTRBIi8+Cjwvc3ZnPgo=",
  "repeater.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFJlcGVhdGVyIC8gQW50ZW5uYSAgU3ltYm9sOiAvciAtLT4KICA8bGluZSB4MT0iMjQiIHkxPSI4IiB4Mj0iMjQiIHkyPSI0MiIgc3Ryb2tlPSIjNjY2IiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPCEtLSBBbnRlbm5hIGVsZW1lbnRzIC0tPgogIDxsaW5lIHgxPSIxNCIgeTE9IjE0IiB4Mj0iMjQiIHkyPSIyMCIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxsaW5lIHgxPSIzNCIgeTE9IjE0IiB4Mj0iMjQiIHkyPSIyMCIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxsaW5lIHgxPSIxNiIgeTE9IjIyIiB4Mj0iMjQiIHkyPSIyNiIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxsaW5lIHgxPSIzMiIgeTE9IjIyIiB4Mj0iMjQiIHkyPSIyNiIgc3Ryb2tlPSIjRDk0QTRBIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDwhLS0gVG9wIGVsZW1lbnQgLS0+CiAgPGNpcmNsZSBjeD0iMjQiIGN5PSI4IiByPSIyLjUiIGZpbGw9IiNEOTRBNEEiIHN0cm9rZT0iIzhCMkUyRSIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPCEtLSBCYXNlIC0tPgogIDxyZWN0IHg9IjE4IiB5PSI0MCIgd2lkdGg9IjEyIiBoZWlnaHQ9IjQiIHJ4PSIxIiBmaWxsPSIjODg4IiBzdHJva2U9IiM2NjYiIHN0cm9rZS13aWR0aD0iMSIvPgo8L3N2Zz4K",
  "rv.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFJlY3JlYXRpb25hbCBWZWhpY2xlICBTeW1ib2w6IC9SIC0tPgogIDwhLS0gTWFpbiBib2R5IC0gdGFsbCBib3h5IFJWIHNoYXBlIC0tPgogIDxyZWN0IHg9IjQiIHk9IjEwIiB3aWR0aD0iMzQiIGhlaWdodD0iMjIiIHJ4PSIyIiBmaWxsPSIjRThEQ0M4IiBzdHJva2U9IiM4QjczNTUiIHN0cm9rZS13aWR0aD0iMS41Ii8+CiAgPCEtLSBPdmVyLWNhYiBidWxnZSAoY2xhc3NpYyBSViBwcm9maWxlKSAtLT4KICA8cGF0aCBkPSJNMzggMTZoNmEyIDIgMCAwIDEgMiAydjE0SDM4IiBmaWxsPSIjRThEQ0M4IiBzdHJva2U9IiM4QjczNTUiIHN0cm9rZS13aWR0aD0iMS41Ii8+CiAgPCEtLSBDYWIgd2luZHNoaWVsZCAtLT4KICA8cmVjdCB4PSIzOSIgeT0iMTgiIHdpZHRoPSI1IiBoZWlnaHQ9IjUiIHJ4PSIxIiBmaWxsPSIjQzVFM0Y2IiBzdHJva2U9IiM4QjczNTUiIHN0cm9rZS13aWR0aD0iMC43NSIvPgogIDwhLS0gQ29sb3Igc3RyaXBlIC0gYnJvd24vdGFuIFJWIGxvb2sgLS0+CiAgPHJlY3QgeD0iNCIgeT0iMjIiIHdpZHRoPSIzNCIgaGVpZ2h0PSI0IiBmaWxsPSIjQzQ4NTNBIiBvcGFjaXR5PSIwLjciLz4KICA8cmVjdCB4PSI0IiB5PSIyNiIgd2lkdGg9IjM0IiBoZWlnaHQ9IjIiIGZpbGw9IiM4QjVFMkIiIG9wYWNpdHk9IjAuNSIvPgogIDwhLS0gV2luZG93cyAtIGxhcmdlIFJWIHN0eWxlIC0tPgogIDxyZWN0IHg9IjgiIHk9IjEzIiB3aWR0aD0iNyIgaGVpZ2h0PSI2IiByeD0iMSIgZmlsbD0iI0M1RTNGNiIgc3Ryb2tlPSIjOEI3MzU1IiBzdHJva2Utd2lkdGg9IjAuNzUiLz4KICA8cmVjdCB4PSIxOCIgeT0iMTMiIHdpZHRoPSI3IiBoZWlnaHQ9IjYiIHJ4PSIxIiBmaWxsPSIjQzVFM0Y2IiBzdHJva2U9IiM4QjczNTUiIHN0cm9rZS13aWR0aD0iMC43NSIvPgogIDxyZWN0IHg9IjI4IiB5PSIxMyIgd2lkdGg9IjUiIGhlaWdodD0iNiIgcng9IjEiIGZpbGw9IiNDNUUzRjYiIHN0cm9rZT0iIzhCNzM1NSIgc3Ryb2tlLXdpZHRoPSIwLjc1Ii8+CiAgPCEtLSBEb29yIC0tPgogIDxyZWN0IHg9IjEyIiB5PSIyMiIgd2lkdGg9IjQiIGhlaWdodD0iOCIgcng9IjAuNSIgZmlsbD0iI0EwODA2MCIgc3Ryb2tlPSIjOEI3MzU1IiBzdHJva2Utd2lkdGg9IjAuNzUiLz4KICA8Y2lyY2xlIGN4PSIxNSIgY3k9IjI2IiByPSIwLjc1IiBmaWxsPSIjQzQ4NTNBIi8+CiAgPCEtLSBVbmRlcmNhcnJpYWdlIC0tPgogIDxyZWN0IHg9IjQiIHk9IjMyIiB3aWR0aD0iNDIiIGhlaWdodD0iMyIgcng9IjEuNSIgZmlsbD0iIzZCNTU0MCIvPgogIDwhLS0gV2hlZWxzIC0tPgogIDxjaXJjbGUgY3g9IjE0IiBjeT0iMzciIHI9IjQiIGZpbGw9IiMzMzMiIHN0cm9rZT0iIzU1NSIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPGNpcmNsZSBjeD0iMTQiIGN5PSIzNyIgcj0iMS41IiBmaWxsPSIjODg4Ii8+CiAgPGNpcmNsZSBjeD0iNDAiIGN5PSIzNyIgcj0iNCIgZmlsbD0iIzMzMyIgc3Ryb2tlPSIjNTU1IiBzdHJva2Utd2lkdGg9IjEiLz4KICA8Y2lyY2xlIGN4PSI0MCIgY3k9IjM3IiByPSIxLjUiIGZpbGw9IiM4ODgiLz4KPC9zdmc+Cg==",
  "sailboat.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFNhaWxib2F0ICBTeW1ib2w6IC9ZIC0tPgogIDxwYXRoIGQ9Ik04IDM2aDMybC00IDZIMTJsLTQtNnoiIGZpbGw9IiM1QjdFQTgiIHN0cm9rZT0iIzNBNTU3NSIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KICA8bGluZSB4MT0iMjQiIHkxPSI2IiB4Mj0iMjQiIHkyPSIzNiIgc3Ryb2tlPSIjM0E1NTc1IiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxwYXRoIGQ9Ik0yNCA4bDE0IDI0SDI0Vjh6IiBmaWxsPSIjRThFOEU4IiBzdHJva2U9IiMzQTU1NzUiIHN0cm9rZS13aWR0aD0iMS41IiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+CiAgPHBhdGggZD0iTTI0IDEybC04IDIwaDhWMTJ6IiBmaWxsPSIjRDk0QTRBIiBzdHJva2U9IiM4QjJFMkUiIHN0cm9rZS13aWR0aD0iMSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgo8L3N2Zz4K",
  "truck.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFRydWNrICBTeW1ib2w6IC9rIC0tPgogIDxyZWN0IHg9IjQiIHk9IjE0IiB3aWR0aD0iMjQiIGhlaWdodD0iMTYiIHJ4PSIyIiBmaWxsPSIjNUI4QzNFIiBzdHJva2U9IiMzQTVDMjciIHN0cm9rZS13aWR0aD0iMS41Ii8+CiAgPHBhdGggZD0iTTI4IDE4aDEwbDYgOHY0SDI4VjE4eiIgZmlsbD0iIzdBQjY0OCIgc3Ryb2tlPSIjM0E1QzI3IiBzdHJva2Utd2lkdGg9IjEuNSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPgogIDxyZWN0IHg9IjMwIiB5PSIyMCIgd2lkdGg9IjciIGhlaWdodD0iNSIgcng9IjEiIGZpbGw9IiNDNUUzRjYiIHN0cm9rZT0iIzNBNUMyNyIgc3Ryb2tlLXdpZHRoPSIwLjc1Ii8+CiAgPHJlY3QgeD0iNCIgeT0iMzAiIHdpZHRoPSI0MCIgaGVpZ2h0PSI0IiByeD0iMiIgZmlsbD0iIzNBNUMyNyIvPgogIDxjaXJjbGUgY3g9IjE0IiBjeT0iMzYiIHI9IjQiIGZpbGw9IiMzMzMiIHN0cm9rZT0iIzU1NSIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPGNpcmNsZSBjeD0iMTQiIGN5PSIzNiIgcj0iMS41IiBmaWxsPSIjODg4Ii8+CiAgPGNpcmNsZSBjeD0iMzgiIGN5PSIzNiIgcj0iNCIgZmlsbD0iIzMzMyIgc3Ryb2tlPSIjNTU1IiBzdHJva2Utd2lkdGg9IjEiLz4KICA8Y2lyY2xlIGN4PSIzOCIgY3k9IjM2IiByPSIxLjUiIGZpbGw9IiM4ODgiLz4KPC9zdmc+Cg==",
  "weather-station.svg": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0OCA0OCIgd2lkdGg9IjQ4IiBoZWlnaHQ9IjQ4Ij4KICA8IS0tIFdlYXRoZXIgU3RhdGlvbiAgU3ltYm9sOiAvXyAtLT4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjI0IiByPSIxOCIgZmlsbD0iI0UwRjBGRiIgc3Ryb2tlPSIjM0E3QUJGIiBzdHJva2Utd2lkdGg9IjEuNSIvPgogIDwhLS0gV2luZCB2YW5lIC0tPgogIDxsaW5lIHgxPSIyNCIgeTE9IjgiIHgyPSIyNCIgeTI9IjQwIiBzdHJva2U9IiMzQTdBQkYiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPGxpbmUgeDE9IjEyIiB5MT0iMjQiIHgyPSIzNiIgeTI9IjI0IiBzdHJva2U9IiMzQTdBQkYiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CiAgPCEtLSBBcnJvdyBwb2ludGluZyB1cC1yaWdodCAod2luZCBkaXJlY3Rpb24gaW5kaWNhdG9yKSAtLT4KICA8cGF0aCBkPSJNMjQgMjRsMTAtMTAiIHN0cm9rZT0iI0Q5NEE0QSIgc3Ryb2tlLXdpZHRoPSIyLjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgogIDxwYXRoIGQ9Ik0zMCAxNGg0djQiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0Q5NEE0QSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KICA8Y2lyY2xlIGN4PSIyNCIgY3k9IjI0IiByPSIzIiBmaWxsPSIjM0E3QUJGIi8+Cjwvc3ZnPgo="
};

const symbols = [
  { name: 'House', code: '/-', file: 'house.svg' },
  { name: 'House + Yagi', code: '/y', file: 'house-yagi.svg' },
  { name: 'Car', code: '/>', file: 'car.svg' },
  { name: 'Truck', code: '/k', file: 'truck.svg' },
  { name: 'Jeep', code: '/j', file: 'jeep.svg' },
  { name: 'RV', code: '/R', file: 'rv.svg' },
  { name: 'Motorcycle', code: '/<', file: 'motorcycle.svg' },
  { name: 'Bicycle', code: '/b', file: 'bicycle.svg' },
  { name: 'Person', code: '/[', file: 'person.svg' },
  { name: 'Sailboat', code: '/Y', file: 'sailboat.svg' },
  { name: 'Power Boat', code: '/s', file: 'powerboat.svg' },
  { name: 'Aircraft (lg)', code: '/^', file: 'aircraft-large.svg' },
  { name: 'Aircraft (sm)', code: "/\'", file: 'aircraft-small.svg' },
  { name: 'Helicopter', code: '/X', file: 'helicopter.svg' },
  { name: 'Digipeater', code: '/#', file: 'digipeater.svg' },
  { name: 'Gateway', code: '/&', file: 'gateway.svg' },
  { name: 'Repeater', code: '/r', file: 'repeater.svg' },
  { name: 'Weather Stn', code: '/_', file: 'weather-station.svg' },
  { name: 'Hospital', code: '/h', file: 'hospital.svg' },
  { name: 'Ambulance', code: '/a', file: 'ambulance.svg' },
  { name: 'Fire Truck', code: '/f', file: 'firetruck.svg' },
  { name: 'Police', code: '/!', file: 'police.svg' },
  { name: 'Red Cross', code: '/+', file: 'redcross.svg' },
  { name: 'EOC', code: '/o', file: 'eoc.svg' },
  { name: 'HT Radio', code: '/u', file: 'ht-radio.svg' },
];

const sizes = [24, 32, 48, 64];

// Catalog grid
const grid = document.getElementById('symbolGrid');
symbols.forEach(sym => {
  const card = document.createElement('div');
  card.className = 'symbol-card';
  let sizesHtml = '<div class="symbol-sizes">';
  sizes.forEach(s => {
    sizesHtml += '<div class="size">' +
      '<img src="' + SVG[sym.file] + '" width="' + s + '" height="' + s + '">' +
      '<span>' + s + '</span></div>';
  });
  sizesHtml += '</div>';
  card.innerHTML = sizesHtml +
    '<div class="symbol-name">' + sym.name + '</div>' +
    '<div class="symbol-code">' + sym.code + '</div>';
  grid.appendChild(card);
});

// Map simulation
const mapSurface = document.getElementById('mapSurface');
const mapStations = [
  { sym: 'car.svg', call: 'KN4MKB-9', x: 15, y: 45 },
  { sym: 'car.svg', call: 'W4DOC-9', x: 55, y: 65 },
  { sym: 'house.svg', call: 'KI4HDU', x: 25, y: 30 },
  { sym: 'house-yagi.svg', call: 'N4LMC-10', x: 72, y: 25 },
  { sym: 'digipeater.svg', call: 'W4KEV-1', x: 45, y: 20 },
  { sym: 'gateway.svg', call: 'KN4MKB-15', x: 50, y: 50 },
  { sym: 'weather-station.svg', call: 'EW9876', x: 80, y: 70 },
  { sym: 'truck.svg', call: 'KE4FOX-12', x: 35, y: 70 },
  { sym: 'repeater.svg', call: 'W4BBB', x: 85, y: 35 },
  { sym: 'ambulance.svg', call: 'KF4AMB', x: 20, y: 75 },
  { sym: 'person.svg', call: 'KG4HBR-7', x: 62, y: 40 },
  { sym: 'helicopter.svg', call: 'N4HELI-14', x: 38, y: 35 },
  { sym: 'eoc.svg', call: 'KN4EOC', x: 58, y: 82 },
  { sym: 'sailboat.svg', call: 'W4SAIL-6', x: 10, y: 60 },
  { sym: 'bicycle.svg', call: 'KD4BKE-9', x: 75, y: 55 },
  { sym: 'motorcycle.svg', call: 'N4RDR-9', x: 42, y: 88 },
];
mapStations.forEach(s => {
  const m = document.createElement('div');
  m.className = 'map-marker';
  m.style.left = s.x + '%';
  m.style.top = s.y + '%';
  m.innerHTML = '<span class="callsign">' + s.call + '</span>' +
    '<img src="' + SVG[s.sym] + '" width="28" height="28">';
  mapSurface.appendChild(m);
});

// Dark/light comparison
const darkPanel = document.getElementById('darkPanel');
const lightPanel = document.getElementById('lightPanel');
symbols.forEach(sym => {
  [darkPanel, lightPanel].forEach(panel => {
    const img = document.createElement('img');
    img.src = SVG[sym.file];
    img.width = 36; img.height = 36; img.title = sym.name;
    panel.appendChild(img);
  });
});

// Overlay test
const overlayGrid = document.getElementById('overlayGrid');
const oSyms = ['digipeater.svg', 'gateway.svg', 'eoc.svg', 'car.svg', 'redcross.svg'];
const oChars = ['1', '5', 'A', 'E', 'R', 'W'];
oSyms.forEach(sym => {
  oChars.forEach(ch => {
    const ex = document.createElement('div');
    ex.className = 'overlay-example';
    ex.innerHTML = '<img src="' + SVG[sym] + '" width="48" height="48">' +
      '<div class="overlay-char">' + ch + '</div>';
    overlayGrid.appendChild(ex);
  });
});
</script>
</body>
</html>