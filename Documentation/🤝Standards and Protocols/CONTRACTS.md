# Contracts kept by EDITORS.DrawingSheet

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `drawingsheet` | `js/app.js:36` |
| Host link | `connectHost` | `js/softappLink.js:22` |
| Block fields | block type `drawingsheet`; `sheetSize`, `drawingCode`, `title`, `projectName`, `clientName`, `sheetNumber`, `sheetTotal`, `scaleText`, `engineer`, `drafter`, `date`, `currentRev`, `revisions[]` | `js/sheetModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/app.js:13`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Drawing sheet block | the CAD (when opened from a drawing), or a .json file via Open | 17 |
| <drawing code>.ifc | Open Model: an IFC4X3 file (the IfcDocumentInformation and its revisions), or the sheet .json | 18 |
| Discovered | the bus: what scanners and agents found (kinds in config/discovered.json), shown read-only | 19 |

### Outputs

| Name | To | Line |
|---|---|---|
| Drawing sheet block | the CAD on Save and on every edit; standalone Save downloads <drawing code>.json | 22 |
| <drawing code>.ifc + .json | Save Model: the sheet as IFC4X3_ADD2 — IfcDocumentInformation per revision, chained, on the IfcProject — and its .json twin | 23 |

### Controls

| Name | How | Line |
|---|---|---|
| Sheet size | pick the paper size; the border redraws | 26 |
| Inspector fields | code, title, project, client, sheet number / total, scale, engineer | 27 |
| Add revision | type Rev and a description, Add; edit or delete rows in the revision table | 28 |
| Discovered / Open Block / Open Model / Save Model / Save & Return / Close | header buttons | 29 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`, `save_failed`.

## Files

- `<drawing code>.json`: the block.
- `<drawing code>.ifc`: one `IfcDocumentInformation` for each revision, chained by `REVISION` relationships.

The IFC code is `js/ifc/sheetIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## Bus

`APKSoftapp.discovered()` with `config/discovered.json`; the list is read only.

## Configuration files

| File | Keys |
|---|---|
| `config/discovered.json` | `kinds` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `SHEET_IFC_SCHEMA` | const | `js/ifc/sheetIfc.js:31` |  |
| `toIfc(sheetIn, opts = {})` | function | `js/ifc/sheetIfc.js:39` | The sheet (a SheetModel, or its toJSON block) as one IFC4X3_ADD2 file. |
| `SheetIfcError` | class | `js/ifc/sheetIfc.js:93` |  |
| `fromIfc(textIn)` | function | `js/ifc/sheetIfc.js:98` | An .ifc this editor wrote back into the sheet block (what toJSON gives). |
| `StepWriter` | class | `js/ifc/stepWriter.js:11` |  |
| `R` | const | `js/ifc/stepWriter.js:41` | A REAL; |
| `E` | const | `js/ifc/stepWriter.js:42` |  |
| `DERIVED` | const | `js/ifc/stepWriter.js:43` |  |
| `label` | const | `js/ifc/stepWriter.js:44` |  |
| `text` | const | `js/ifc/stepWriter.js:45` |  |
| `ident` | const | `js/ifc/stepWriter.js:46` |  |
| `int` | const | `js/ifc/stepWriter.js:47` |  |
| `bool` | const | `js/ifc/stepWriter.js:48` |  |
| `measure` | const | `js/ifc/stepWriter.js:49` |  |
| `projectFrame(w, app)` | function | `js/ifc/stepWriter.js:56` | The project frame every editor's file opens with: owner, units (mm, m², m³, s), the 3D Model context (Body, FootPrint) and the 2D Plan context (Annotation). |
| `stepHeader(name, stamp, app)` | function | `js/ifc/stepWriter.js:79` | The ISO 10303-21 header every editor's file carries. |
| `psetWriter(w, oh, ifcGuid)` | function | `js/ifc/stepWriter.js:88` | Property sets collected while writing, related at the end (one IfcRelDefinesByProperties each). |
| `SHEET_SIZES` | const | `js/sheetModel.js:4` |  |
| `SheetModel` | class | `js/sheetModel.js:12` |  |
| `esc(value)` | function | `js/sheetSvg.js:7` | Every text from the model is escaped before it goes into the SVG markup. |
| `renderDrawingSheetSvg(model, options = {})` | function | `js/sheetSvg.js:11` |  |
| `linkBlock(S, { editor, blockType, Model, getModel, setModel, filename, notice })` | function | `js/softappLink.js:20` | Link a model to the CAD. |
| `discoveredRow(t)` | function | `js/softappLink.js:43` | A discovered thing as a table row: identity is MAC, else serial, else agent — never an IP. |
| `discoveredRows(things)` | function | `js/softappLink.js:58` |  |
| `DISCOVERED_COLUMNS` | const | `js/softappLink.js:62` |  |
| `loadDiscoveredConfig(url = './config/discovered.json')` | function | `js/softappLink.js:74` | The kinds to show: a tunable in config/discovered.json, never a list in source. |
| `mountDiscovered(S, T, { button, panel, status, tableHost, tableId })` | function | `js/softappLink.js:90` | The Discovered button: toggles #discovered-panel, an APKTable of what the bus knows, with each thing's live state and why. |
| `openJsonFile(S, { what, onJson, accept = '.json' })` | function | `js/softappLink.js:133` | Open a block .json from disk into `onJson(parsed, file)`. |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

| Item | Content | Kept at |
|---|---|---|
| Block | `{type: 'drawingsheet', id, sheetSize, drawingCode, title, projectName, clientName, sheetNumber, sheetTotal, scaleText, engineer, drafter, date, currentRev, revisions[{rev, date, desc, by}]}` | `js/sheetModel.js:53` |
| Sheet sizes (mm) | `ANSI_B` 431.8×279.4, `ANSI_C` 558.8×431.8, `ANSI_D` 863.6×558.8, `ISO_A3` 420×297, `ISO_A1` 841×594 | `js/sheetModel.js:4` |
| Launcher entry | `display.json` `entrypoint`, `blockTypes`: `drawingsheet`, `sheet`, `titleblock` | `display.json` |
| File names | Save & Return and download use the drawing code in lower case; Save Model uses the drawing code as typed | `js/app.js:45`, `js/app.js:215` |
| Table ids | `drawingsheet-revisions`, `drawingsheet-discovered` | `js/app.js:146`, `js/app.js:210` |
| Schema id | `apk.drawingsheet/ifc@1` | `js/ifc/sheetIfc.js:31` |
| IFC content | `IfcProject` (Name = project, LongName = client); `IfcDocumentInformation` per revision, chained by `IfcDocumentInformationRelationship` `REVISION`; `IfcDocumentReference` + `IfcRelAssociatesDocument`; `IfcAnnotation` `DRAWING_SHEET` | `js/ifc/sheetIfc.js:39` |
| `APK_DrawingSheet` | `Schema, SheetId, SheetSize, Width, Height, SheetNumber, SheetTotal, ScaleText, CurrentInRevisions` | `js/ifc/sheetIfc.js:75` |
| Read errors | `SheetIfcError`, code `bad_input` | `js/ifc/sheetIfc.js:93` |
| Time stamp | header and data are fixed: `1970-01-01T00:00:00.000Z` when no `timestamp` option | `js/ifc/sheetIfc.js:90` |
| Writer helpers | `StepWriter`, `projectFrame` (mm, m², m³, s, kg, W; Model and Plan contexts), `stepHeader`, `psetWriter` | `js/ifc/stepWriter.js:11` |

## Audit coverage

Read in full: `js/sheetModel.js`, `js/app.js`, `js/ifc/sheetIfc.js`, `js/ifc/stepWriter.js`, `js/softappLink.js` (same bytes, read in EDITORS.DSPmockUp), `display.json`, `config/discovered.json`, `js/sheetSvg.js` (long markup lines cut after 110 characters).
Read in part: `index.html` (buttons and script tags).
Not read: `css/theme.css`, `package.json`, `README.md`, `scripts/vendor-ifc.mjs` (same bytes, read in EDITORS.AdapterBuddy), `test/`, `vendor/`.
