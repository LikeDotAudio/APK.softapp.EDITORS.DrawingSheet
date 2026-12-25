# Principles of EDITORS.DrawingSheet

Each principle points at the code that keeps it.

## Say it once

Project and client are the IFC project names, not text on each sheet.

Kept at `js/ifc/sheetIfc.js:6`.

## A revision history is a chain

Each revision relates to the one before it.

Kept at `js/ifc/sheetIfc.js:16`.

## Round trip

`fromIfc(toIfc(sheet))` is the sheet again, and a test checks it.

Kept at `js/ifc/sheetIfc.js:25`.

## Escape all text

Model text is escaped before it goes into the SVG.

Kept at `js/sheetSvg.js:6`.
