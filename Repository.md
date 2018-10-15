Acinq eclair Project
Let's create a project. We will export this project as artifact so that it can be used in other projects. This artifact will be pushed to GitHub. Here is the pom.xml of the project:
[https://github.com/viacoin/viacoin-lib/commit/c811aec2b6bfa22467e69fabd0d5c01edf72d8ea](https://github.com/viacoin/viacoin-lib/commit/c811aec2b6bfa22467e69fabd0d5c01edf72d8ea)

```
    <distributionManagement>
        <snapshotRepository>
            <id>internal</id>
            <url>file://${project.build.directory}/mvn-repo</url>
        </snapshotRepository>
    </distributionManagement>
```

Let's create an empty GitHub repository. Let's suppose its URL is https://github.com/viacoin/viacoin-lib-repo.git

Now clone this repository to your system:

>git clone https://github.com/viacoin/viacoin-lib-repo.git
Copy the artifact generated under the mvn-repo folder (in the previous step), and then push it to the repository.

It should look something like this:


[https://dzone.com/articles/using-github-as-maven-repository](https://dzone.com/articles/using-github-as-maven-repository)