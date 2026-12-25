# Architecture of EDITORS.DrawingSheet

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/app.js  (the page)
    -> js/sheetModel.js  (model)
    -> js/softappLink.js  (CAD link)
    -> js/ifc/sheetIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: drawingsheet -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/app.js` | 231 | No header comment |
| `js/ifc/sheetIfc.js` | 152 | THE DRAWING SHEET AS IFC4X3_ADD2 (IFC-CORE-DELTAS cad-9) |
| `js/ifc/stepWriter.js` | 104 | A STEP file written one entity at a time, numbered in the order added — so |
| `js/sheetModel.js` | 72 | No header comment |
| `js/sheetSvg.js` | 139 | Every text from the model is escaped before it goes into the SVG markup. |
| `js/softappLink.js` | 162 | softappLink.js — this editor on the one softapp client (ROAD-3490). |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
