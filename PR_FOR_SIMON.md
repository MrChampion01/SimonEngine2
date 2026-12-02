## 👋 Simon.

I made your engine better. You're welcome. This PR adds the **CHUCK SPECIAL EDITION**: same engine, same homework, same keys, but now it has RGB.

Boot it, press any key, then press **TAB** a couple of times. Then press **F1**.

![boot screen](https://raw.githubusercontent.com/MrChampion01/SimonEngine2/main/docs/media/hero_splash.png)

## What changed

**🕹️ A whole game.** `TAB` to `de_chuckworld`: a third-person arena where you walk a gold robot around, jump on crates, and collect power cores against the clock. Built entirely out of your Objects, primitives and quaternions. Your `Cylinder` class finally has a job.

**💡 Your robot is 3D now.** Every primitive got surface normals (the `.obj` loader builds smooth ones too), so it can actually be lit. The HUD calls it RAY TRACING. It is three fixed-function lights. Don't tell anyone.

**🌅 The drip.** Synthwave sunset, procedural city skyline, Tron floor, neon outlines on everything, 6 RGB themes. Zero shaders. Still OpenGL 1.1.

**📊 A HUD.** Real FPS graph and 1% lows sitting right next to your RTX 9090 Ti SUPER with 420 GB of VRAM (fake), FRAME GEN x4 (fake), a killfeed (mostly fake) and a CHUCK vs BUGS scoreboard (Chuck is winning).

**🏆 Achievements.** 18 of them. Pressing `4` to bend the elbows is worth XP now. Press it 18 times. I dare you.

**🐛 Bugs I fixed in YOUR code:**
- **F4 was secretly F1.** `isSpecialKeyPressed(GLUT_KEY_F4)` read F1's slot in the remapped table. Your robot-hide key literally never worked. Try it on your current build. I'll wait.
- Quick key taps could get dropped if they landed between two update ticks.
- `Robot::setColor` skipped all four limbs after your Limb refactor.

**🔧 Also:** CMake build, GitHub Actions CI (Linux + your actual `.sln` on Windows), VS Code setup, and a README with screenshots. You're welcome x2.

## What I didn't touch

- All your homework keys still do exactly what they did: `1` `2` `3` `4` `F4` `ESC` left-click.
- Your scenes, objects and math are untouched apart from the bug fixes above, plus normals in the primitives and one tiny hook in `Engine` and `Scene`.
- Your name and student ID are still in the window title.
- Everything compiles as C++14 with the stock MSVC toolchain. CI built your `.sln` on Windows and it's green.

## Checklist
- [x] Builds in Visual Studio (x64)
- [x] New files registered in `SimonEngine2.vcxproj` + `.filters`
- [x] Your homework keys still work (better than before, actually, see: F4)
- [x] C++14 + OpenGL 1.1
- [x] Screenshots: see the README

## Easter eggs

There's a Konami code. There's also a word you can type. It's your name.

GG.
— Chuck
