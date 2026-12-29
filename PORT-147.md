# BeatSaverDownloader for Steam 1.47.0 (38915)

Unofficial compatibility branch. This release contains a binary difference only. BSManager rus364 verifies the original archive, the patch and the resulting DLL. No game files are included. The source branch records the port. The binary base is the pinned upstream package, which can differ from the default branch.

* Original archive https://beatmods.com/cdn/mod/a740c6e68a9b5d1dfda3cc8e81f7cf06.zip
* Input DLL SHA-256 6ca521538f4f729d6aa2a07e2974d121ee85aae4a0327f1fecb61b4e57997c30
* Output DLL SHA-256 8ea25ac394f1da900c801db140033d3bed08afc3d67dd9ac0b948328455b5169
* Patch SHA-256 6c69b1202937d30ab42bdce710e8cb3e302269e95201eb8928281261d99d212c

Use Legacy.ps1 on an isolated TestDir with the game directory structure and Unmodified/BeatSaverDownloader.dll. This updates moved types for 1.47.0. The packaged variant omits the optional BetterSongList adapter (-WithoutBetterSongList).
