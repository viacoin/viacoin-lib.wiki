Acinq eclair Project
Let's create a project. We will export this project as artifact so that it can be used in other projects. This  will be pushed to GitHub. Here is the pom.xml of the project:
[https://github.com/viacoin/viacoin-lib/commit/c811aec2b6bfa22467e69fabd0d5c01edf72d8ea](https://github.com/viacoin/viacoin-lib/commit/c811aec2b6bfa22467e69fabd0d5c01edf72d8ea)

```
    <distributionManagement>
        <snapshotRepository>
            <id>internal</id>
            <url>file://${project.build.directory}/mvn-repo</url>
        </snapshotRepository>
    </distributionManagement>
```

In viacoin-lib to get the jar files etc, cd into the directory and use 
```mvn deploy -DskipTests```

Create an empty GitHub repository. Let's suppose its URL is https://github.com/viacoin/viacoin-lib-repo.git

Now clone this repository to your system:

>git clone https://github.com/viacoin/viacoin-lib-repo.git

Copy the folders generated under the mvn-repo folder (in the previous step), and then push it to the repository.

It should look something like this:

https://github.com/viacoin/viacoin-lib-repo/blob/master/fr/acinq/viacoin-lib_2.11/0.9.18-SNAPSHOT/viacoin-lib_2.11-0.9.18-20181015.145358-1-sources.jar

### Using the library

Can be declared in the pom.xml like

```
<repositories>
    <repository>
        <id>mvn-repo</id>
        <url>https://github.com/viacoin/viacoin-lib-repo/tree/master</url>
        <releases>
            <enabled>true</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```

or in Eclair in the pom.xml in the root dir

```
    <repositories>
        <repository>
            <id>sonatype snapshots</id>
            <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
        </repository>
        
        <repository>
            <id>fr.acinq</id>
            <url>https://github.com/viacoin/viacoin-lib-repo/tree/master</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
```

[https://dzone.com/articles/using-github-as-maven-repository](https://dzone.com/articles/using-github-as-maven-repository)