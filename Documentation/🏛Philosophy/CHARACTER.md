# Character of EDITORS.DrawingSheet

The quotes are lines from this repository.

## Voice

### The title block is a document, not a picture

> - The sheet is an IfcDocumentInformation: Identification = drawing code, Name = title, Revision = current rev, CreationTime = the sheet's date, DocumentOwner = the engineer, Editors = the drafter (an IfcPerson by FamilyName) and whoever made the current revision (by Identification, the
>
> `js/ifc/sheetIfc.js:8`

### It quotes the IFC rule it obeys

> ], [paper]); a reference names its document or carries a Name, not both (IfcDocumentReference.WR1)
>
> `js/ifc/sheetIfc.js:84`

### Its two error sentences

> if (!sheetDoc) throw new SheetIfcError('the file has no drawing (IfcDocumentInformation)');
>
> `js/ifc/sheetIfc.js:108`

### Deterministic by design

> A STEP file written one entity at a time, numbered in the order added — so the same model always writes the same bytes. The codec is the contracts one (vendor/apk-contracts/apk-ifc.js, built from contracts/src/ifc by scripts/vendor-ifc.mjs): no IfcOpenShell in the page.
>
> `js/ifc/stepWriter.js:4`

## Odd choices and why

- Paper-only facts (size in mm, sheet number) sit on an `IfcAnnotation` named `DRAWING_SHEET`, because IFC has no word for paper.
- The writer is called `toIfc` and the reader `fromIfc`, with its own error class `SheetIfcError`.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
