# Browser assets

Adding the Maven dependency gives your Java code access to the editor API. The
browser also needs the JavaScript that implements CodeMirror. We ship that code
as a prebuilt bundle inside `codemirror-webjar`, together with its language
support, themes and license notices.

There are two parts to making that bundle available. During the build, its files
are copied from the JAR into the website you will deploy. This is what we mean by
*asset staging*. When someone opens the application, `CodeMirrorResources` loads
the bundle from that website and tells your Java code when it is ready. Staging
prepares the files; loading makes them available in the current browser page.

## Automatic asset staging

For an application that produces a static website folder, the shared
`stage-assets` Maven goal performs the copying. It reads the asset description
included in the WebJar, so your build does not need to name and unpack each file
individually. It works with either the GWT or TeaVM library artifact.

Add the following plugin under `<build><plugins>` in your application POM. This
example uses `target/site` as the folder that will contain the website. Set
`outputDirectory` to the folder where your own build collects its host page and
compiled application JavaScript.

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

When you run `mvn package`, this goal copies the editor script, version manifest
and license notices into that folder. If your build also places `index.html`
and its compiled application there, the resulting layout includes:

```text
target/site/
  index.html
  ...compiled application files...
  webjars/codemirror-teavm/0.1.0/
    codemirror-teavm.js
    manifest.json
    THIRD-PARTY-LICENSES.txt
```

Deploy the website folder with these files together. The staging goal supplies
the library assets; your application's build still supplies its HTML, application
JavaScript and page styling. Both compiler examples in this repository use this
arrangement and exercise it in their browser tests.

The WebJar records its source and destination paths in
`META-INF/teavm-assets.properties`. The shared plugin uses that description to
preserve the layout expected by the loader. Its
[documentation](https://github.com/instanto-io/teavm-compat/tree/main/gwt-resources-compat-maven-plugin)
explains how the same mechanism handles other libraries' CSS, fonts and images.
If your web server already serves WebJar resources directly, you can use that
facility instead of copying them into a static output folder.

## Load the editor when your screen needs it

Once the files are served by your website, call
`CodeMirrorResources.whenReady(ready, failed)` before attaching a
`CodeMirrorWidget` or `CodeMirrorMergeWidget`. The loader downloads the bundle and checks that
it provides the supported editor API. It then calls `ready`, where your code can
create and configure the editor, or `failed`, where it can explain the problem
to the user and offer a retry.

The default script URL is
`webjars/codemirror-teavm/0.1.0/codemirror-teavm.js`, relative to the host page.
That is why the staged layout above works with a page at the site's root. If
your page is in a different directory, or your server exposes assets at another
location, call `CodeMirrorResources.setScriptUrl(...)` with the URL it serves
before the first load. For example, a site served from `/my-app/` can use:

```java
CodeMirrorResources.setScriptUrl(
    "/my-app/webjars/codemirror-teavm/0.1.0/codemirror-teavm.js");
```

Several screens can request the resources at once: their requests share one
download. Callbacks run asynchronously, including when the bundle is already
available. A later call can retry a failed load. `CodeMirrorResources.isAvailable()` lets you
check availability without starting a download.

## Give the editor space in your layout

CodeMirror supplies its editor, theme, search, completion and diagnostic styles
when an editor is created. The binding also provides the styles that make the
editor fill its container and scroll within it. The bundled setup therefore
loads through the Java loader without a separate editor stylesheet in your page.

Your application chooses the size and position of the container. Set its height
in your page styling, or use `CodeMirrorWidget.setSize(...)` when working with
widgets. This lets the editor fit into your existing form or panel layout while
CodeMirror handles the contents of the editing area.
