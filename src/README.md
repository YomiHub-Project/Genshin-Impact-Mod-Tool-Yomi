# src/windows

Game-specific Windows code of this extension, compiled into Yomi-Game Mod Launcher at build time (`tools_src/fetch_ext_src.ps1` reads `extensions.lock` and downloads these files pinned by commit + SHA-256).

Files: `gitools.cpp`, `ui_gitools.cpp`, `gi41_table.inc`, `gi72_table.inc`

# src/android

Kotlin counterpart for the Android app (Google Antigravity). Same rule: only game-specific code lives here.
