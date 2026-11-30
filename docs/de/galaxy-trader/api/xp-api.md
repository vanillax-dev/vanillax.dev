---
title: "XP-API für Add-on-Mods"
lang: de
original_id: 87
translation_id: 86
exported: 2026-11-24
---

Seit Version 1.0.5 kann ein anderer Mod seinen Piloten GalaxyTrader-EP, Stufen und Ränge geben. Das Schiff braucht dafür keinen GalaxyTrader-Befehl.

## Was GalaxyTrader macht

Ihr Mod registriert den Piloten. Ihr Mod sendet die EP. GalaxyTrader berechnet das Ergebnis.

GalaxyTrader wendet diese Regeln an:

- Den EP-Multiplikator des Spielers
- Die Stufengrenze
- Die Fertigkeitswerte
- Die Meldung bei einem Stufenaufstieg
- Den Kommandantenbonus

GalaxyTrader gibt dem Schiff keine Befehle. GalaxyTrader ändert den Schiffsnamen nicht. GalaxyTrader setzt kein (T:n)-Kennzeichen. Der Pilotenaustausch verschiebt diese Piloten nicht. Die Handelsakademie trainiert diese Piloten nicht.

Lesen Sie `global.$GT_API_Version`, bevor Sie ein Signal senden. Der Wert muss 2 sein. Wenn der Wert fehlt, ist GalaxyTrader nicht verfügbar.

Senden Sie jedes Signal an `player.galaxy`. `param` ist der Signalname. `param2` ist eine Tabelle. `$Source` ist die Kennung Ihres Mods. Verwenden Sie in jedem Aufruf dieselbe `$Source`. `$Source` darf nicht leer sein.

```
<signal_objects object="player.galaxy" param="'GT_API_AddPilotXP'" param2="table[$Pilot = $pilot, $Amount = 50, $Source = 'my_addon']"/>
```

Verwenden Sie diese Bedingung, um ein Signal zu empfangen:

```
<event_object_signalled object="player.galaxy" param="'GT_API_PilotLevelUp'"/>
```

Die Stufen und die Ränge sind dieselben wie im [XP-Fortschrittssystem](../features/xp-progression-system.md). Wenn der Spieler **Nur Vanilla-EP** einschaltet, lehnt GalaxyTrader neue EP und abgeschlossenes Training ab.

## Signale, die Sie senden

### GT_API_RegisterPilot

Dieses Signal macht den Piloten zu einem Zusatz-Piloten. Der Pilot muss dem Spieler gehören. Der Pilot muss der Pilot des Schiffs sein.

Wenn GalaxyTrader den Piloten schon kennt, behält der Pilot die EP und die Stufe. Sie können dieselbe `$Source` erneut registrieren, um den Trainingsmodus zu ändern.

GalaxyTrader lehnt den Aufruf ab, wenn das Schiff schon einen GalaxyTrader-Befehl hat. GalaxyTrader lehnt den Aufruf auch ab, wenn das Schiff Nachahmen unter einem GalaxyTrader-Kommandanten verwendet.

| Feld | Pflicht | Bedeutung |
|---|---|---|
| $Pilot | Ja | Der Pilot. |
| $Source | Ja | Die Kennung Ihres Mods. |
| $Ship | Nein | Das Schiff des Piloten. Wenn Sie dieses Feld weglassen, verwendet GalaxyTrader das Schiff, das der Pilot fliegt. |
| $TrainingMode | Nein | `none` oder `external`. Wenn Sie dieses Feld weglassen, ist der Modus `none`. |

### GT_API_UnregisterPilot

Dieses Signal gibt den Piloten an GalaxyTrader zurück. Die EP und die Stufe bleiben gleich. `$Source` muss der Mod sein, der den Piloten registriert hat. `$Pilot` ist ein Pflichtfeld.

### GT_API_AddPilotXP

Dieses Signal gibt EP an einen Piloten, den GalaxyTrader kennt. Der Pilot kann ein Zusatz-Pilot oder ein GalaxyTrader-Pilot sein. Registrieren Sie den Piloten, bevor Sie EP senden. GalaxyTrader lehnt einen unbekannten Piloten ab.

`$Amount` muss von 1 bis 1000000 sein. Dieser Wert ist die Menge vor dem EP-Multiplikator des Spielers. `$Pilot` und `$Source` sind Pflichtfelder. `$Ship` ist optional. Wenn Sie `$Ship` weglassen, verwendet GalaxyTrader das Schiff aus dem Piloteneintrag.

### GT_API_CompleteTraining

Senden Sie dieses Signal, wenn Ihr Mod das Training abschließt, das GalaxyTrader angefordert hat. Der Pilot muss Ihr Pilot sein. Der Trainingsmodus muss `external` sein. Der Pilot muss bei `$Level` blockiert sein.

`$Level` muss die `$RequiredLevel` aus `GT_API_TrainingNeeded` sein. Der erlaubte Bereich ist 2 bis 15. GalaxyTrader erhöht dann die Stufe. GalaxyTrader gibt auch die EP zurück, die es während der Sperre gehalten hat.

`$Pilot`, `$Source` und `$Level` sind Pflichtfelder. `$Ship` ist optional.

## Signale, die GalaxyTrader sendet

### GT_API_PilotXPGained

GalaxyTrader sendet dieses Signal für jeden GalaxyTrader-Piloten und jeden Zusatz-Piloten, wenn sich der EP-Wert ändert. GalaxyTrader sendet dieses Signal nicht, wenn die Vergabe blockiert ist. GalaxyTrader sendet dieses Signal nicht, wenn der Pilot schon an der Stufengrenze ist.

| Feld | Bedeutung |
|---|---|
| $Pilot | Der Pilot. |
| $Ship | Das Schiff, das die EP verdient hat. |
| $Amount | Die EP, die GalaxyTrader addiert hat, nach dem Multiplikator und der Stufengrenze. |
| $TotalXP | Die EP des Piloten nach der Vergabe. |
| $Level | Die GalaxyTrader-Stufe des Piloten nach der Vergabe. |
| $Activity | `trade`, `mining`, `ware_exchange`, `commander_bonus` oder `api`. |
| $Source | Die Kennung Ihres Mods, wenn `$Activity` den Wert `api` hat. Sonst ist der Wert `gt`. |
| $External | Wahr, wenn der Pilot ein Zusatz-Pilot ist. |

### GT_API_PilotLevelUp

GalaxyTrader sendet dieses Signal, wenn die GalaxyTrader-Stufe steigt. Die Ursache kann EP oder abgeschlossenes Training sein.

Die Felder sind `$Pilot`, `$Ship`, `$OldLevel`, `$NewLevel`, `$External` und `$Source`. `$Source` ist die Kennung Ihres Mods oder `gt`.

### GT_API_TrainingNeeded

GalaxyTrader sendet dieses Signal, wenn Ihr Pilot im Modus `external` eine Trainingsstufe erreicht. GalaxyTrader schickt das Schiff nicht zu einer Trainingsstation. GalaxyTrader zeigt keine Trainingsmeldung.

Die Felder sind `$Pilot`, `$Ship`, `$RequiredLevel`, `$CurrentLevel`, `$BlockedXP`, `$TotalXP` und `$Source`. `$CurrentLevel` ist die Stufe, die der Pilot behält, bis Sie das Training abschließen. `$BlockedXP` ist die EP, die GalaxyTrader hält. GalaxyTrader gibt diese EP zurück, wenn Sie das Training abschließen.

### GT_API_PilotReleased

GalaxyTrader sendet dieses Signal, wenn der Spieler dem Schiff einen GalaxyTrader-Befehl gibt. Das gilt auch für Nachahmen unter einem GalaxyTrader-Kommandanten. GalaxyTrader steuert dann den Piloten und behält die EP.

`$Reason` ist `gt_order`. `$Source` ist der Mod, der den Piloten registriert hat. Die anderen Felder sind `$Pilot` und `$Ship`.

### GT_API_PilotXPRejected

GalaxyTrader sendet dieses Signal, wenn es eines Ihrer Signale ablehnt. `$Request` ist der Name dieses Signals. `$Pilot` ist null, wenn die Tabelle keinen Piloten enthält. `$Reason` hat einen dieser Werte:

| Grund | Bedeutung |
|---|---|
| bad_payload | param2 ist keine Tabelle, oder ein Pflichtfeld fehlt oder ist ungültig. Das gilt auch für ein fehlendes Schiff, einen Piloten, der nicht der Pilot des Schiffs ist, ein Schiff, das dem Spieler nicht gehört, einen unbekannten Trainingsmodus, einen `$Amount`-Wert außerhalb von 1 bis 1000000 oder einen `$Level`-Wert außerhalb von 2 bis 15. |
| not_player_owned | Der Pilot gehört nicht dem Spieler. |
| already_native | Nur RegisterPilot. Das Schiff hat schon einen GalaxyTrader-Befehl. |
| not_external_owner | Ein anderer Mod besitzt den Piloten. Oder UnregisterPilot oder CompleteTraining kam nicht von dem Mod, der den Piloten registriert hat. |
| not_registered | Der Pilot hat keinen GalaxyTrader-Eintrag. |
| not_blocked | Nur CompleteTraining. Der Trainingsmodus ist nicht `external`, oder der Pilot ist auf dieser Stufe nicht blockiert. |
| vanilla_xp_only | Der Spieler verwendet nur Vanilla-EP. Dieser Grund gilt für AddPilotXP und CompleteTraining. |

## Trainingsmodi

`none` ist der Standard. Der Pilot kann die Stufe erhöhen. Der Pilot braucht kein Training.

`external` hält den Piloten an denselben Trainingsstufen an wie einen GalaxyTrader-Piloten. GalaxyTrader macht das Training nicht. Sie erhalten `GT_API_TrainingNeeded`. Sie antworten mit `GT_API_CompleteTraining`.

## Grenzen

- Wenn das Training abgeschlossen ist, gibt GalaxyTrader die gehaltene EP zurück. Diese Rückgabe sendet kein `GT_API_PilotXPGained`. Die nächste EP-Vergabe oder das Aufstiegssignal zeigt die neue Summe.
- Eine Stufenänderung durch einen Cheat, einen Einstellungsabgleich oder die Handelsakademie sendet kein `GT_API_PilotLevelUp`.
