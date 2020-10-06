TODO: It would be nice to automate this as much as possible

### in case of: gpg: signing failed: Inappropriate ioctl for device
Run this or event better put it in ~/.bashrc
```
export GPG_TTY="$( tty )"
```
## Release for Scala 2.12
### Prepare release
```
mvn release:prepare -DpushChanges=false

```
This will create a release tags and two commits and also release.properties that you can check before next step.

### Release
```
mvn release:perform -DlocalCheckout=true -Ppublic
```
This will push the artefacts to nexus repository where they can be released to public.

- As a last step you should push the commits created by the release.

## Release for Scala 2.11
Start from the same commit as in Release for Scala 2.12. And create branch there just for this. It can be deleted afterwards.

First change the Scala version to 2.11 in pom.xml.
```
<artifactId>abris_2.11</artifactId>

<scala.version>${scala_2.11.version}</scala.version>
<scala.compat.version>2.11</scala.compat.version>
```

Now you can prepare and release the same way as before.

Do not push this time, the release commit are already in github no need to have them twice.
