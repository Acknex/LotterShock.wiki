## Zu lange Funktionsnamen:
```c
// Ist zu lang und kann nicht von einem WMB-Level assigned werden:
action environ_engine_terminal();
```

## Winkelberechnungen:
mit ang() und anschließender Differenzberechnung baut man sich diverse "deadlocks ein". daher am besten ang_diff() verwenden. Der aus ang_diff resultierende Winkel ist noch nicht normalisiert, benötigt dann also ein ang().