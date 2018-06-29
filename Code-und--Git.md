# Framework-Foo

Beispielcode:
```c
// Aktionen mit Großbuchstaben (zur klaren unterscheidung)
action Eselslerche()
{
    framework_setup(my, SUBSYSTEM_ESELSLERCHE); // im system registrieren und so kram
}

void eselslerche_init()
{
    ent_create("lerche.mdl", vector(0,0,0), Eselslerche);
}

void eselslerche_update()
{
    ENTITY * ptr;
    SUBSYSTEM_LOOP(ptr, SUBSYSTEM_ESELSLERCHE)
    {
        // alle eselslerchen drehen sich jetzt!
        ptr->pan += time_step;
    }
}
```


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