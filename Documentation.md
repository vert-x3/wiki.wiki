## Vert.x 3 documentation

### Vert.x 3 developer documentation

The developer manual and the api documentation (Javadoc, JSDoc, etc...). The documentation content uses the _Asciidoc_ format.

#### Toolchain

Vert.x 3 developer documentation combines several tools used in a toolchain to produce the developer manual and the api documentation:

- [Asciidoctor](http://asciidoctor.org) : a text processor transforming Asciidoc content to HTML5, DocBook & more
- [Docgen](https://github.com/vert-x3/docgen) : a Vert.x 3 project extracting Asciidoc content from Java source files
- Api docs : tools for creating Api reference documentation from Java source files such as Javadoc, JSDoc, etc... 

#### Maven integration

The toolchain is integrated as part of the Maven builds.

##### Compilation phase

The Docgen tool is an annotation processor and so requires to compile the project sources or run the _maven-processor-plugin_ plugin to generate the Asciidoc files from the Java sources. The compilation overhead is very small and therefore is always enabled, allowing to detect errors (like the documentation pointing to a non existing api element) and also preview the documentation (using the Chrome [Asciidoctor.js](https://chrome.google.com/webstore/detail/asciidoctorjs-live-previe/iaalpfgpbocpdfblpnhhgllgbdbchmia) plugin).

##### Site phase

The site phase generates the full developer documentation. The Api docs tool (_maven-javadoc-plugin_) and the Asciidoc transformation (_asciidoctor-maven-plugin_ plugin) are executed during this phase.

#### On demand generation

It is also possible to trigger the plugins directly:

- generate the Asciidoc sources: `mvn processor:process`
- transform the Asciidoc sources: `mvn asciidoctor:process-asciidoc`
- generate the Api docs: `mvn javadoc:javadoc`
