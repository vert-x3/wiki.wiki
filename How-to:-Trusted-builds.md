A `Trusted build` is a build where all dependency cryptographic signatures have been verified to be exactly the same as stored in the central maven repository. This verification tells you that the local cached bits have not been tampered and are exactly the same as the central repository.

## Why?

When building an application (with maven for example) a local cache of libraries is created in the build host. Having this cache speeds up the build and development process but opens an [attack vector](http://www.ontoillogical.com/blog/2014/07/28/how-to-take-over-any-java-developer/) for malicious 3rd party entities.

Even though it is now common to use SSL to prevent [MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) attacks [SSL can be broken](https://crypto.stanford.edu/ssl-mitm/) and modified jars can be used instead. In order to secure this one must verify the signature of the artifact generated at build time by the trusted project owner.

## How?

Verify the build signatures can be a simple step if you are using a build tool such as [Apache Maven](https://maven.apache.org/), however the verification can be also performed manually using just [GnuPG](https://gnupg.org/).

A manual verification with GnuPG is well described [here](http://branchandbound.net/blog/security/2012/08/verify-dependencies-using-pgp/). If you prefer to automate or integrate it with `Maven` as your build system, all you need is to add another plugin to your `pom.xml`, an example follows:

```xml
<project>
  ...
  <build>
    <!-- To define the plugin version in your parent POM -->
    <pluginManagement>
      <plugins>
        <plugin>
          <groupId>com.github.s4u.plugins</groupId>
          <artifactId>pgpverify-maven-plugin</artifactId>
          <version>1.1.0</version>
        </plugin>
        ...
      </plugins>
    </pluginManagement>

    <!-- To use the plugin goals in your POM or parent POM -->
    <plugins>
      <plugin>
        <groupId>com.github.s4u.plugins</groupId>
        <artifactId>pgpverify-maven-plugin</artifactId>
        <executions>
            <execution>
                <goals>
                    <goal>check</goal>
                </goals>
            </execution>
         </executions>
      </plugin>
      ...
    </plugins>
  </build>
  ...
</project>
```

This configuration will always verify your builds.

If for some reason you prefer not to check on every build you can remove the plugin section and just execute the following command:

```
mvn com.github.s4u.plugins:pgpverify-maven-plugin:check
```

A typical output for this would be:

```
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building dummy-test 0.0.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- pgpverify-maven-plugin:1.1.0:check (default-cli) @ dummy-test ---
Downloading: https://repo.maven.apache.org/maven2/org/mvel/mvel2/2.2.8.Final/mvel2-2.2.8.Final.jar.asc
[WARNING] No signature for org.mvel:mvel2:jar:2.2.8.Final
Downloading: https://repo.maven.apache.org/maven2/org/mvel/mvel2/2.2.8.Final/mvel2-2.2.8.Final.pom.asc
[WARNING] No signature for org.mvel:mvel2:pom:2.2.8.Final
[INFO] io.netty:netty-buffer:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-resolver-dns:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-core:pom:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] com.hazelcast:hazelcast:pom:3.6.3 PGP Signature OK
       KeyId: 0x860675EEBAC22464 UserIds: [Hazelcast (Hazelcast deploy key) <deploy@hazelcast.com>]
[INFO] io.netty:netty-common:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-common:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] com.hazelcast:hazelcast:jar:3.6.3 PGP Signature OK
       KeyId: 0x860675EEBAC22464 UserIds: [Hazelcast (Hazelcast deploy key) <deploy@hazelcast.com>]
[INFO] io.netty:netty-buffer:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-codec-http:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] com.fasterxml.jackson.core:jackson-databind:jar:2.7.4 PGP Signature OK
       KeyId: 0x9CD8549ACF9BD0CE UserIds: [Tatu Saloranta (Home mac 2013/7) <tatu.saloranta@iki.fi>]
[INFO] io.netty:netty-resolver-dns:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-codec:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-codegen:pom:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] com.fasterxml.jackson.core:jackson-core:jar:2.7.4 PGP Signature OK
       KeyId: 0x9CD8549ACF9BD0CE UserIds: [Tatu Saloranta (Home mac 2013/7) <tatu.saloranta@iki.fi>]
[INFO] io.netty:netty-codec-http:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-auth-common:jar:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] com.fasterxml.jackson.core:jackson-core:pom:2.7.4 PGP Signature OK
       KeyId: 0x9CD8549ACF9BD0CE UserIds: [Tatu Saloranta (Home mac 2013/7) <tatu.saloranta@iki.fi>]
[INFO] io.vertx:vertx-codegen:jar:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.netty:netty-transport:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-hazelcast:jar:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.netty:netty-transport:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-core:jar:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.vertx:vertx-auth-common:pom:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.vertx:vertx-service-proxy:pom:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] com.fasterxml.jackson.core:jackson-annotations:jar:2.7.0 PGP Signature OK
       KeyId: 0x9CD8549ACF9BD0CE UserIds: [Tatu Saloranta (Home mac 2013/7) <tatu.saloranta@iki.fi>]
[INFO] io.netty:netty-codec-dns:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-hazelcast:pom:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.netty:netty-handler:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-codec-dns:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-codec:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-web:jar:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.netty:netty-handler-proxy:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-codec-socks:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] com.fasterxml.jackson.core:jackson-databind:pom:2.7.4 PGP Signature OK
       KeyId: 0x9CD8549ACF9BD0CE UserIds: [Tatu Saloranta (Home mac 2013/7) <tatu.saloranta@iki.fi>]
[INFO] io.netty:netty-codec-http2:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-lang-js:pom:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.netty:netty-resolver:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-codec-http2:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-handler-proxy:jar:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-handler:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-lang-js:jar:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] com.fasterxml.jackson.core:jackson-annotations:pom:2.7.0 PGP Signature OK
       KeyId: 0x9CD8549ACF9BD0CE UserIds: [Tatu Saloranta (Home mac 2013/7) <tatu.saloranta@iki.fi>]
[INFO] io.vertx:vertx-service-proxy:jar:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] io.netty:netty-resolver:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.netty:netty-codec-socks:pom:4.1.8.Final PGP Signature OK
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
[INFO] io.vertx:vertx-web:pom:3.4.1 PGP Signature OK
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 2.666 s
[INFO] Finished at: 2017-07-13T09:17:11+02:00
[INFO] Final Memory: 14M/187M
[INFO] ------------------------------------------------------------------------
```

As you can see one should be careful with `MVEL` since there are no signatures upstream so we can't say anything about it, and all other dependencies are exactly the same as the ones from the central repository.

It is important to note that one should assert that the keys used are valid since an attacker that would replace the artifacts could also sign the evil ones but in this case with a different signature. 

If you're on a *NIX environment a couple of shell commands can help you with that:

```
mvn com.github.s4u.plugins:pgpverify-maven-plugin:check | grep KeyId | sort | uniq
```

And this outputs:

```
       KeyId: 0x56ACA74D46000BF UserIds: [Norman Maurer <norman@apache.org>]
       KeyId: 0x860675EEBAC22464 UserIds: [Hazelcast (Hazelcast deploy key) <deploy@hazelcast.com>]
       KeyId: 0x9CD8549ACF9BD0CE UserIds: [Tatu Saloranta (Home mac 2013/7) <tatu.saloranta@iki.fi>]
       KeyId: 0x9F9358A769793D09 UserIds: [Julien Viet (CODE SIGNING KEY) <julien@julienviet.com>]
```

All you need to do now is check if you trust these keys or not.

Please **REMEMBER** do not use the previously command directly since you would miss like in this case the cases where keys are missing, in other words, carefully examine the output otherwise you will not spot important info like:

```
Downloading: https://repo.maven.apache.org/maven2/org/mvel/mvel2/2.2.8.Final/mvel2-2.2.8.Final.jar.asc
[WARNING] No signature for org.mvel:mvel2:jar:2.2.8.Final
Downloading: https://repo.maven.apache.org/maven2/org/mvel/mvel2/2.2.8.Final/mvel2-2.2.8.Final.pom.asc
[WARNING] No signature for org.mvel:mvel2:pom:2.2.8.Final
```
