The parboiled distribution is split into three artifacts:

- `parboiled-core`: The basic parsing engine
- `parboiled-java`: The Java DSL and supporting parser extension code
- `parboiled-scala`: The Scala DSL

All parboiled artifacts are available from maven central (after having been synced up from [sonatype releases](https://oss.sonatype.org/content/repositories/releases)).

## parboiled-java

Apart from `parboiled-core` _parboiled for Java_ only depends on:

- `asm-5.2.jar`
- `asm-analysis-5.2.jar`
- `asm-tree-5.2.jar`
- `asm-util-5.2.jar`

If you want to keep things simple you can also supply the ASM dependency with just the `asm-all-5.2.jar`.

For maven the respective snippet would look like this:

    <dependency>
      <groupId>org.parboiled</groupId>
      <artifactId>parboiled-java</artifactId>
      <version>1.4.1</version>
    </dependency>


## parboiled-scala

_parboiled for Scala_ only depends on `parboiled-core`.
For SBT the respective snippets look like this:

    libraryDependencies += "org.parboiled" %% "parboiled-scala" % "1.4.1"

Note that Scala 3 is not supported as of this writing.
