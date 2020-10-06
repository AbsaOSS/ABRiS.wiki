## Building version for scala 2.12

The scala 2.12 is used by default so nothing special needs to be done 

```mvn clean package```

## Building version for scala 2.11

change pom.xml to desired version:
```
<artifactId>abris_2.11</artifactId>
```

```mvn clean package -P scala-2.11```

Once you are finished delete all changes:

```git reset --hard``` 