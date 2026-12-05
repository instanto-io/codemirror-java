# Diff and merge

`CodeMirrorMergeWidget` compares an original baseline with a modified document.
It uses the official `@codemirror/merge` package, included in the same WebJar and
resource loader as the editor. CodeMirror injects its comparison styles; no extra
script or stylesheet references are needed. Give the widget a width and height.

```java
CodeMirrorResources.whenReady(() -> {
  CodeMirrorMergeWidget comparison = new CodeMirrorMergeWidget(
      "class Hello {}", "class Hello { String name; }");
  comparison.setLanguage(Language.JAVA);
  comparison.setSize("100%", "400px");
  comparison.setMode(CodeMirrorMergeWidget.Mode.UNIFIED);
  comparison.addValueChangeHandler(event -> saveText(event.getValue()));
  RootPanel.get("compare").add(comparison);
}, error -> showLoadError(error));
```

Import `io.instanto.codemirror.*` and `com.google.gwt.user.client.ui.RootPanel`.
The example is identical for GWT and TeaVM; use the platform dependency described in the
[README](../README.md#choose-your-platform). `saveText` and `showLoadError` are application callbacks.

| Operation | Behavior |
| --- | --- |
| `setMode(Mode.SPLIT)` | Default: original on the left, modified on the right; arrows revert individual changes into the modified document |
| `setMode(Mode.UNIFIED)` | One editable document with deleted text displayed inline and accept/reject controls |
| `getOriginal()` / `setOriginal(text)` | Read or replace the comparison baseline |
| `getValue()` / `setValue(text)` | Read or replace the modified document; setters are silent unless `setValue(text, true)` is used |
| `getChangeCount()` | Current number of changed blocks; requires attachment |
| `nextChange()` / `previousChange()` | Navigate changed blocks while attached |
| `acceptChange(index)` | In unified mode, copy a current zero-based changed block into the original baseline |
| `rejectChange(index)` | In unified mode, restore a current changed block from the original into the modified document |
| `undo()` / `redo()` | Undo or redo modified-document edits, including rejections |
| `setReadOnly(true)` | Disable user editing and merge controls; application text setters still work |
| `setCollapseUnchanged(true)` | Collapse long unchanged sections with three lines of context |
| `setLanguage(...)` / `setTheme(...)` | Configure syntax highlighting and light/dark presentation |

Accepting a change updates the baseline: it does not change the modified value or
fire a value-change event. Read `getOriginal()` if your application needs the
accepted baseline. Acceptance is not part of the modified document's undo history.
Changed-block indices are transient and must be re-evaluated after edits or merges.
Missing indices and read-only views return `false` from accept/reject. These two
methods require unified mode; split mode provides its own revert controls.

Changing mode, language, theme, read-only state or collapse settings preserves both
documents, the modified document's selection, and its undo/redo history. Use
`getSelection()` / `setSelection(...)` on the merge widget to read or move that
selection. Detaching
releases all native views and retains both texts, including accepted changes, for
reattachment. Call `onResize()` when a container changes size or becomes visible.

This is a two-document comparison and merge component. Git operations, three-way
conflict resolution and saving the result belong to the application.
