# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and recording, Dice Trails adds the following to the recording. It never includes names, preset names, image paths, URLs or free text.

**Snapshot**

- `diceSoNice`: `detected`, `installed`, `version`, `api`, `scene`, `rolling`
- `three`: `loaded`, `revision`
- `integrations`: `system`, `dnd5eDamageTypes`, `midiQol`
- `registry`: `designCount` and `designs` (the design ids), `damageTypes` (the damage-type ids), `kinds`, `soundThemes`
- `renderer`: `tickerActive`, `activeEmitters`, `emittersByEffect`, `compiledTrailsCached`, `spritesLoaded` / `spritesExpected`, `customImages` {requested, done, loaded}, `previewEffectSet`
- `rolls`: `rolls`, `damageDice`, `customDice`, `previews`, `lastKind`
- `myTrails`: the design ids per kind; your own image shows only as `custom`
- `myPresetCount`
- `editor`: `open`, `owner` (document type), `layers`, `selectedLayer`, `previewRunning`
- `sounds`: `on`, `audioState`, `coreVolumeBus`, `files` {known, loaded, decoded, failed}, `loopsPlaying` (theme ids), `hitsPlaying`
- `defaultTrails`: `enabled`, `responsibleGM`, `pending`, `actors`, `actorsWithDefault`, `actorsThisClientWrites`
- `errors`: `counts`, `last`, `lastAt`, with the codes `three.load`, `dsn.rollStart`, `texture.sprite`, `texture.custom`, `sound.load`, `sound.decode`, `defaults.applyActor`, `defaults.applyAll`, `editor.preview`, `editor.upload`, `transfer.import`, `transfer.export`, `preview.roll`

**Breadcrumbs:** `dsn.missing`, `three.load`, `dsn.rollStart`, `emitter.create`, `trail.set`, `trail.clear`, `preset.save`, `preset.delete`, `app.open`, `app.close`, `preview.roll`, `preview.noDiceSoNice`, `transfer.export`, `transfer.import`, `defaults.applyAll`, `defaults.applyActor` (the actor as a pseudonymised `docId`), `error.caught`
