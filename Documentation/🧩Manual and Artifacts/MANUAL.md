# Drawing Sheet Editor: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor makes the border and the title block of a drawing sheet. It holds the size, code, title, project, client, sheet number, scale, engineer and revisions.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Drawing Sheet Editor**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.DrawingSheet/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Drawing Sheet Editor](../%F0%9F%93%B8Shots/drawing-sheet.png)

*Standalone page with the built-in sample title block.*

- The sheet drawing shows the border, the zone grid, the revision block and the title block.
- The right column holds the title block fields and the revision table.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Set the sheet

1. Select **Standard Sheet Size**: ANSI B, C, D or ISO A3, A1.
2. Type the drawing code, title, project and client.
3. Type the sheet number, total sheets, scale and engineer.

### Keep revisions

1. Type the revision letter and a description.
2. Press **Add**.
3. Edit or delete rows in the revision table.

### Save and open

1. Press **Save & Return** to send the block to the CAD.
2. Outside the CAD, that button downloads `<drawing code>.json`.
3. Press **Save Model** to write the `.ifc` and `.json` pair.
4. Press **Open Block** or **Open Model** to load a file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| Open Model shows "no drawing" | The `.ifc` has no `IfcDocumentInformation` | Open a file that this editor saved |
| Open says "not an IFC file" | The file is not ISO 10303-21 | Open an `.ifc` file, or use **Open Block** for `.json` |
| A current revision is not in the table | You typed it as the current revision only | Add it as a row |

## Limits

- Five sheet sizes.
- The page starts with sample values. Change them before you issue a drawing.
