The parboiled distribution is split into three artifacts:

- `parboiled-core`: The basic parsing engine
- `parboiled-java`: The Java DSL and supporting parser extension code
- `parboiled-scala`: The Scala DSL

All parboiled artifacts are available from maven central (after having been synced up from [sonatype releases](https://oss.sonatype.org/content/repositories/releases)).

## parboiled-java

Apart from `parboiled-core` _parboiled for Java_ only depends on:

- `asm-4.0.jar`
- `asm-analysis-4.0.jar`
- `asm-tree-4.0.jar`
- `asm-util-4.0.jar`

If you want to keep things simple you can also supply the ASM dependency with just the `asm-all-4.0.jar`.

For maven the respective snippet would look like this:

    <dependency>
      <groupId>org.parboiled</groupId>
      <artifactId>parboiled-java</artifactId>
      <version>1.1.7</version>
    </dependency>


## parboiled-scala

_parboiled for Scala_ only depends on `parboiled-core`.
For SBT the respective snippets look like this:

Scala 2.9.2 or (Scala 2.10.x and SBT 0.12.x):

    libraryDependencies += "org.parboiled" %% "parboiled-scala" % "1.1.5"

Scala 2.10.x and SBT 0.11.x:

    libraryDependencies += "org.parboiled" % "parboiled-scala_2.10" % "1.1.5"
