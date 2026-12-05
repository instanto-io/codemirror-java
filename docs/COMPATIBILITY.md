# Implemented scope

The showcase and Chromium/WebKit tests cover editing, atomic transactions,
Unicode offsets, selections, configuration changes, history, search/replace,
Java completion, diagnostics, listeners and disposal. Shared widget checks run
on GWT 2.13.1 and TeaVM, covering sizing, events, handler removal and reattachment.
The GWT build also checks editing, selection, history, search, diagnostics and
Java completion through the widget API, including completion after reattachment. Shared merge-widget checks cover split/unified comparison,
accept/reject, empty documents, Unicode, final-line changes, read-only commands,
value events and detach/reattach. The showcase also exercises the comparison
controls in both browser engines. Shared browser checks also cover async request
cancellation and stale results, snippet fields, completion documentation, keyboard
bindings, diagnostic fix controls, literal hover text and custom colors. Merge
contracts verify selection and undo/redo across configuration and layout changes.
TeaVM tests run in both standard and optimized builds.

The typed Java API covers multiple selections, built-in commands, custom key
bindings, asynchronous completion, snippet placeholders, diagnostic fixes, hover
help, highlights, gutter markers and editor color palettes. It does not yet expose
custom syntax parsers or a built-in connection to a language server through LSP.
Collaborative editing also remains outside this library's typed API. JVM editing and
WebAssembly are outside the validated scope.

If your application needs a CodeMirror extension beyond the typed API, it can
supply native extension objects through `setExtensions(Object)`. That method
replaces the extensions in a dedicated part of the editor's configuration;
`nativeView()` exposes the underlying CodeMirror `EditorView` for direct access.
This requires working with CodeMirror's JavaScript API and bypasses the Java
wrapper's validation.

The bundle exports `CodeMirrorTea.state` and `CodeMirrorTea.view` so such
extensions can use the same CodeMirror module instances as the editor. Avoid
loading a second copy of those modules, and let the Java wrapper continue to
manage editor disposal and updates.
