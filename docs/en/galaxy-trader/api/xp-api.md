---
title: "XP API for Add-on Mods"
lang: en
original_id: 86
translation_id: 87
exported: 2026-11-24
---

Other mods can let their own pilots earn Galaxy Trader XP, levels and ranks without putting
the ship on a GT order:

1. Your mod registers a pilot.
2. It sends XP.
3. It listens for GT's level-ups.

GT does the XP maths, the levels and the skill updates. The levels and ranks are the same as
in [XP Progression](../features/xp-progression-system.md). The API has been in Galaxy Trader
since version 1.0.5 and lives in `md/gt_api.xml`.

## Checking the version

`global.$GT_API_Version` tells you whether the API is there:

| Value | Meaning |
|---|---|
| not set | GT is missing or too old |
| `2` | every signal on this page; GT_API_GetPilotInfo is missing |
| `3` | everything on this page, including GT_API_GetPilotInfo |

`global.$GT_API_Version` goes up when features are added; existing signals keep working.

GT sets the value when a game starts and when a save loads. Test with
`@global.$GT_API_Version ge N` before you use a feature.

## How signals work

Every signal goes to `player.galaxy`. `param` is the signal name and `param2` is a table:

```xml
<signal_objects object="player.galaxy" param="'GT_API_AddPilotXP'" param2="table[...]"/>
```

Listen for GT's signals like this:

```xml
<event_object_signalled object="player.galaxy" param="'GT_API_PilotLevelUp'"/>
```

`$Source` is your mod's id, which can be any non-empty string. Use the same one in every call.
GT reads every payload key with `@` and checks it. A bad request is never an error: GT
answers it with `GT_API_PilotXPRejected`.

## Signals you send

### GT_API_RegisterPilot

Makes a pilot an add-on ("external") GT pilot.

| Key | Type | Required | Meaning |
|---|---|---|---|
| `$Pilot` | entity | yes | The pilot. It must be player-owned and seated as pilot of `$Ship`. |
| `$Source` | string | yes | Your mod's id. |
| `$Ship` | ship | no | The pilot's ship, which must be player-owned. Default: the ship the pilot flies. |
| `$TrainingMode` | string | no | `'none'` (default) or `'external'`; see [Rules](#rules). |

If GT already knows the pilot (for example it is paused because its ship is no longer on a GT
order), the pilot keeps its XP and level. The same `$Source` can register a pilot again to
change its `$TrainingMode`.

GT rejects the registration with `already_native` when it already runs the ship; see
[When GT runs a ship](#when-gt-runs-a-ship).

### GT_API_UnregisterPilot

Gives the pilot back to GT. Its XP and level stay.

| Key | Type | Required | Meaning |
|---|---|---|---|
| `$Pilot` | entity | yes | The pilot. |
| `$Source` | string | yes | Must be the mod that registered it. |

### GT_API_AddPilotXP

Awards XP.

| Key | Type | Required | Meaning |
|---|---|---|---|
| `$Pilot` | entity | yes | Any pilot GT knows: yours or a native GT pilot. |
| `$Amount` | number | yes | From 1 to 1000000, before the player's XP multiplier. Converted to an integer, so fractions are dropped. |
| `$Source` | string | yes | Your mod's id. |
| `$Ship` | ship | no | Default: the pilot's ship as GT recorded it. |

GT applies the player's XP multiplier (50-200%) and always awards at least 1 XP. After that,
GT's normal XP rules apply: vanilla-only mode, the level cap, the training gate and the
commander bonus.

### GT_API_CompleteTraining

Tells GT that your mod finished the training GT asked for.

| Key | Type | Required | Meaning |
|---|---|---|---|
| `$Pilot` | entity | yes | Your pilot, in TrainingMode `'external'`. |
| `$Source` | string | yes | Must be the mod that registered it. |
| `$Level` | number | yes | The level GT blocked at: the `$RequiredLevel` from `GT_API_TrainingNeeded`. From 2 to 15. |
| `$Ship` | ship | no | Default: the pilot's ship as GT recorded it. |

GT raises the level and gives back the XP it held during the block, as after its own
training.

## Signals GT sends

### GT_API_PilotXPGained

GT sends this after every XP award that actually changed XP, for every GT pilot, native and
add-on. It sends nothing for blocked or capped awards.

| Key | Type | Meaning |
|---|---|---|
| `$Pilot` | entity | The pilot. |
| `$Ship` | ship | The ship that earned it. |
| `$Amount` | number | XP actually added, after the multiplier and the level cap. |
| `$TotalXP` | number | The pilot's XP now. |
| `$Level` | number | The pilot's GT level now. |
| `$Activity` | string | `'trade'`, `'mining'`, `'ware_exchange'`, `'commander_bonus'` or `'api'`. |
| `$Source` | string | The `$Source` of an `'api'` award, otherwise `'gt'`. |
| `$External` | bool | `true` for add-on pilots. |

### GT_API_PilotLevelUp

GT sends this when a pilot's GT level goes up, from XP or from finished training.

| Key | Type | Meaning |
|---|---|---|
| `$Pilot` | entity | The pilot. |
| `$Ship` | ship | The pilot's ship. |
| `$OldLevel` | number | The level before. |
| `$NewLevel` | number | The level now. |
| `$External` | bool | `true` for add-on pilots. |
| `$Source` | string | The owning mod's id for add-on pilots, otherwise `'gt'`. |

### GT_API_TrainingNeeded

GT sends this when your pilot, in TrainingMode `'external'`, reaches a training level.

| Key | Type | Meaning |
|---|---|---|
| `$Pilot` | entity | The pilot. |
| `$Ship` | ship | The pilot's ship. |
| `$RequiredLevel` | number | The level that needs training. Send it back in `GT_API_CompleteTraining`. |
| `$CurrentLevel` | number | The level the pilot stays at until then. |
| `$BlockedXP` | number | XP held back since the block, given back on completion. |
| `$TotalXP` | number | The pilot's XP now. |
| `$Source` | string | Your mod's id. |

### GT_API_PilotReleased

GT sends this when it takes a pilot over; see [Handover](#handover).

| Key | Type | Meaning |
|---|---|---|
| `$Pilot` | entity | The pilot. |
| `$Ship` | ship | The ship. |
| `$Source` | string | The mod that had registered it. |
| `$Reason` | string | `'gt_order'`. |

### GT_API_PilotXPRejected

GT sends this when it refuses one of your signals.

| Key | Type | Meaning |
|---|---|---|
| `$Pilot` | entity | The pilot; `null` when the payload had none. |
| `$Source` | string | The `$Source` you sent. |
| `$Reason` | string | See [Reject reasons](#reject-reasons). |
| `$Request` | string | The signal that was refused, for example `'GT_API_AddPilotXP'`. |

## Reading a pilot: GT_API_GetPilotInfo (API version 3)

GT_API_GetPilotInfo returns a pilot's current GT level, XP and training state. It is not a
signal: call it as a library with `run_actions` and `result=`, and you get the answer back
straight away.

It works for every pilot, native and add-on, including XP earned before your mod was
installed. It only reads; it changes nothing.

```xml
<do_if value="@global.$GT_API_Version ge 3">
  <run_actions ref="md.GT_API.GT_API_GetPilotInfo" result="$info">
    <param name="pilot" value="$pilot"/>
  </run_actions>
  <do_if value="$info.$Registered">
    <!-- $info.$Level, $info.$TotalXP, ... -->
  </do_if>
</do_if>
```

The only parameter is `pilot`. The returned table has these keys:

| Key | Type | Meaning when `$Registered` is true | Value when `$Registered` is false |
|---|---|---|---|
| `$Registered` | bool | `true`: GT has a record for the pilot. | `false` |
| `$Pilot` | entity | The pilot. | `null` |
| `$External` | bool | `true` for add-on pilots. | `false` |
| `$Source` | string | The owning mod's id for add-on pilots, otherwise `'gt'`. | `null` |
| `$Level` | number | The pilot's GT level (1-15). | `null` |
| `$TotalXP` | number | The pilot's XP now. | `null` |
| `$NextLevelXP` | number | Total XP at which the next level starts; `null` at level 15. | `null` |
| `$XPToNextLevel` | number | XP still missing for the next level. It is `0` when only training is missing and `null` at level 15. | `null` |
| `$XPBlocked` | bool | `true` while a training level holds the pilot back. | `false` |
| `$BlockedLevel` | number | The level that needs training, or `0` when the pilot is not blocked. | `0` |
| `$BlockedXP` | number | XP held back since the block, given back when training completes. | `0` |
| `$TrainingMode` | string | `'gt'` for native GT pilots (GT runs the training), otherwise the add-on pilot's mode: `'none'` or `'external'`. | `null` |

**`$Registered = false`:** a pilot GT doesn't know gives `$Registered = false`. So does any
bad value: `null`, something that is not a component, or an object that no longer exists. It
never raises an error. Check `$Registered` before you read any other key.

A pilot in TrainingMode `'none'` is never blocked: `$XPBlocked` is `false` and
`$BlockedLevel` is `0`.

## Reject reasons

| Reason | When |
|---|---|
| `bad_payload` | Any of these: `param2` is not a table; `$Pilot` or `$Source` is missing or invalid; there is no usable ship; the pilot is not the pilot of `$Ship`; `$Ship` is not player-owned; `$TrainingMode` is unknown; `$Amount` is outside 1-1000000; `$Level` is outside 2-15. |
| `not_player_owned` | The pilot does not belong to the player. |
| `already_native` | RegisterPilot: GT already runs the ship; see [When GT runs a ship](#when-gt-runs-a-ship). |
| `not_external_owner` | RegisterPilot: another mod owns the pilot. UnregisterPilot and CompleteTraining: the pilot was not registered by your `$Source`. |
| `not_registered` | The pilot has no GT record. |
| `not_blocked` | CompleteTraining: the pilot is not in TrainingMode `'external'`, or is not blocked at `$Level`. |
| `vanilla_xp_only` | AddPilotXP and CompleteTraining: the player has set GT to vanilla XP only. |

When GT's debug logging is on, every rejection is also written to the debug log with the
prefix `[GT-API]`.

## Rules

- **XP and levels:** add-on pilots earn XP and levels like GT pilots:
    - their management and piloting skills follow the level;
    - GT's level-up notifications show;
    - the player's XP multiplier applies to AddPilotXP;
    - the commander bonus works both ways.
- **What GT leaves alone:** GT never gives an add-on pilot's ship orders, never renames the
  ship and never adds the `(T:n)` tag to the pilot. Pilot exchange and the Trading Academy
  leave add-on pilots alone.
- **TrainingMode `'none'`:** the pilot levels freely and needs no training.
- **TrainingMode `'external'`:** GT blocks the pilot at its training levels, as it does its
  own pilots, but does not send it to a training station and shows no training notice.
  Instead, you get `GT_API_TrainingNeeded` and answer with `GT_API_CompleteTraining`.
- **Register first:** register a pilot before you award it XP. GT rejects an award for a pilot
  it doesn't know.

### When GT runs a ship

GT treats a ship as its own when any of these is true:

- **Direct order:** the ship's default order is a GT order.
- **Mimic under a GT commander:** the ship's default order is *Mimic Commander's Behaviour*
  (internal order id `Assist`), and a GT-ordered commander is found up the chain. GT checks
  the ship's commander first. If that commander is itself on Mimic, GT moves up to the next
  commander, and so on, up to six levels.
- **Pilot exchange:** a GT pilot exchange is in progress for the ship.

### Handover

GT takes an add-on pilot over when it registers the pilot as one of its own and its ship
meets one of the conditions in [When GT runs a ship](#when-gt-runs-a-ship). In practice, the
player has put the ship on a GT order or under a GT commander with Mimic. GT keeps the
pilot's XP and level, removes your mod's ownership and sends `GT_API_PilotReleased` with
`$Reason = 'gt_order'`.

## Example

This add-on registers a pilot, awards it XP later and reacts to its level-ups and to
rejections.

- **To register a pilot:**
  `<signal_cue_instantly cue="md.MyAddon_GT.MyAddon_Register" param="$pilot"/>`.
- **To award XP:** once the pilot has done something worth XP,
  `<signal_cue_instantly cue="md.MyAddon_GT.MyAddon_Award" param="$pilot"/>`.

```xml
<mdscript name="MyAddon_GT" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="md.xsd">
  <cues>
    <cue name="MyAddon_Register" instantiate="true">
      <conditions>
        <event_cue_signalled/>
      </conditions>
      <actions>
        <do_if value="@global.$GT_API_Version ge 2">
          <signal_objects object="player.galaxy" param="'GT_API_RegisterPilot'"
            param2="table[$Pilot = event.param, $Source = 'my_addon', $TrainingMode = 'none']"/>
        </do_if>
      </actions>
    </cue>

    <cue name="MyAddon_Award" instantiate="true">
      <conditions>
        <event_cue_signalled/>
      </conditions>
      <actions>
        <do_if value="@global.$GT_API_Version ge 2">
          <signal_objects object="player.galaxy" param="'GT_API_AddPilotXP'"
            param2="table[$Pilot = event.param, $Amount = 50, $Source = 'my_addon']"/>
        </do_if>
      </actions>
    </cue>

    <cue name="MyAddon_OnLevelUp" instantiate="true">
      <conditions>
        <event_object_signalled object="player.galaxy" param="'GT_API_PilotLevelUp'"/>
        <check_value value="@event.param2.$Source == 'my_addon'"/>
      </conditions>
      <actions>
        <set_value name="$p" exact="event.param2"/>
        <show_notification text="@$p.$Pilot.name + ' reached GT level ' + $p.$NewLevel"/>
      </actions>
    </cue>

    <cue name="MyAddon_OnRejected" instantiate="true">
      <conditions>
        <event_object_signalled object="player.galaxy" param="'GT_API_PilotXPRejected'"/>
        <check_value value="@event.param2.$Source == 'my_addon'"/>
      </conditions>
      <actions>
        <debug_text text="'[my_addon] GT rejected ' + event.param2.$Request + ': ' + event.param2.$Reason" chance="100"/>
      </actions>
    </cue>
  </cues>
</mdscript>
```

## Known gaps

- **Returned training XP:** when training completes, GT gives back the held XP without
  sending `GT_API_PilotXPGained`. The next XPGained or LevelUp shows the new total.
- **Level changes without LevelUp:** cheats, the settings resync and the Trading Academy
  change levels without sending `GT_API_PilotLevelUp`.
