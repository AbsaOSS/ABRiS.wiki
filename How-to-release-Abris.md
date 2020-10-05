### in case of: gpg: signing failed: Inappropriate ioctl for device
Run this or event better put it in ~/.bashrc
```
export GPG_TTY="$( tty )"
```

### Prepare release
```
mvn release:prepare -Ppublic
```
### Release
```
mvn release:perform 
```


TODO: It would be nice to automate this as much as possible