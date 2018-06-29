# Ignore config.h

https://stackoverflow.com/questions/24983762/git-ignore-local-file-changes/24983863

```bash
git update-index --assume-unchanged Game\Source\config.h
```

# Grobe Dateistruktur für Header
```c
#ifndef FRAMEWORK_H
#define FRAMEWORK_H

#endif
```