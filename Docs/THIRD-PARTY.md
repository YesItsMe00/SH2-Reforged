# Third-party notices

Copyright © 2026 the SH2 Reforged authors (github.com/YesItsMe00/SH2-Reforged).

SH2 Reforged's own code and art are provided under the terms in [LICENSE](../LICENSE); none of them comes from Stronghold 2. Work by others that SH2 Reforged includes keeps its own licence. Every built copy of SH2 Reforged carries the full licence texts (and required source/builder files for MPL 2.0 and LGPL-2.1 components) in the `Licences` folder beside `SH2 Reforged.exe`.

| What | Licence | From |
| --- | --- | --- |
| Castoro (Regular, Italic) and Castoro Titling, © 2020 The Castoro Project Authors | SIL Open Font License 1.1 (`Licences/Castoro-OFL.txt`) | Google Fonts static files (Castoro v20, Castoro Titling v10), upstream github.com/TiroTypeworks/Castoro |
| Alegreya (Regular, Italic, Bold, ExtraBold), © 2011 The Alegreya Project Authors | SIL Open Font License 1.1 (`Licences/Alegreya-OFL.txt`) | Google Fonts static files (v41), upstream github.com/huertatipografica/Alegreya |
| Texturina (48pt ExtraBold), © 2020 The Texturina Project Authors | SIL Open Font License 1.1 (`Licences/Texturina-OFL.txt`) | Google Fonts static files (v32), upstream github.com/Omnibus-Type/Texturina |
| Oodle-0 decoder for Granny 2 files, © 2026 Stitchuuuu, ciupix and contributors (C# port) | MIT (`Licences/Oodle0-MIT.txt`) | granny-ro-js (github.com/stitchuuuu/granny-ro-js), itself a port of the clean-room blendergranny (github.com/Rasetsuu/blendergranny) |
| Oodle-1 decoder for Granny 2 files (C# port; full source shipped beside the game in `Licences/Oodle1.cs`) | Mozilla Public License 2.0 (`Licences/MPL-2.0.txt`, mozilla.org/MPL/2.0) | libopengrn's `oodle1.c` (github.com/arves100/opengr2), derived from nwn2mdk (github.com/Arbos/nwn2mdk) |
| NLayer, the MPEG audio decoder (Layers I, II and III), © 2018 Mark Heath, Andrew Ward and contributors | MIT (`Licences/NLayer-MIT.txt`) | NLayer (github.com/naudio/NLayer), commit 82f7a92 |
| Number generator of .NET's `System.Random`, © .NET Foundation and contributors | MIT (`Licences/dotnet-MIT.txt`) | github.com/dotnet/runtime |
| Parts of the Universal Render Pipeline's Lit shader, © 2020 Unity Technologies ApS, modified | Unity Companion License (`Licences/Unity-Companion-License.txt`, unity.com/legal/licenses/unity-companion-license) | `com.unity.render-pipelines.universal` (URP 17.6) |
| Oklab colour space conversion constants, by Björn Ottosson | Public domain / MIT | bottosson.github.io/posts/oklab |
| Bink video's fixed tables (Huffman codes, coefficient order, run-fill orders, dequantisation), © 2009 Konstantin Shishkov (read at start from `SH2 Reforged_Data\StreamingAssets\SH2Reforged\bink-tables.bin`; source and standalone Python builder shipped in `Licences/bink-tables.py`) | GNU Lesser General Public License 2.1 or later (`Licences/LGPL-2.1.txt`) | FFmpeg's `libavcodec/binkdata.h` (ffmpeg.org) |
| Luau scripting language, © 2019–2026 Roblox Corporation and Luau contributors, hardened for sandboxed mod scripting | MIT (`Licences/Luau-MIT.txt`) | Luau (github.com/luau-lang/luau), tag `0.751` (commit `658989e`) |
| Microsoft Visual C++ 2015–2022 runtime, © Microsoft Corporation (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`), beside the game | Microsoft's redistributable terms for Visual Studio 2022 | visualstudio.microsoft.com/license-terms |

## Techniques credited

Published algorithms and techniques implemented fresh in our own code, credited as a courtesy:

- Inigo Quilez's texture repetition blending (iquilezles.org).
- Morten Mikkelsen's bump mapping of unparametrized surfaces from screen-space derivatives ("surface gradient", 2010).
- Ken Perlin's improved gradient noise.
- Mark Adler's reference deflate decoder structure (`puff.c` from zlib, zlib.net).

## Not part of SH2 Reforged

- **Unity.** Built with the Unity engine (Unity 6) and Unity's packages (including the Universal Render Pipeline and the Input System), under Unity's own terms (unity.com/legal); they are not covered by SH2 Reforged's licence.
- **.NET class libraries**, compiled into the built game: © .NET Foundation and contributors, MIT licence (`Licences/dotnet-MIT.txt`, github.com/dotnet/runtime).
- **Epic Online Services.** Online play uses Epic Games' Epic Online Services SDK under the Epic Online Services Developer Agreement (dev.epicgames.com/services/terms/agreements); its own notices sit beside the built game (`Licences/Epic-license.txt`, `Licences/Epic-ThirdPartySoftwareNotice.txt`), and it is not covered by SH2 Reforged's licence.
