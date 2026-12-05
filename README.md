# CodeMirror Java

CodeMirror Java lets you embed a **CodeMirror 6** text editor in a browser
application written in Java. Your application can read and change the document,
respond to edits, offer completions and display validation messages through a
Java API. The editor itself runs in the browser, with builds of the library for
both **GWT** and **TeaVM**.

**Alpha — `0.1.0-SNAPSHOT`.** The API and packaging may change. We target
CodeMirror 6 and maintain one GWT/JsInterop source API for both platforms.

[Showcase](https://instanto-io.github.io/codemirror-java/) ·
[GWT setup](#gwt) · [TeaVM setup](#teavm) · [Shared API](#shared-api) · [Diff and merge](docs/MERGE.md) ·
[Upstream research](docs/UPSTREAM.md)

## What the library provides

You can use the editor for a JSON configuration form, a source-code editing pane,
a template editor or a read-only code viewer. CodeMirror handles the text view,
keyboard editing, syntax highlighting, selection and undo history. Your Java
application supplies the document and decides what to do with changes: save them,
validate them, or use them elsewhere in the UI.

The Java API wraps common CodeMirror operations in types such as `CodeMirrorWidget`,
`Selection`, `Completion` and `Diagnostic`. For these features, you work with Java
methods and callbacks instead of constructing CodeMirror's JavaScript state and
view objects yourself. `CodeMirrorWidget` provides editing operations, panel
integration, sizing and value-change events directly. `CodeMirrorMergeWidget`
provides side-by-side and unified comparison, with editing and merge controls.

We maintain one GWT/JsInterop source API for both compiler targets. The GWT build
uses GWT's DOM and widget APIs directly. The TeaVM build adapts those same sources
using `gwt-user-compat` and `elemental2-compat`, so the editor and widget code shown here
can be used with either compiler. Both builds call the same bundled CodeMirror
JavaScript implementation in the browser.

The bundle includes the language support and themes listed below. Your application
still supplies its own persistence and any domain-specific validation or completion
logic. For example, selecting Java syntax highlighting does not supply a Java
compiler or a language server. The [implemented scope](docs/COMPATIBILITY.md) describes
which features have Java bindings and which remain outside this alpha.

## Choose your platform

| Platform | Library artifact | Verified compiler |
| --- | --- | --- |
| GWT | `io.instanto:codemirror-gwt:0.1.0-SNAPSHOT` | GWT 2.13.1 |
| TeaVM | `io.instanto:codemirror-teavm:0.1.0-SNAPSHOT` | TeaVM 0.16.0 |

Choose the artifact for the compiler that builds your application. Both bring in
`io.instanto:codemirror-webjar`, a JAR containing the prebuilt browser bundle and
its license notices. You use the same Java packages and editor API in either case.
The `codemirror-teavm` name in existing browser asset paths is retained for
compatibility; those assets are also used by the GWT build.

The examples below use development snapshot coordinates. Build and install the
artifacts from source for local use; a Maven Central release is not yet available.

## GWT

### Dependency and module

In a GWT application, the dependency provides the Java sources that GWT compiles
alongside your own code. Add it to your application's POM:

```xml
<dependency>
  <groupId>io.instanto</groupId>
  <artifactId>codemirror-gwt</artifactId>
  <version>0.1.0-SNAPSHOT</version>
</dependency>
```

The GWT module declaration makes those sources available to the compiler. Add
this entry to your application's `.gwt.xml` file:

```xml
<inherits name="io.instanto.CodeMirror"/>
```

`codemirror-gwt` includes Java sources and the GWT module definition. It uses
`org.gwtproject:gwt-user:2.13.1` and `com.google.elemental2:elemental2-dom:1.3.2`.

### Host page and entry point

The host page provides a place for the editor and starts your GWT application.
For a module renamed to `app`, a minimal page contains the following elements.
The container has a height so there is visible space for the editor.

```html
<div id="editor" style="height:320px"></div>
<script src="app/app.nocache.js"></script>
```

In the entry point, ask `CodeMirrorResources` to load the editor bundle. Its first
callback runs when the editor is ready to create; the second lets your application
show a useful message if loading fails. Create a `CodeMirrorWidget`, configure
it, then add it to a panel. Attachment creates the native editor automatically.

The bundle must be available on your website for this to work. The
[browser assets section](docs/ASSETS.md) explains how to arrange that during
your build.

```java
import com.google.gwt.core.client.EntryPoint;
import com.google.gwt.dom.client.Document;
import com.google.gwt.user.client.ui.RootPanel;
import io.instanto.codemirror.CodeMirrorWidget;
import io.instanto.codemirror.Language;
import io.instanto.codemirror.CodeMirrorResources;

public final class App implements EntryPoint {
  private CodeMirrorWidget editor;

  @Override public void onModuleLoad() {
    CodeMirrorResources.whenReady(() -> {
      editor = new CodeMirrorWidget();
      editor.setSize("100%", "100%");
      editor.setLanguage(Language.JAVA);
      editor.setText("class Hello {}");
      RootPanel.get("editor").add(editor);
    }, error -> Document.get().getElementById("editor")
        .setInnerText("Unable to load editor: " + error.getMessage()));
  }
}
```

Register your fully qualified `App` class as an `<entry-point>` in the application's
GWT module. Remove the widget from its panel when its screen is disposed; the
widget releases its native view automatically. See [widget lifecycle](#widget-lifecycle).
A working compiler configuration and browser contract page are in
[codemirror-gwt-tests](codemirror-gwt-tests/pom.xml).

## TeaVM

### Dependency and build modules

In a TeaVM application, use the artifact prepared for the Instanto TeaVM 0.16.0
toolchain. It exposes the same Java API as the GWT artifact, with the compatibility
implementations needed to run it through TeaVM:

```xml
<dependency>
  <groupId>io.instanto</groupId>
  <artifactId>codemirror-teavm</artifactId>
  <version>0.1.0-SNAPSHOT</version>
</dependency>
```

The compatibility work is shared with the other Instanto libraries. These modules
provide the GWT and Elemental2 APIs used by the editor, and adapt the library's
sources during its build:

| Module | Purpose |
| --- | --- |
| `io.instanto:gwt-user-compat:2.13.1.1-SNAPSHOT` | GWT DOM and widget API implementations for TeaVM |
| `io.instanto:elemental2-compat:1.2.3.1-SNAPSHOT` | Elemental2 API bindings for TeaVM |
| `io.instanto:gwt-resources-compat-maven-plugin:0.1.0-SNAPSHOT` | Generates TeaVM sources from the canonical GWT/JsInterop sources during the library build |
| `io.instanto:instanto-teavm-pom:0.1.0-SNAPSHOT` | Shared TeaVM dependency and compiler configuration |

The runtime modules are transitive dependencies. The source adapter runs when
building this library; consuming its prepared artifact does not require rerunning
that adapter over the library sources. The application still needs its TeaVM
compiler configuration and `org.teavm:teavm-classlib` dependency. See the complete
[showcase POM](codemirror-showcase/pom.xml) for a working example.

### Host page and main method

The host page starts the JavaScript compiled from your application. That
application then loads CodeMirror through the same Java resource loader used by
the GWT example. This keeps resource loading and error handling in your application
code. Give the editor a container with a height:

```html
<div id="editor" style="height:320px"></div>
<script src="app.js"></script>
<script>main();</script>
```

Configure your fully qualified `App` class as TeaVM's `mainClass`, and `app.js`
as its output file. The main method waits for CodeMirror, creates the editor and
sets its initial language and text. As with GWT, the bundle needs to be copied
into the website as explained under [Browser assets](docs/ASSETS.md).

```java
import com.google.gwt.dom.client.Document;
import com.google.gwt.user.client.ui.RootPanel;
import io.instanto.codemirror.CodeMirrorWidget;
import io.instanto.codemirror.Language;
import io.instanto.codemirror.CodeMirrorResources;

public final class App {
  private static CodeMirrorWidget editor;

  public static void main(String[] args) {
    CodeMirrorResources.whenReady(() -> {
      editor = new CodeMirrorWidget();
      editor.setSize("100%", "100%");
      editor.setLanguage(Language.JAVA);
      editor.setText("class Hello {}");
      RootPanel.get("editor").add(editor);
    }, error -> Document.get().getElementById("editor")
        .setInnerText("Unable to load editor: " + error.getMessage()));
  }
}
```

`Document` and `RootPanel` above come from `io.instanto:gwt-user-compat`.
The same `CodeMirrorWidget` API is available on both platforms. The JavaScript target is
verified; WebAssembly is outside the current tested scope.

## Browser assets

The dependency gives your Java code the editor API; the browser also needs the
CodeMirror bundle. `codemirror-webjar` contains the prebuilt bundle, language
support, themes and licence notices. Stage it into your website with the shared
`stage-assets` goal:

```xml
<plugin>
  <groupId>io.instanto</groupId>
  <artifactId>gwt-resources-compat-maven-plugin</artifactId>
  <version>0.1.0-SNAPSHOT</version>
  <executions>
    <execution><goals><goal>stage-assets</goal></goals></execution>
  </executions>
  <configuration>
    <outputDirectory>${project.build.directory}/site</outputDirectory>
  </configuration>
</plugin>
```

`CodeMirrorResources.whenReady(ready, failed)` then loads the staged bundle. See
[Browser assets](docs/ASSETS.md) for the staged layout, custom URLs, retry
behaviour and sizing.

## Widgets

Use `CodeMirrorWidget` for editing and `CodeMirrorMergeWidget` for comparison.
The same widgets work with GWT and TeaVM through `gwt-user-compat`. Their panel
owns attachment, sizing and removal, and their `HasValue<String>` API provides
the editable document and value-change events.

All editing operations are directly on `CodeMirrorWidget`: text, selections,
undo/redo, search, completion, diagnostics, configuration and update listeners.
The native editor owner is an internal implementation detail.

Load `CodeMirrorResources` before attaching a widget. You can configure a widget
before attachment through setters or supply `EditorOptions` for its initial text,
language, theme, read-only state, tab size and wrapping.

## Shared API

The examples below use `editor` for a `CodeMirrorWidget` and work on both compiler
targets. Configure text, language, theme, wrapping, tab size, read-only state,
completion sources, extensions and update listeners before or after attachment.
Selection, edits to ranges, history, search, diagnostics, focus and native-view
access require an attached widget; otherwise they throw `IllegalStateException`.

### Widget lifecycle

A widget is useful when the editor is part of a form or a screen assembled from
GWT panels. You can give it an initial value and listen for changes in the same
way as another value-bearing widget. The panel manages attachment and removal:
this example creates an editor and passes changed text to an application callback.

```java
CodeMirrorResources.whenReady(() -> {
  CodeMirrorWidget widget = new CodeMirrorWidget();
  widget.setSize("100%", "320px");
  widget.setValue("class Hello {}");
  widget.addValueChangeHandler(event -> saveText(event.getValue()));
  RootPanel.get("editor").add(widget);
}, error -> showLoadError(error));
```

Import `RootPanel` from `com.google.gwt.user.client.ui`; `saveText` and
`showLoadError` are your application callbacks. `setValue`
is silent by default; `setValue(text, true)` fires a value-change event when the
value changes. User edits and `setText(...)` also fire value-change events when
the value changes. `getText()` and `getValue()` read the same document.

Detaching disposes the native editor. Reattaching restores the retained text,
configuration, synchronous or asynchronous completion provider, key bindings,
hover provider, custom theme, extensions and update subscriptions without
registering duplicate callbacks. Selection, history, search state, diagnostics,
highlights, gutter markers and
revision reset for the new view. Discard pending validation results when a screen
is detached, even if their revision number matches a later view.

`onResize()` and `requestMeasure()` ask an attached editor to measure its container;
they do nothing while detached. `hasFocus()` returns `false` while detached.

### Read and change the document

Use `getText()` when your application needs the current document, for example
when a user presses Save. You can also change a range of text and select it from
Java, which is useful for inserting a template or navigating to a reported problem.
Here we start with a greeting, replace its second word and select the replacement:

```java
editor.setText("Hello there");
String text = editor.getText();
editor.replace(6, 11, "World");
editor.setSelection(new Selection(6, 11));
String selected = editor.getSelectedText();
```

Offsets count UTF-16 code units, like Java `String` indexes. End positions are
exclusive. A `Selection` stores its anchor and head, preserving its direction.
`getSelection()` reads the main selection. To work with multiple selections:

```java
editor.setSelections(java.util.List.of(new Selection(0, 5), new Selection(6, 11)), 1);
java.util.List<Selection> ranges = editor.getSelections();
int mainIndex = editor.getMainSelectionIndex();
```

The index identifies the main range in the supplied list. CodeMirror sorts ranges
and merges overlaps; read the normalized list and main index back afterward.

`applyEdits(List<TextEdit>)` applies a batch as one transaction and one undo step.
Ranges refer to the original document and must be ordered and non-overlapping.
`setText(...)` is an undoable replacement. Use `undo()`, `redo()`, `undoDepth()`
and `redoDepth()` to work with the history.

### Respond to changes

An update listener lets your application react while the user works. For example,
it can mark a form as modified or arrange for validation of the new text. Check
`documentChanged()` when you only care about content, because moving the selection
also produces updates.

```java
Subscription subscription = editor.onUpdate(update -> {
  if (update.documentChanged()) {
    String currentText = editor.getText();
    // Update application state for update.revision().
  }
});
```

Updates identify document and selection changes, the current selection and the
document revision. Subscriptions survive detach/reattach; close a subscription to
remove that listener permanently. `onUpdate` observes native document transactions
and selection changes, including attached `setValue` calls even when value-change
events are suppressed. Detached text changes have no native update to report.
Callbacks run
during a native view update: read state there, and schedule any editor mutation
or disposal after the callback returns, using GWT `Scheduler.get().scheduleDeferred(...)` or TeaVM
`org.teavm.jso.browser.Window.setTimeout(...)`.

### Configure editing and search

Choose a language to give the editor the syntax support appropriate to the
content being edited. The bundled configurations include Java, JavaScript,
TypeScript, JSON, HTML, CSS, Python and plain text. Light and One Dark themes are
bundled. Changing language, theme, tab size or wrapping preserves the document,
selection and history.

```java
editor.setTabSize(4);
editor.setLineWrapping(true);
editor.setReadOnly(true);
```

Read-only disables user edits; application code can still update the document.

Your application can drive search from its own controls, or open CodeMirror's
built-in search/replace panel. For example, this code sets a case-sensitive literal
query and moves to its next match:

```java
if (editor.setSearch("World", true, false)) {
  editor.findNext();
}
```

The third argument enables regular expressions. Invalid or empty queries return
`false` and leave the previous query intact. `findPrevious()` searches backwards.
`openSearchPanel()` opens the search/replace UI; `closeSearchPanel()` closes it.

### Commands and keyboard shortcuts

Use `execute(EditorCommand)` for folding, commenting, indentation, navigation,
selection, undo/redo and snippet-field navigation. Commands return whether they
handled the request and require attachment.

```java
editor.execute(EditorCommand.FOLD_ALL);
editor.execute(EditorCommand.UNFOLD_ALL);
editor.execute(EditorCommand.TOGGLE_COMMENT);
editor.execute(EditorCommand.DOCUMENT_END);
editor.setKeyBindings(java.util.List.of(
    new KeyBinding("Mod-Shift-l", EditorCommand.TOGGLE_COMMENT),
    new KeyBinding("Mod-s", () -> saveText(editor.getValue()))));
```

`EditorCommand` also includes `FOLD`, `UNFOLD`, `LINE_START`, `LINE_END`,
`DOCUMENT_START`, `SELECT_LINE`, `SELECT_ALL`, `INDENT_MORE`, `INDENT_LESS`,
`NEWLINE_AND_INDENT`, `DELETE_LINE`, `UNDO`, `REDO`, `NEXT_SNIPPET_FIELD` and
`PREVIOUS_SNIPPET_FIELD`. Folding and commenting depend on language support.

Key names use CodeMirror notation: `Mod` means Command on macOS and Control on
other platforms. Custom bindings override default shortcuts; Java actions consume
the key. `setKeyBindings(...)` replaces the complete custom list; an empty list
restores the defaults. Bindings can be configured before attachment and survive
reattachment.

### Supply completion results

A Java completion provider lets you offer suggestions from your application's
own vocabulary, such as template variables or configuration keys. CodeMirror
handles showing the suggestions and inserting the chosen text. Your provider
supplies the proposals and the document range they replace.

This small example offers a single Java statement at the current word:

```java
editor.setCompletionSource(context -> new CompletionResult(
    context.wordFrom(), context.position(),
    java.util.List.of(new Completion("println", "System.out.println()",
        Completion.Kind.FUNCTION, "Print to stdout"))));
editor.startCompletion();
```

A provider receives the document, cursor position, whether completion was
explicitly requested, and a suggested word boundary. It returns the replacement
range and plain-text proposals, or `null` for no result. Providers run
synchronously and should return promptly. The suggested boundary uses ASCII
word characters and `$`; supply your own range for other identifier rules.
`setCompletionSource(null)` restores the language's default completion source.

### Asynchronous completion and snippets

For suggestions from a service or delayed computation, install an
`AsyncCompletionSource`. It replaces the synchronous provider and returns an
optional cancellation subscription. This example uses a GWT `Timer`, which is
also provided by `gwt-user-compat` on TeaVM:

```java
editor.setAsyncCompletionSource((context, complete) -> {
  com.google.gwt.user.client.Timer timer = new com.google.gwt.user.client.Timer() {
    @Override public void run() {
      complete.accept(new CompletionResult(context.wordFrom(), context.position(),
          java.util.List.of(Completion.snippet("println",
              "System.out.println(${1:value});${0}", "Print statement",
              "Print a value. Tab moves between editable fields."))));
    }
  };
  timer.schedule(150);
  return timer::cancel;
});
```

Deliver at most one result; `complete.accept(null)` reports no suggestions. Handle
service errors in the provider and report no result when appropriate. Return
`null` if the work cannot be cancelled. Requests are cancelled on document edits,
provider replacement, completion abort or detachment; late results are ignored.
Completion ranges refer to the request's document snapshot. Each provider setter
replaces the other kind; setting either to `null` restores language defaults.

`Completion` accepts plain-text documentation in addition to its short detail.
`Completion.snippet(...)` uses CodeMirror placeholders such as `${1:name}`,
`${2:value}` and the final `${0}` cursor stop. Documentation is displayed literally,
with no HTML interpretation. A snippet can also be inserted directly:

```java
editor.insertSnippet("call(${1:name}, ${2:value})${0}", from, to);
editor.execute(EditorCommand.NEXT_SNIPPET_FIELD);
```

Tab and Shift-Tab navigate active fields. Escape leaves snippet mode. Inserting a
snippet is a document transaction and participates in undo history.

### Supply diagnostics

Diagnostics let your application show validation results beside the text they
refer to. Your own validator or service decides what is wrong and supplies a
message, severity and range; CodeMirror displays the result in the editor.

Validation can finish after the user has typed more text. Record the document
revision before starting analysis, then pass it back with the results so that
warnings for an older document are not applied to a newer one:

```java
int revision = editor.revision();
String textToAnalyze = editor.getText();
// Analyse this snapshot, then supply the results:
boolean applied = editor.setDiagnostics(revision, java.util.List.of(
    new Diagnostic(0, 5, Diagnostic.Severity.WARNING, "Example warning")));
```

The call returns `false` if the document has changed since analysis began.
Diagnostics contain a range, severity and plain-text message. Existing ranges
move with edits, but the application should recompute or clear results when
their meaning becomes stale. `clearDiagnostics()` removes them and
`diagnosticCount()` reports their number.

### Diagnostic fixes

Attach named fixes to a diagnostic. CodeMirror presents them with the diagnostic;
the callback receives its current range after intervening edits:

```java
editor.setDiagnostics(editor.revision(), java.util.List.of(
    new Diagnostic(0, 3, Diagnostic.Severity.WARNING, "Use the preferred name",
        java.util.List.of(new DiagnosticFix("Rename", (from, to) -> {
          editor.replace(from, to, "preferredName");
          editor.clearDiagnostics();
        })))));
```

`applyDiagnosticFix(diagnosticIndex, actionIndex)` also invokes a fix from Java.
Indices refer to the current diagnostics in document order and each diagnostic's
fix list; invalid indices or read-only state return `false`. Fixes can perform
application-specific edits. Recompute or clear diagnostics afterward as needed.

### Hover help, highlights, gutter markers and themes

These presentation APIs avoid constructing native extension objects:

```java
editor.setHoverSource((text, position) ->
    new HoverInfo(0, text.length(), "Help supplied by Java"));
editor.setHighlights(editor.revision(), java.util.List.of(
    new TextHighlight(0, 5, "#123456", "#ffe08a", true)));
editor.setGutterMarks(editor.revision(), java.util.List.of(
    new GutterMark(0, "●", "Breakpoint")));
editor.setCustomTheme(new EditorTheme(
    "#d6e6ff", "#16263e", "#ffe08a", "#345577", "#aac4e6", "#112037", true));
```

The hover provider is synchronous; return `null` where no help is available. Its
range must contain the queried position and fit the document. Hover text, marker
labels and titles are plain text. Set the hover source to `null` to disable it.

Highlights use nonempty UTF-16 ranges and optional foreground/background CSS
colors (empty strings inherit the editor colors), plus an underline flag. Markers
appear beside the line containing their UTF-16 position. Both setters replace
the existing collection and return `false` for a stale revision. Ranges and marker
positions map through edits. `clearHighlights()` and `clearGutterMarks()` remove
them; they are not retained when the widget is detached.

`EditorTheme` configures foreground, background, caret, selection, gutter foreground
and gutter background colors, followed by a dark-mode flag. This palette overlays
the base `Theme` and leaves syntax highlighting with the chosen language/base theme.
Set it to `null` to restore the base palette. Hover providers and palettes can be
configured before attachment and survive reattachment. Required tooltip, highlight
and gutter styles travel in the existing browser bundle.

### Remove the widget

The containing panel manages the widget's lifetime. Close subscriptions that your
application no longer needs and remove the widget from its parent:

```java
subscription.close();
editor.removeFromParent();
```

Removal disposes the native view automatically. The widget can be added again
later with its text and configuration retained. Call `requestMeasure()` after
showing a widget that was hidden without detaching it.

## Diff and merge

`CodeMirrorMergeWidget` compares an original baseline with a modified document
using the bundled `@codemirror/merge` package:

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

See [Diff and merge](docs/MERGE.md) for split/unified modes, the operation table,
navigation, accept/reject semantics and reattachment.

## Implemented scope

The typed API covers editing, multiple selections, history, search, completion,
diagnostics and fixes, hover help, highlights, gutter markers, themes and custom
key bindings. Custom syntax parsers, an LSP connection and collaborative editing
remain outside it; native extensions are available through `setExtensions(...)`
and `nativeView()`.

See [Implemented scope](docs/COMPATIBILITY.md) for the tested surface and the
boundary of the typed API.

## Build and quality

Build with JDK 21 and Maven 3.9+, with the matching Instanto TeaVM parent and
compiler artifacts installed:

```sh
mvn clean verify
mvn -Pproduction clean verify
```

See [Building and quality](docs/BUILDING.md) for browser setup, generated sites,
bundle regeneration and the SpotBugs/Sonar checks.

## Assets and licenses

The WebJar includes the script, a version/hash manifest and full third-party
license texts. `codemirror@6.0.2` supplies the basic setup; its component packages
have independent versions, including `@codemirror/view@6.43.15` and
`@codemirror/state@6.7.6`. The complete inventory is in the bundled manifest.

Original Java and bridge code: **MIT**. All 29 bundled browser packages declare
MIT; their original notices and full licenses are retained in the WebJar.
The showcase also distributes the TeaVM Apache-2.0 license. Preserve `LICENSE`,
`NOTICE`, and the bundled third-party texts when redistributing. Historical GWT
wrapper licensing is recorded for research only; none of those wrappers is a
runtime/build dependency. This is an independent integration, not an official
CodeMirror project. See [NOTICE](NOTICE).
