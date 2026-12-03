# Genshin Impact Mod Fixer (`GiModFixer.kt`)

`GiModFixer.kt` is the Android (minSdk 23+) Genshin Impact-specific mod repair module (`com.yomiproject.gamemodlauncher.ext.gi`).
This file is the source of truth for `app/src/main/java/com/yomiproject/gamemodlauncher/ext/gi/GiModFixer.kt` (compiled into the Android app of Yomi-Game Mod Launcher 0.1.0).

## ExtensionStore Data Files

When the `gi` extension (`schema: 2`) is installed, `ExtensionStore` fetches and verifies its SHA-256-addressed auxiliary files:

1. **`data/fix_gi41.json`** (GI 4.1 VertexLimitRaise fix — GB 14912)
   ```json
   {
     "rows": [
       ["<position_vb>", "<old_draw_vb>", "<new_draw_vb>", "<name>"]
     ]
   }
   ```
   - Scans `.ini` files under the mod folder (excluding `.yomi.bak` and UTF-16 LE files).
   - Matches `old_draw_vb` case-insensitively (falling back to `position_vb` if no `old_draw_vb` matched).
   - Appends `[TextureOverride41FixVertexLimitRaise<n>]` with `hash = <new_draw_vb>` when `new_draw_vb` is not already present.

2. **`data/fix_gi72.json`** (GI 4.1 -> 4.3 -> 4.4-4.7 -> 5.4 -> 7.2 + VG Remap — GB 16433)
   ```json
   {
     "groups": [
       { "version": "4.1", "rows": [["<old_hash>", "<new_hash>", "<name>"]] }
     ],
     "remaps": [
       { "trigger": "<trigger_hash>", "name": "<character>", "map": [0, 1, ...] }
     ]
   }
   ```
   - Runs group `0` (`4.1`), stopping a group as soon as an `old == new` hash is already present in the `.ini`.
   - Checks `remaps` after group `0` to queue vertex-group remapping of `*blend*.buf` files (32-byte records: 4x LE `float32` weights + 4x LE `uint32` indices; remaps non-zero weight indices once per folder using `_yomi_gi72_remap.txt` marker).
   - Runs remaining groups (`1..N-1`) with the same stop-on-`old == new` rule.

3. **`data/hashfix.csv`** (General hash replacement table, loaded via `ModIniTools.loadRulesFromExtensionStore`)
   ```csv
   # old_hash,new_hash,note
   a1b2c3d4,deadbeef,Character update
   ```
   - Merged and deduplicated with `manifest.hashFixes` (`oldHash->newHash`), skipping `#`/`;` comments and blank lines.

## Backups & Rollback

- Before modifying any `.ini` or `*blend*.buf` file, the original is saved once as `<file>.yomi.bak`.
- `GiModFixer.restoreGiBackups(modDir)` restores all `*.ini.yomi.bak` and `*.buf.yomi.bak` files, deletes `.yomi.bak`, and removes `_yomi_gi72_remap.txt` markers.
