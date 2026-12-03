# Margin — Integrated Callout and Editing Changes

This source update combines the previously discussed fixes with a controlled rewrite of the Callout geometry and interaction subsystem.

## Implemented

### Callout geometry and rendering (`Art.kt`)
- Centralized the visible leader path so rendering and hit-testing use the same straight, curved, or elbow geometry.
- Added shared body paths for the existing callout designs, including speech tails, thought puffs, shout bursts, and the folded-paper silhouette. Existing drawing styles and colours are retained.
- Added geometric hit-testing for the callout body, leader, pointer head, tag, and attachment badge.
- Expanded object bounds to include visible leaders, arrowheads, tags, badges, and notebook chips.
- Corrected edge attachment when a pointer/control point is dragged inside the callout box.
- Added an editable orthogonal elbow corner using the existing `cx`/`cy` fields; no `MgnObj` JSON version change was made.

### Selection and manipulation (`PageScrollView.kt`)
- Replaced separate sampled leader hit-testing with `Art.hitTest`, shared with the drawing geometry.
- Callouts can be selected and moved by touching their visible body or leader area.
- Callout move snapshots/cover bounds now include the full visible callout geometry.
- Added an elbow bend handle while retaining straight-to-curved bending and the existing pointer-tip handle.
- Pointer movement keeps manual curve geometry coherent and resets a manually routed elbow to automatic routing when its tip is moved.

### Editing (`ReaderActivity.kt`)
- Existing callouts and text boxes retain their original width and anchor while editing; their height is recalculated for wrapped text.
- New text objects retain their existing auto-size behaviour.
- Inline editor is explicitly multiline and wraps horizontally within the object width.
- Existing object style/design/solid state continues to be loaded and committed through the existing editor lifecycle.
- Notebook excerpt editing prefers the editable object text and falls back to PDF annotation contents.

### PDF compatibility (`PdfEngine.kt`)
- Annotation text access falls back to PDF contents when an object's editable text is empty.
- Standard PDF callout edge attachment uses the same edge geometry as Margin's custom appearance.
- Existing custom annotation metadata (`MgnObj`, including its existing `cx`/`cy` fields) is retained; no new annotation format version was introduced.

## Verification

- `git diff --check` passed.
- Full Android/Gradle compilation could not be completed in this environment: the project requires Gradle 8.7, which was not cached, and `services.gradle.org` could not be resolved from the build environment.
- No APK or Fire HD 10 device test is claimed. Build and regression testing remain required before release.

## Important regression tests

1. Tap and long-press the body, speech tail, curved leader, elbow leader, pointer tip, tag, and attachment badge.
2. Move a callout by dragging its body and by dragging its leader area.
3. Drag the pointer tip and bend handles for straight, curved, and elbow leaders.
4. Switch among all existing callout designs, colours, text styles, arrowheads, line widths, and dashed leaders; save, close, and reopen.
5. Edit long and short text in existing callouts and text boxes; verify width and anchor stay fixed while height wraps correctly.
6. Create new callouts and text boxes; verify their original auto-sizing behaviour remains.
7. Send selected PDF text to a Notebook, edit the excerpt, save, close the notebook, and reopen it.
8. Open existing PDFs containing older Margin callouts, save them, close and reopen them, and verify appearance and editability.
