# Building and quality

## Build

To build the library from source, use JDK 21 and Maven 3.9+, with the matching
Instanto TeaVM parent and compiler artifacts installed. Verification compiles the
Java API for both targets and exercises it in real browsers. With the project's
Playwright browsers available, run the standard build and then the optimized
TeaVM build:

```sh
mvn clean verify
mvn -Pproduction clean verify
```

`mvn install` also installs the alpha artifacts into your local Maven repository.
The TeaVM site is written to `codemirror-showcase/target/site`; the GWT browser
contract page is in `codemirror-gwt-tests/target/site`. Both compilers and both
browser engines are exercised by the build.
[The build workflow](../.github/workflows/build.yml) records browser installation
and verification for both compiler targets.

The prebuilt editor bundle is committed to this repository and included in the
WebJar. If you change the browser integration or its bundled dependencies, use
Node 22+ and run `npm ci && npm run build` to regenerate it.
`npm run check:assets` checks that the committed bundle can be reproduced.

## Quality

SpotBugs runs on every build. High-priority findings fail the build, and all findings are published to [code scanning](https://github.com/instanto-io/codemirror-java/security/code-scanning). SonarQube analysis runs on `main` against the organisation's private instance; maintainers see the gate, coverage and issue counts in the workflow summary. The Sonar quality gate is advisory, so a snapshot still publishes when only that gate fails.

See [Actions](https://github.com/instanto-io/codemirror-java/actions) for the latest verification and quality summary.
